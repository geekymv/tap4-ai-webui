## Cloudflare 控制台手动上线清单

本清单仅描述控制台操作，不要求负责人运行 Wrangler/CLI，也不要求在聊天、Issue、文件或截图中提供密钥。不同 Cloudflare 帐户的界面文案可能略有变化；以下按 Dashboard 常见导航路径和按钮顺序编写。**未完成每个检查点就停止，不要继续切流。**

### A. 上线前由负责人确认

- [ ] 确认 Cloudflare 登录账号、生产 Account、已接入的 Zone/域名、计费状态及操作人权限（Workers、D1、R2、DNS）。
- [ ] 决定唯一生产站点 URL，以及 apex (`example.com`) 和 `www` 的主/跳转策略。
- [ ] 确认旧 Vercel 站点仍可恢复，保存现有 DNS 记录/TTL，指定回滚负责人、触发条件、维护窗口及至少 24 小时观察期。
- [ ] 确认 Supabase 只读导出人/DBA；确认维护窗口内能暂停旧站写入、Vercel Cron 和 crawler。
- [ ] 准备 secrets，但**只在 Cloudflare 控制台输入**：`CRON_SECRET`、`REVIEW_AUTH_KEY`、`CRAWLER_WORKER_KEY`；仅在启用时准备 `CRAWLER_LLM_API_KEY`、`GITHUB_TOKEN`。不要把值发给工程人员或记录在本清单。
- [ ] 确认非敏感变量：生产 URL、联系人邮箱、Analytics/Ads ID，以及 crawler 配置。不要在 Cloudflare 明文 Variables 中放任何 secret。

### B. Cloudflare：创建 D1 数据库

1. 打开 Cloudflare Dashboard，选择正确的 Account。
2. 左侧进入 **Storage & databases → D1 SQL database**（部分界面显示 **Workers & Pages → D1**）。
3. 点击 **Create database**，名称填 `getaitools`，确认 **Create**。
4. 打开新数据库的 **Settings/Overview**，复制 `Database ID` 到受控部署记录。不要把数据库 ID 当成 secret，但不要贴到公开 Issue。
5. 在数据库的 **Console** 页打开 SQL 输入区；从代码分支 `agent/agent/6184794822e2` 的 `migrations/0001_initial.sql` 取得 schema 内容，粘贴并点击 **Execute**。
6. 确认 `submit`、`navigation_category`、`web_navigation`、`crawler_candidate` 四表和索引均已创建。若有错误，停止，不要重复导入；先查明已执行语句。

> 新建的生产 D1 必须保持空表直到数据导入。不要对已有/含数据数据库执行初始化或重置操作。

### C. Cloudflare：创建 R2 bucket

1. 左侧打开 **Storage & databases → R2 object storage**。
2. 点击 **Create bucket**，名称输入 `getaitools-cache`，选择与站点相近的地点/默认位置并确认创建。
3. 确认 bucket 出现在列表中。它只用于 OpenNext 增量缓存，不是用户上传文件的主存储。

### D. 数据导出与导入（Supabase 页面 + D1 页面）

**Supabase 必须在 Supabase 控制台完成的部分：**

1. 在 Supabase Dashboard 选中正确 Project；维护窗口开始后，先由负责人暂停旧 Vercel Cron、Multica crawler 和旧站提交写入，确认无新写入。
2. 进入 **Database → Table Editor**，分别选择 `navigation_category`、`web_navigation`、`submit`。对每张表使用 **Export/Download as CSV**，保留 header；确认行数并将文件保存在有访问控制的本机位置，不上传到仓库或聊天。
3. `crawler.candidate` 在私有 schema，Table Editor 可能不提供所需完整导出。由有权限的 DBA 在 Supabase **SQL Editor** 使用只读角色执行 `SELECT` 导出/下载，字段按 `docs/cloudflare-d1-migration.md` 所列完整字段；若界面不能导出该 schema，停止并请 DBA 提供受控导出，不要创建公开表或更改 RLS。
4. 对照源库记录四张表行数和几个抽样值。Supabase 控制台导出的 CSV 不能直接导入 D1，因为 D1 schema/NULL/时间格式不同。

**需在受控本机预处理的部分（不是 Cloudflare 操作）：**

