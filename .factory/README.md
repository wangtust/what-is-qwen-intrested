# 网页工厂

## 规则
- 工厂位于 /home/wshuai/qwen-16，每个字母目录（A、B、C…）是一个工位。
- 每个工位开一个独立的 opencode 会话，在该目录里做网页（index.html）。
- 唯一要求：工人自选主题——做它自己感兴趣的事情。
- 同时最多 4 个会话在跑。某工位完工，立即开下一个字母目录的新会话补位。
- 字母编号：A–Z 之后是 AA、AB、…（双射 26 进制）。

## 完工协议
- 工人做完网页后，必须最后在自己目录写 done.flag（内容：主题名一行）。
- 监管者（主会话）每 5 分钟巡视一次（自动化任务「网页工厂巡视」）：
  - 有 done.flag 的工位记为完成，释放名额；
  - 空位立即用下一个字母开新会话补位；
  - 异常工位用 session.prompt 提醒，卡死超 90 分钟报告用户。

## 活性检查（防僵尸会话）
- 2027-01-27 02:05 UTC 事故记录：DD/DE/DF 三个会话的首轮模型请求在启动后 1 秒内死亡（只留下空 reasoning 占位符），静默 18 分钟无人发现——因为巡视只看文件产出。用户从 GPU 监控发现异常后，经 opencode.db 的 session_v2/session_part 确诊，用 interrupt + 重发任务救活。
- 规程：每轮巡视必须查库确认各在跑会话有新 part 活动。判定卡死 = 超 15 分钟无新 part 且目录无新文件且无 done.flag（单次 write 生成可能安静 5-10 分钟，属正常）。处置 = interrupt 后重发 worker-prompt-template.txt 任务。
- 查库命令模板：
  python3 -c "import sqlite3,datetime; con=sqlite3.connect('file:/home/wshuai/.local/share/opencode/opencode.db?mode=ro',uri=True); cur=con.cursor(); ..."（表：session_v2.time_updated / session_part.time_updated）


## 文件
- state.json：进度状态（slots=在跑工位，completed=已完成，next_letter=下一编号）。
- worker-prompt-template.txt：新工人会话的 prompt 模板（{L} 为工位字母）。
