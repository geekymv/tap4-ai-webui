## Cloudflare 控制台手动上线清单

本清单描述负责人在 Cloudflare 控制台的操作；数据导出、CSV 预处理、预演导入属于 DBA/工程侧受控步骤，不是 Cloudflare 页面操作。无需负责人运行 Wrangler/CLI，也不要在聊天、Issue、文件或截图中提供密钥。不同账户的界面文案可能略有变化；以下按 Dashboard 常见导航路径和按钮顺序编写。**未完成每个检查点就停止，不要继续切流。**

**发布顺序是硬性前置条件：**先由有仓库写权限人员发布本清单文档提交；确认远端可见后，再由有权限人员基于该提交生成一个经审核的 follow-up deployment commit，其中 `wrangler.jsonc` 的 D1 `database_id` 指向刚创建的目标数据库。真实 D1 ID 只写入受控代码配置，不贴在 Issue/聊天。禁止部署原始提交 `820fff7`，禁止只在 Cloudflare Dashboard 临时改 ID 来代替部署提交，否则 Git 配置与部署会漂移。清单提交因权限暂未发布时，先停止，不开始 Cloudflare Git 部署。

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

**以下为 DBA/工程侧受控步骤（不是负责人在 Cloudflare 控制台操作）：**

5. DBA 使用已授权只读方式导出；工程侧在仓库外的私有工作目录预处理。四份 CSV 必须都有 header，且 header 字段与源表/转换器预期字段完整匹配：
   - `navigation_category.csv`: `id,name,title,sort,del_flag,create_by,create_time`
   - `web_navigation.csv`: `id,name,title,content,detail,url,image_url,thumbnail_url,website_data,collection_time,star_rating,tag_name,category_name`
   - `submit.csv`: `id,created_at,name,url,email,is_feature,status`
   - `crawler_candidate.csv`: `id,url,canonical_url,domain,source,source_item_id,source_url,status,attempt_count,next_retry_at,locked_at,worker_lease_hash,worker_lease_expires_at,title,description,detail,image_url,category_name,error_message,discovered_at,created_at,updated_at`

   若 CSV 列缺失、多列、重排后转换器不接受、或源端控制台导出无法准确表示 NULL，立即停止并让 DBA 使用受控导出重新生成。约定 NULL token 为字面 `\\N`（psql `\\copy ... NULL '\\N'`）；导出后必须确认 SQL NULL 输出为该 token、空字符串仍为空字符串，而不是两者混淆。不要直接用 Table Editor 导出文件假定它符合该约定。

6. 检查所有时间列 `created_at`、`create_time`、`collection_time`、`next_retry_at`、`locked_at`、`worker_lease_expires_at`、`discovered_at`、`updated_at` 为 UTC/可解析 ISO 8601 格式；在转换后确认无时区偏移或空值变更。工程侧从已审查分支取得 `scripts/convert-postgres-export-to-d1.py`，在仓库外私有目录转换：`python3 scripts/convert-postgres-export-to-d1.py <CSV目录> <输出SQL文件>`。不要把 CSV、生成 SQL 或含数据备份提交到 Git。

7. DBA/工程侧先在**独立 staging D1** 导入转换文件，验证四份数据可完整解析；对每张表的抽样记录逐字段比较源 CSV 与 staging（包括 NULL 与空串、Unicode、单引号、多行 Markdown、时间精度/时区、ID 与关系字段），并比对每表行数。仅验证行数不够。确认普通 INSERT 冲突时会失败；不得改成覆盖导入或在有数据目标库上重试。预演失败则修正导出/转换并从空 staging 重做。

**回到 Cloudflare 控制台导入：**

8. 只有 DBA/工程侧 staging 导入与逐字段抽样全部通过、负责人确认维护窗口和目标库为空后，才由负责人打开 **Storage & databases → D1 SQL database → getaitools → Import and Export → Import**（若当前 UI 显示 **Import data**）。选最终 SQL 文件，仔细确认数据库名为 `getaitools`，点击 **Import/Execute** 并等待完成。最终导入仅一次；失败即停，不在生产库重复导入。
9. 返回 **Console**，运行只读计数查询并与 Supabase 导出清单逐项核对：

```sql
SELECT 'navigation_category' AS name, COUNT(*) AS rows FROM navigation_category
UNION ALL SELECT 'web_navigation', COUNT(*) FROM web_navigation
UNION ALL SELECT 'submit', COUNT(*) FROM submit
UNION ALL SELECT 'crawler_candidate', COUNT(*) FROM crawler_candidate;
```

