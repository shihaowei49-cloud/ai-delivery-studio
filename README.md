# AI Delivery Studio — Open Checklists & Sample Deliverables for GEO, Vibe-Code Security Audits & Competitive Benchmarking

Publish an `llms.txt` index for generative engine optimization (GEO), check tenant isolation in a Next.js and Supabase app, or score competitors against the same workflow. [AI Delivery Studio](https://studio.shihaoeth.site/)

这里有三套可直接使用的清单：上线 `llms.txt`、验收 Next.js + Supabase 应用的租户隔离、按同一流程给竞品打分。交付样例与报价表见下方。[AI Delivery Studio 工作室](https://studio.shihaoeth.site/)

## Five interactive sample deliverables / 五份交互式交付样例

| Sample / 样例 | What to inspect / 看什么 |
| --- | --- |
| [GEO audit / 生成式搜索可见性审计](https://studio.shihaoeth.site/samples/geo-audit-sample.html) | Prompt-level citation gaps, source pages for product claims, and copy and schema patches. / 看逐题引用缺口、产品主张的来源页，以及文案和结构化数据补丁。 |
| [Vibe-code security audit / AI 生成代码安全审计](https://studio.shihaoeth.site/samples/code-audit-sample.html) | A broken client/server boundary, a workspace read policy, and a release verification record. / 看客户端与服务端边界问题、工作区读取策略和发布核验回执。 |
| [Competitive benchmark deck / 竞品对标报告](https://studio.shihaoeth.site/samples/benchmark-deck-sample.html) | A six-slide investor brief, a weighted competitor matrix, and a two-axis positioning plot. / 看六页投资人简报、加权竞争矩阵和双轴定位图。 |
| [Data pipeline / 数据管道](https://studio.shihaoeth.site/samples/data-pipeline-sample.html) | Trace raw catalog rows through deduplication and quarantine to a filterable SKU preview. / 从原始商品记录追踪到去重、异常隔离和可筛选的 SKU 预览。 |
| [Contract matrix / 合同条款矩阵](https://studio.shihaoeth.site/samples/contract-matrix-sample.html) | Filter issues across three acquisition and services drafts, then trace each item to its clause and page. / 按风险筛选三份收购和服务草案中的问题，逐项追溯原条款及页码。 |

## `llms.txt` production specification checklist / `llms.txt` 生产上线清单

For a site-wide index, publish at `/llms.txt` on the canonical origin. In a Next.js project mounted at the root, use `public/llms.txt`. Replace every placeholder, enter the origin as `https://example.org` without a trailing slash, and keep entries with real public pages. [Copyable `llms.txt` template / 可复制的模板](templates/llms-txt-template.txt)

全站索引放在正式域名根路径 `/llms.txt`。Next.js 应用部署在根路径时，可用 `public/llms.txt`。替换全部占位符，域名按 `https://example.org` 的格式填写，末尾省去斜杠。保留有实际公开目标页的条目。

- [ ] **Format / 格式** — Start with a single H1 naming the site. Add a short blockquote summary, then group Markdown links under H2 headings. For each link, name the page and describe what a reader can verify there. / 用一个 H1 写站名，紧接引用块概括站点，再用 H2 分类列出 Markdown 链接，逐条交代能查到什么。
- [ ] **Scope / 范围** — Put the source of truth for setup, limits, and pricing ahead of secondary material. Use absolute HTTPS URLs or resolve each relative URL from the file’s location or its declared `Base URL`. / 优先列出配置、限额和定价的权威页面。使用 HTTPS 绝对链接，或按文件路径及显式 `Base URL` 核验相对链接。
- [ ] **Transport / 响应** — GET the exact production URL without a session. Confirm `200`, UTF-8 text (for example `text/plain; charset=utf-8`), and an H1 in the response body. A catch-all HTML page can also return `200`. / 无登录发起 GET，检查 `200`、UTF-8 文本和正文 H1。兜底 HTML 也可能返回 `200`。
- [ ] **Link integrity / 链接有效性** — Follow every link to the final response. Verify a public, useful page matches the description. Prefer maintained Markdown equivalents where available. / 逐条检查最终响应，确认内容公开且与描述相符。有同步维护的 Markdown 版本时优先链接它。
- [ ] **Public content / 公开内容** — Review the text and all targets for credentials, private URLs, customer data, and temporary download links. Publish only stable public references. / 逐项排查密钥、内网地址、客户数据和临时下载链接，只保留稳定公开的资料。
- [ ] **Discoverability / 可发现性** — Check intentional crawl rules in `robots.txt`, sitemap URLs, page canonicals, and whether important facts appear in rendered HTML. Keep the llms.txt index current alongside these checks. / 核对 `robots.txt`、站点地图、canonical 与渲染后页面上的关键信息，发布时同步维护索引。
- [ ] **Release check / 发布验收** — Assign an owner. On docs, pricing, or URL changes, recheck the live file and its targets. Keep a dated record of the deployed URL, HTTP status, and link check. / 指定维护人。文档、价格或链接变更时复查线上文件及目标页，记录检查日期、地址与状态。

`llms.txt` is a proposed index for consumers that use it. Google documents its own requirements for AI features in Search. / `llms.txt` 是供支持它的工具使用的索引提案。Google 搜索的 AI 功能另有官方说明。[llms.txt proposal](https://llmstxt.org/#format) · [Google Search guidance](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)

## 15-point Next.js / Supabase vibe-code pre-launch security checklist / 15 项上线安全清单

Run on your own staging project with synthetic records. Seed a tenant owner, a second tenant’s user, and an admin if the app has one. Record positive and denied outcomes against the candidate build. Use the starter’s evidence fields and role matrix. [Copyable checklist / 可复制验收表](templates/vibecode-security-checklist.md)

在自有测试环境放入合成数据，准备租户所有者、另一租户用户，以及应用有该角色时的管理员。对候选版本记录允许和拒绝两类结果。

1. [ ] **Browser bundle / 浏览器产物** — Use only the Supabase publishable or legacy `anon` key on the client. Confirm privileged keys stay out of public variables and build output. / 客户端只用 publishable 或旧版 `anon` key，检查公开变量和构建产物中没有特权密钥。
2. [ ] **Secret lifecycle / 密钥生命周期** — Check repository history, deploy logs, and artifacts. Revoke or rotate confirmed leaks and review access records. / 检查 Git 历史、部署日志及构建产物，吊销或轮换已泄露密钥并复核访问记录。
3. [ ] **RLS coverage / RLS 覆盖** — Match grants and RLS status to the deployed list of Data API–exposed tables. / 用部署环境的 Data API 暴露表清单核对授权和逐表 RLS 状态。
4. [ ] **Read isolation / 读取隔离** — Confirm tenant members see permitted rows only, including lists, lookups, and exports. / 验证列表、详情和导出只能读取本角色获准的行。
5. [ ] **Write isolation / 写入隔离** — Test insert, update, and delete per role. Verify post-write ownership and tenant fields. / 按角色验收增删改，核对写入后的归属人与租户字段。
6. [ ] **Routes and actions / 路由与服务端操作** — Authorize each protected Route Handler and Server Action using verified identity and resource membership. / 每个受保护的路由和 Server Action 都校验可信身份及资源归属关系。
7. [ ] **Privileged database paths / 特权数据库路径** — Inventory admin clients, exposed views, and RPC grants. Confirm invoker behavior or document and authorize deliberate privilege elevation. / 盘点管理客户端、视图和 RPC 授权。核对调用者权限或记录有意提权及其授权检查。
8. [ ] **Storage policies / 文件存储策略** — Exercise private bucket permissions for listing, reading, writing, and deleting, plus signed URL expiry. / 核查私有桶的列表、读写、删除权限及签名链接有效期。
9. [ ] **Auth callbacks and cookies / 回调与 Cookie** — Allowlist callback and return destinations. Review cookie flags against the auth design. / 为登录回调和跳转目标设白名单，按认证方案核查 Cookie 属性。
10. [ ] **Private caching / 私有内容缓存** — Check user-specific responses across sessions and CDN cache hits. / 在不同会话及 CDN 缓存命中时核对私有页面和响应。
11. [ ] **Input and output / 输入输出** — Validate request bodies and uploads server-side. Use parameterized queries and safe rendering. / 服务端校验请求体及上传文件，使用参数化查询和安全的渲染方式。
12. [ ] **Webhooks / 回调事件** — Verify provider signatures before writes and confirm duplicate deliveries produce a single side effect. / 写入前校验服务商签名，确认重复投递只产生一次业务变更。
13. [ ] **Abuse limits / 资源消耗限制** — Cap login attempts, uploads, exports, and paid model calls at the server. / 在服务端限制登录尝试、上传、导出和付费模型调用。
14. [ ] **Build and environments / 构建与环境** — Review dependency advisories, lock the build, and keep preview credentials and data separate. / 检查依赖公告、锁定构建依赖，将预览环境的凭据及数据分离。
15. [ ] **Recovery and logs / 恢复与日志** — Redact sensitive fields, assign alert ownership, and prove a backup restore or rollback on a test environment. / 脱敏日志、为告警指定负责人，在测试环境验证备份恢复或回滚。

Check the provider guidance when deciding which keys belong in browser code and how policies evaluate each database operation. / 浏览器密钥与各数据库操作的策略语义，见官方文档。[Next.js environment variables](https://nextjs.org/docs/app/guides/environment-variables) · [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys) · [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)

## 9-dimension competitor rubric / 九维竞品评分表

For workflow tools, freeze the task, input, usage volume, and eligible plan before comparing. Agree on weights up front. For every score, save the plan and date, an evidence link or capture, and one sentence explaining the result. / 对比流程工具前，锁定任务、输入、用量、可用套餐及各维权重。每个分数附套餐与日期、证据链接或截图，以及一句评分理由。

| Dimension / 维度 | Weight / 权重 | Comparable evidence / 可比较的证据 |
| --- | ---: | --- |
| 1. Time to first workflow / 上手速度 | 10% | Steps and elapsed time from a blank workspace to the first successful run. / 从空白工作区到首次成功运行的步骤和耗时。 |
| 2. Connector depth / 连接器 | 12% | Same integration and input, with auth, event delivery, and rate-limit behavior recorded. / 用同一集成和输入，记录认证、事件投递及限流表现。 |
| 3. Flow composition / 流程编排 | 8% | Implement one branch and reuse one subflow. Record configuration and custom code. / 实现一个分支，复用一个子流程，记录配置和自定义代码。 |
| 4. Human approvals / 人工审批 | 14% | Route a request, delegate it, and check the escalation after a missed deadline. / 实测请求分派、转交以及超时升级。 |
| 5. Audit and export / 审计导出 | 14% | Export an approval and verify who acted, when, and which input drove the decision. / 导出审批记录，核对操作人、时间和决策输入。 |
| 6. Exceptions and replay / 异常及回放 | 12% | Retry one failed step and compare final output with the expected single execution. / 重试一个失败步骤，核对结果与只执行一次的预期相符。 |
| 7. Identity and policy / 身份与权限 | 12% | Check required SSO, roles, and org-level controls on the evaluated plan. / 按评测套餐核对必需的单点登录、角色与组织级权限。 |
| 8. Deployment flexibility / 部署选项 | 8% | Verify whether the required hosting, private worker, or region is available on the plan. / 核验套餐是否支持所需的托管方式、私有工作节点或部署地区。 |
| 9. Cost predictability / 成本透明度 | 10% | Price the same monthly use, including seats, retries, included actions, and overages. / 固定月用量测算成本，计入席位、重试、操作额度及超额费用。 |

Score each dimension from **1 to 5**. Use 1 for a confirmed gap, 2 for a manual workaround, 3 for support on the standard task, 4 for configurable exception handling, and 5 for meeting an advanced criterion agreed before testing. With full coverage, add `weight × rating ÷ 5` for a score out of 100, using weights as percentage points. Mark evidence gaps `N/V`. When coverage differs, compare only shared verified dimensions, rescale their weights to 100, and report verified coverage beside each score. / 每维 **1–5 分**。已确认缺失记 1，需手工绕行记 2，支持标准任务记 3，异常情况可配置记 4，满足事前约定的高级标准记 5。全量核验时累加 `权重百分点 × 评分 ÷ 5`，得到百分制总分。证据不足记 `N/V`。核验范围有差异时，只比较共同核验的维度，将其权重重新归一至 100，并公布核验覆盖率。

Example evidence row / 证据行示例：`Exceptions and replay | 4/5 | Pro | test date | run receipt | Failed step retried with one final output`.

## Fixed-price scope and turnaround / 固定报价与交付周期

Prices are listed in Starter, Standard and Premium order. Compare the scope of each tier at [AI Delivery Studio](https://studio.shihaoeth.site). / 价格按基础版、标准版、高级版排列。各档交付范围见[工作室服务目录](https://studio.shihaoeth.site/?lang=zh)。

| Deliverable / 交付件 | USD / 美元 | CNY / 人民币 |
| --- | --- | --- |
| GEO audit / GEO 审计 | $79 / $199 / $349 | ¥499 / ¥1,299 / ¥2,499 |
| Vibe-code app rescue / AI 编程项目急救 | $59 / $149 / $299 | ¥249 / ¥599 / ¥1,299 |
| Competitive benchmark deck / 竞品对标报告 | $69 / $149 / $249 | ¥199 / ¥399 / ¥699 |
| Data pipeline / 数据管道 | $39 / $89 / $169 | ¥99 / ¥249 / ¥499 |
| Contract matrix / 合同条款矩阵 | $149 / $299 / $499 | ¥249 / ¥499 / ¥899 |

Standard turnaround starts when we confirm the scope and inputs. / 标准版工期从范围和材料确认后起算。

| Standard scope / 标准版范围 | Turnaround / 周期 |
| --- | ---: |
| GEO audit, `llms.txt` and JSON-LD patches for up to 5 pages / GEO 审计、`llms.txt` 与最多 5 个页面的 JSON-LD 补丁 | 2 business days / 2 个工作日 |
| App fix, targeted security audit and prioritized changes / 项目修复、专项安全体检及按优先级排列的修改清单 | 3 business days / 3 个工作日 |
| Investor deck and scored matrix for up to 4 competitors / 路演演示稿及最多 4 家竞品的评分矩阵 | 5 business days / 5 个工作日 |
| Clean dataset, reusable script for one public source and run instructions / 单一公开来源的清洗数据集、可复用脚本及运行说明 | 5 business days / 5 个工作日 |
| Clause matrix comparing two drafts for counsel review / 两版协议的条款对照表，供律师复核 | 3 business days / 3 个工作日 |

For a scope check, send the public URL, repo scope, or a redacted example and the decision the deliverable needs to support. / 如需确认范围，请发公开网址、代码范围或脱敏样本，并说明这份交付要支撑的决定。[Email / 邮箱](mailto:shihaowei49@gmail.com)

## License / 许可

The checklists, rubric, and starter templates are available under CC BY 4.0. Credit AI Delivery Studio when reusing them and identify your changes. / 清单、评分表和起步模板按 CC BY 4.0 开放。复用时注明 AI Delivery Studio，并说明改动。[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