5. 从已审查分支取得 `scripts/convert-postgres-export-to-d1.py`；在仓库外的私有目录将 4 个 CSV 转为一个 D1 SQL 文件。脚本用法：`python3 scripts/convert-postgres-export-to-d1.py <CSV目录> <输出SQL文件>`。不要把 CSV、生成 SQL 或含数据备份提交到 Git。
6. 检查生成的 SQL 文件头尾、表名和行数，确认目标 D1 是刚建的空库。导入语句是普通 INSERT，发生键冲突应停止排查，不要改成覆盖导入。

**回到 Cloudflare 控制台导入：**

7. 打开 **Storage & databases → D1 SQL database → getaitools → Import and Export → Import**（若当前 UI 显示 **Import data**）。选刚生成的 SQL 文件，仔细确认数据库名为 `getaitools`，点击 **Import/Execute** 并等待完成。
8. 返回 **Console**，运行只读计数查询并与 Supabase 导出清单逐项核对：

```sql
SELECT 'navigation_category' AS name, COUNT(*) AS rows FROM navigation_category
UNION ALL SELECT 'web_navigation', COUNT(*) FROM web_navigation
UNION ALL SELECT 'submit', COUNT(*) FROM submit
UNION ALL SELECT 'crawler_candidate', COUNT(*) FROM crawler_candidate;
```

9. 抽查 Unicode、单引号、含多行 Markdown 的内容、NULL 图片和日期；与源库样本逐字段比对。**计数/内容不完全吻合则 No-Go，不切流。** 保留原 Supabase，不做删除或反向同步。

### E. Cloudflare：创建并部署 Worker

本项目已包含 `wrangler.jsonc`、`open-next.config.ts` 和 `worker.ts`。先确认分支中 `wrangler.jsonc` 的 `database_id` 是刚创建的目标 D1 ID（不再是占位符），并已在评审后的部署提交中更新。不要在控制台临时改代码绕过评审。

1. 左侧进入 **Workers & Pages → Create application → Workers → Connect to Git**（或 **Import a repository**）。
2. 授权并选择 `geekymv/tap4-ai-webui`；选生产批准分支/提交（当前迁移分支 `agent/agent/6184794822e2`，提交 `820fff7`，如之后有新发布提交则选该批准提交）。Worker 名称填 `getaitools`。
3. 在 **Build settings** 填：Build command `pnpm build:cloudflare`；Deploy command `pnpm exec wrangler deploy`；Build output 不要另填静态目录，项目由 `wrangler.jsonc` 和 OpenNext 管理。使用锁文件安装依赖（Cloudflare 检测 pnpm 时应使用 frozen lockfile）。如果界面无法使用仓库内 Wrangler 配置，停止并交由工程侧检查，不要改成 Pages 静态部署。
4. 先不要绑定生产域名。点击 **Save and Deploy**，等待 Build/Deploy 成功；打开 `workers.dev` 预览 URL。
5. 点 Worker **Settings → Bindings**，逐项检查：D1 binding 名 `DB` 指向 `getaitools`；R2 binding 名 `NEXT_INC_CACHE_R2_BUCKET` 指向 `getaitools-cache`；Assets binding 为 `ASSETS`。若采用 Wrangler 配置自动创建绑定，确认显示正确后不要重复创建。

### F. Variables 与 Secrets

在 Worker `getaitools` 页面：**Settings → Variables and Secrets → Add variable**。

1. 以 **Text** 类型添加非敏感运行时变量：`NEXT_PUBLIC_SITE_URL`（正式 URL）、`CONTACT_US_EMAIL`、`GOOGLE_TRACKING_ID`、`GOOGLE_ADSENSE_URL`，以及确认要覆盖默认值的 crawler 参数。
2. 每个 secret 分别点 **Add secret**，输入变量名并在 Cloudflare 的 secret 输入框中粘贴值：`CRON_SECRET`、`REVIEW_AUTH_KEY`、`CRAWLER_WORKER_KEY`；按需添加 `CRAWLER_LLM_API_KEY` / `GITHUB_TOKEN`。确认类型显示为 **Secret**，保存后界面应遮蔽值。
3. `NEXT_PUBLIC_SITE_URL` 是构建期也会使用的公开值：在该 Worker 的 **Build → Environment variables**（或 Git build configuration）设置相同的 URL 后重新 Build/Deploy。其他需要参与 Next build 的公开值也应在 build environment 设置。任何变更均重新部署并检查 deployment ID。
4. 不要设置不存在的 `SUBMIT_AUTH_KEY`；当前公开提交由服务端 `/api/submit` 校验输入，保留 `CRON_AUTH_KEY` 仅作兼容且不必设置。