10. DBA/工程侧与负责人共同完成逐字段抽样核对：Unicode、单引号、多行 Markdown、NULL 图片、所有时间列及 ID；再核对每表行数。**计数、NULL 语义、时间格式或任一字段不完全吻合则 No-Go，不部署切流。** 保留原 Supabase，不做删除或反向同步。

### E. Cloudflare：创建并部署 Worker

本项目已包含 `wrangler.jsonc`、`open-next.config.ts` 和 `worker.ts`。先确认清单提交已发布到远端；之后有权限人员生成、审核并发布 follow-up deployment commit，`wrangler.jsonc` 中 `database_id` 指向刚创建的目标 D1。Cloudflare Git integration 必须部署该 follow-up commit。**不得部署 `820fff7`（其 D1 ID 是占位符），不得仅在 Dashboard 临时修改 D1 ID，也不得把 ID 发到 Issue/聊天。**

1. 左侧进入 **Workers & Pages → Create application → Workers → Connect to Git**（或 **Import a repository**）。
2. 点击授权并选择 `geekymv/tap4-ai-webui`；只选已批准的 follow-up deployment commit/分支，确认其远端可见且 D1 ID 正确。**不能选 `820fff7`。** Worker 名称填 `getaitools`。
3. 在 **Build settings** 逐项设置：Root directory 为项目根目录；Install command `pnpm install --frozen-lockfile`；Build command `pnpm build:cloudflare`；Deploy command `pnpm exec wrangler deploy`。项目要求 Node.js `>=20`、pnpm `>=8`；在 Git integration 的 **Build configuration / Environment** 选择 Node 20 或更高，并使用 Corepack/受支持 pnpm 版本。不要填写 Pages 的静态 Build output directory。
4. Cloudflare Git integration 是否读取仓库 `wrangler.jsonc`、能否识别 `main: worker.ts`、OpenNext 产物及 install/deploy 命令，依当前集成能力而定。首次 **Save and Deploy** 前确认 Build logs 明确使用正确仓库提交、安装锁定依赖并执行 Wrangler 配置；绑定必须与配置一致。若 UI 不提供 Install command、Node/pnpm 版本不能满足要求、忽略 `wrangler.jsonc`、找不到 Wrangler 配置/入口、或部署结果试图成为静态 Pages，立即取消/暂停部署，不要猜设置或改用 Pages 静态部署。改由有权限工程侧进行受控的 OpenNext 构建和 Wrangler Worker 部署，完成后再回控制台验证。
5. 先不要绑定生产域名。点击 **Save and Deploy**，等待 Build/Deploy 成功；打开 `workers.dev` 预览 URL。
6. 点 Worker **Settings → Bindings**，逐项检查：D1 binding 名 `DB` 指向 `getaitools`；R2 binding 名 `NEXT_INC_CACHE_R2_BUCKET` 指向 `getaitools-cache`；Assets binding 为 `ASSETS`。若采用 Wrangler 配置自动创建绑定，确认显示正确后不要重复创建。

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
2. 在恢复 DNS/旧站前，先在 **Vercel 控制台**暂停旧 Project 的 Cron，并保持旧站提交/写入关闭；同时暂停 Multica crawler。确认新旧两侧均不再写入，避免双写和数据分叉。
3. 不删 Worker、D1、R2 或 Supabase。保留 Cloudflare **Logs**、部署版本和数据快照；D1 **Import and Export → Export** 先导出故障期间数据，供后续核对，不能直接回灌覆盖旧库。
4. Worker **Settings → Domains & Routes** 移除/停用新 Custom Domain（若界面提示影响 DNS，先确认）；在 **Websites → <Zone> → DNS → Records** 恢复上线前保存的 Vercel DNS 记录/TTL/代理状态。若 DNS 在外部注册商，去该注册商控制台恢复原记录。
5. 等 DNS/TLS 恢复并验证旧 Vercel 网站和关键页面；保持旧 Cron/写入暂停，先确认旧站连接的是预期数据库、数据状态可接受，负责人批准后再单独恢复 Vercel Cron/提交写入。
6. 切流后 Cloudflare D1 产生的新写入与 Supabase 不会自动同步。先核对并单独审批补偿/合并方案，禁止盲目丢弃或覆盖任一库。

### 最终放行

负责人在切生产域名前确认：账号/域名正确、Secrets 已在 Worker 中保存且未暴露、四表计数和样本一致、预览页面正常、旧 Vercel/DNS 回滚资料可用、维护窗口与回滚负责人在场。任一项未确认即停止。