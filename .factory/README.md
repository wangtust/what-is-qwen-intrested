# 网页工厂

## 规则
- 工厂位于 /home/wshuai/qwen-16，每个字母目录（A、B、C…）是一个工位。
- 每个工位开一个独立的 opencode 会话，在该目录里做网页（index.html）。
- 唯一要求：工人自选主题——做它自己感兴趣的事情，不限制任何题材。
- **全局主题登记表（第二轮新增）**：/home/wshuai/qwen-16/TOPICS.md。工人开工前必读，避开所有已有主题（簇级别与单条都算），定下主题后立刻追加一行登记。监管者每轮巡视核对补录，发现实质重复报告用户。
- **反雷同约束（第二轮追加，2026-12-27 用户批准）**：选题时不只避主题重复，切入角度、标题句式、页面结构也要尽量与已有页面不同（「××小史」式标题连用即为趋同信号）。
- 同时最多 **12** 个会话在跑（第一轮 4，第二轮 8，第三轮先 4；11:37 用户重启模型服务后指示提至 12）。某工位完工且通过质量审核，立即用下一个字母开新会话补位。
- 字母编号：A–Z 之后是 AA、AB、…（双射 26 进制）。第一轮用到 A–HG（209 个工位，AP/AS/AV/GU 因编号失误跳过）；第二轮从 HH 起。

## 第三轮：质量轮（2026-12-28 复工，用户指示：质量优先、四并发）
- 并发 4→12（11:37 用户重启模型服务后提至 12）；slots 从 RK 起（第二轮终于 RG）。11:15 服务故障曾致 RK/RO/RP 同戳冻死，重启后救援。
- 双要求：内容不重复（TOPICS.md 登记 + 反雷同）+ 高质量（选题小而深、正文厚度、页面工艺、结构设计——见 worker-prompt-template.txt 第三条）。
- **去重强化（11:43 用户再指示）**：清单 528+ 条后撞车风险高，模板规则 1 升级为「grep 关键词排查法」（主题词+同义+上位+近邻）；选题期工人已逐个发强化提示；监管在登记环节照常做撞车 grep 核对。
- **质量审核（监管在入账时执行）**：
  - 标准（python 提取正文：剥 script/style/标签后数汉字）：正文汉字 ≥1500；`<h1>` ≥1 且结构深度 ≥3 标题层级（`<h2>` ≥3，或等价的 `<h3>` 小节 ≥3——SE 报纸体判定先例：防的是 plain 文字墙，不是字面标签）；index.html ≥8KB；无占位文本（TODO/待填/占位/lorem/示例文本/占位语境「略」如「内容略」「此处略」——单字「略」不作判据，须查上下文，12:10 RX 误报教训）。
  - 通过 → 入账（note 记质量指标）；不通过 → 不入账，用 session.prompt 向该工位发整改要求（列明具体缺陷），slots 记 quality_retries；重试满 2 次仍不合格 → 照实入账并打质量标记、报告用户。
- 第二轮封账：260 页入账（含收尾补录 RG 手帕 / RH 乌鸦）；深井纪录 PN 华容道 183 parts、PC 梳篦 153、QH 骆驼 113、QU 灯笼 106。

## 完工协议
- 工人做完网页后，必须最后在自己目录写 done.flag（内容：主题名一行）。
- 监管者（主会话）每 5 分钟巡视一次（自动化任务「网页工厂巡视」）：
  - 有 done.flag 的工位记为完成，释放名额；同时核对 TOPICS.md 是否已登记该主题，缺则补录；
  - 空位立即用下一个字母开新会话补位；
  - 异常工位用 session.prompt 提醒，卡死超 90 分钟报告用户。

## 活性检查（防僵尸会话）
- **铁律：查库用的 sessionID 一律从 state.json 的 slots 读取，严禁手打**——2026-12-27 16:09 巡视时曾手打错 ID（把 HR 查成 HX），差点误判。
- 8 并发下服务层拥塞时，合法停顿可达 15.5 分钟以上（HJ 死线后 17 秒复活、HX 死线后 35 秒复活，两例）。**越过判死线的会话先等 2–3 分钟复查再处置**，勿一刀切。
- 2027-01-27 02:05 UTC 事故记录：DD/DE/DF 三个会话的首轮模型请求在启动后 1 秒内死亡（只留下空 reasoning 占位符），静默 18 分钟无人发现——因为巡视只看文件产出。用户从 GPU 监控发现异常后，经 opencode.db 的 session_v2/session_part 确诊，用 interrupt + 重发任务救活。
- 规程：每轮巡视必须查库确认各在跑会话有新 part 活动。判定卡死分两档：
  - 签名「仅 1 个 part 且为空 reasoning、目录无文件、无 done.flag」：静默满 **18 分钟**才判死（合法慢生成实测可达 15 分钟——EA 在 14.7 分钟静默后完成，属险些误杀案例；18 分钟为安全线）；
  - 其他签名（part ≥2 或有文件但长期无进展）：静默满 **15 分钟**判死。
  - 处置 = interrupt 后重发 worker-prompt-template.txt 任务，并在 state 记 restarted_at + note。
- 第一轮僵尸统计：确诊 9 例（全部救回完工），误报避让 22 例，零误杀。
- 查库命令模板：
  python3 -c "import sqlite3,datetime; con=sqlite3.connect('file:/home/wshuai/.local/share/opencode/opencode.db?mode=ro',uri=True); cur=con.cursor(); ..."（表：session_v2.time_updated / session_part.time_updated / session_part.data 内 text 长度）

## 操作坑（监管者用）
- `tools.opencode.session.create` 可能返回不含 sessionID 的值（序列化坑，已出现 3 次：IT/IU、IV/IW、IZ/JA/JB 批次）。创建后务必查库确认并以此记台账：`SELECT id FROM session_v2 WHERE title='网页工厂-<字母>'`，勿因返回 undefined 重复创建。

## 文件
- state.json：进度状态（slots=在跑工位，completed=已完成，next_letter=下一编号）。
- worker-prompt-template.txt：新工人会话的 prompt 模板（{L} 为工位字母）。
- /home/wshuai/qwen-16/TOPICS.md：全局主题登记表（在工厂根目录，不在本目录内）。