### G. 预览验证（不要切域名）

在 `workers.dev` 预览地址逐项检查：

- [ ] 首页及至少两种 locale；类别、搜索、详情、best、explore 页正常；`/sitemap.xml` 返回有效内容。
- [ ] 检查浏览器 Network/页面日志，无 D1 binding、R2 cache 或 5xx 错误；页面内容与刚核对的数据样本一致。
- [ ] 在生产导入刚完成、尚无生产用户写入时，避免测试真实提交、crawler publish/review 等会修改数据库的端点。写路径只在独立 staging D1 验证；如要生产写路径 smoke，需负责人单独授权并使用明确可清理的记录。
- [ ] 在 Worker **Logs → Real-time logs** 观察请求；此阶段无需启用 Cron。

### H. Custom Domains 与 DNS 切流

先由负责人确认 Go，且数据核对/预览通过；保存当前 Vercel DNS 记录、代理状态和 TTL，确保 Vercel 项目未删除。

1. Worker `getaitools` → **Settings → Domains & Routes → Add → Custom Domain**。
2. 输入负责人批准的主域名，点击 **Add Custom Domain**；按 Cloudflare 提示确认 Zone 和 DNS/TLS 设置。若 apex 与 `www` 都要承载，分别添加并确认主/跳转规则，不要猜测策略。
3. 如果域名 DNS 不托管在 Cloudflare，按页面给出的 DNS target 在域名注册商 DNS 控制台新增/替换对应记录；若 Zone 在 Cloudflare，检查 **Websites → <Zone> → DNS → Records** 中自动生成的记录。切换前保留旧记录截图/导出；绝不能删除 MX、TXT、验证或其他无关记录。
4. 等 TLS/Custom Domain 状态显示 Active。逐个测试 apex、`www`、HTTPS、跳转和旧 URL；无预期外 5xx/循环后才继续。

### I. Cron、Vercel 与 Supabase 收尾

- Worker `getaitools` → **Settings → Triggers → Cron Triggers → Add Cron Trigger**，输入 `0 0 * * *` 并保存。仓库 `worker.ts` 的 scheduled handler 会用 `CRON_SECRET` 调用 `/api/cron/discover`。先看 **Logs** 是否在下一次计划时间成功；必要时由工程侧在 staging 验证，不要以生产重复触发作为测试。
- **Vercel 控制台仍需负责人完成：**在旧 Vercel Project → **Settings → Cron Jobs** 确认/暂停旧 Cron；上线观察期内保留 Project、环境变量和旧部署作回滚，但不要让旧 Cron 与 Cloudflare Cron 同时跑。确认 Cloudflare 稳定后，才按负责人批准关闭旧 Cron/旧写入口。
- **Supabase 控制台仍需负责人/DBA 完成：**只读导出、行数/样本核验、最终写入冻结。切换后保持原数据库不变并限制旧应用继续写入；不得在未审批前删库、改 schema、迁移回写。

### J. 回滚（负责人决定并执行 DNS 操作）

满足预先定义触发条件时：

1. 在 Cloudflare Worker **Settings → Triggers → Cron Triggers** 删除/暂停 `0 0 * * *`；暂停 Multica crawler 和新提交，避免新旧库继续分叉。
2. 不删 Worker、D1、R2 或 Supabase。保留 Cloudflare **Logs**、部署版本和数据快照；D1 **Import and Export → Export** 先导出故障期间数据，供后续核对，不能直接回灌覆盖旧库。
3. Worker **Settings → Domains & Routes** 移除/停用新 Custom Domain（若界面提示影响 DNS，先确认）；在 **Websites → <Zone> → DNS → Records** 恢复上线前保存的 Vercel DNS 记录/TTL/代理状态。若 DNS 在外部注册商，去该注册商控制台恢复原记录。
4. 等 DNS/TLS 恢复并验证旧 Vercel 网站、关键页面和旧数据库读写；只有负责人确认后才恢复 Vercel Cron/提交写入。
5. 切流后 Cloudflare D1 产生的新写入与 Supabase 不会自动同步。先核对并单独审批补偿/合并方案，禁止盲目丢弃或覆盖任一库。

### 最终放行

负责人在切生产域名前确认：账号/域名正确、Secrets 已在 Worker 中保存且未暴露、四表计数和样本一致、预览页面正常、旧 Vercel/DNS 回滚资料可用、维护窗口与回滚负责人在场。任一项未确认即停止。