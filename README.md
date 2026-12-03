### Hi, I'm Jimmer 👋

独立开发者。我和一群 AI Agent 一起工作：我负责想清楚要什么、定规则、把关质量，Agent 负责大部分代码。这样一个人也能把想法做成每天有人在用的线上产品，从数据管线、网页、安卓 App 到 MCP 工具都有。

<sub>Indie developer working with a team of AI agents: I decide what to build, set the rules and own the quality bar; the agents write most of the code. That is how one person ships real products people use every day — data pipelines, web apps, Android apps and MCP tools.</sub>

[𝕏 @JimmerAI](https://x.com/JimmerAI) · [world.acity.me](https://world.acity.me) · [lemonation.cloud](https://skill.lemonation.cloud)

---

#### 正在运行的产品 · Live products

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://world.acity.me"><img src="assets/world.jpg" alt="今日世界 World Today"></a>
      <br><b><a href="https://github.com/jimmer-code/jimmy-world">今日世界 · World Today</a></b>
      <br>以亚洲为中心的 3D 地球新闻态势站，每天两版中文「世界上发生了什么」，配 A 股复盘、美联储预期和航运数据。LLM 写稿，14 道确定性事实闸门防幻觉。
      <br><sub>An Asia-centred news globe with two Chinese editions a day, markets and macro data. LLM-written, guarded by 14 deterministic fact gates.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://hotel.acity.me"><img src="assets/hotel.jpg" alt="旅界雷达 Hotel Radar"></a>
      <br><b><a href="https://github.com/jimmer-code/hotel-radar">旅界雷达 · Hotel Radar</a></b>
      <br>东南亚酒店业每日情报，做成一份老报纸：签约台账、汇率与经营晴雨、17 家集团对比。39 个信源，零数据库纯静态发布。
      <br><sub>A daily Southeast Asia hospitality briefing designed as a vintage newspaper. 39 sources, no database, fully static.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://poker.acity.me"><img src="assets/poker.jpg" alt="Pixel Poker"></a>
      <br><b><a href="https://github.com/jimmer-code/pixel-poker">Pixel Poker · 德州牌室</a></b>
      <br>边和 AI 打牌边学 GTO：每日训练、局面快练、漏洞报告和算牌器。基于开源 postflop-solver 封装批量求解和浏览器 WASM，两边结果一致。
      <br><sub>Learn GTO poker by playing AI opponents: daily drills, leak reports, equity calculator. Solver wrapped for both batch and in-browser WASM.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://typing.lemonation.cloud"><img src="assets/typing.jpg" alt="地铁打字 Subway Typing"></a>
      <br><b><a href="https://github.com/jimmer-code/subway-typing">地铁打字 · Subway Typing</a></b>
      <br>在真实地铁线路上逐站打站名：18 座城市，全拼、双拼、粤拼、英文，单机挑战加 1 对 1 联机竞速。
      <br><sub>Type your way along real metro lines in 18 cities, with pinyin, Cantonese and English input and live 1v1 races.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sport.lemonation.cloud"><img src="assets/sport.jpg" alt="看球啦 SportsBoard"></a>
      <br><b><a href="https://github.com/jimmer-code/sports-board">看球啦 · SportsBoard</a></b>
      <br>像素风体育看板：NBA、网球、F1 的赛程和直播比分，附东西部排名、F1 赛季档案和基于 OpenF1 的实时 Pit Wall。
      <br><sub>Pixel-art live sports dashboard for NBA, tennis and F1, with standings, a season archive and an OpenF1 Pit Wall.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://news.acity.me"><img src="assets/news.jpg" alt="柠檬新闻 Lemonation News"></a>
      <br><b><a href="https://news.acity.me">柠檬新闻 · Lemonation News</a></b>
      <br>Bloomberg、卫报、The Verge、半岛电视台的中文镜像，自动抓取、翻译、发布。
      <br><sub>Chinese mirror of major English-language outlets, scraped, translated and published automatically.</sub>
    </td>
  </tr>
</table>

#### Agent 与 MCP 工具 · Agent & MCP tools

- **[jq-docs-mcp](https://github.com/jimmer-code/jq-docs-mcp)**：聚宽量化 API 文档 MCP 服务器，内置 221 个函数和 2,479 个字段，让模型查真文档而不是靠记忆。<sub>JoinQuant API docs as an MCP server.</sub>
- **[dsh-next-message](https://github.com/jimmer-code/dsh-next-message)**：预测你的下一条消息，输入框显示灰字，按 Tab 填入。<sub>Next-message prediction plugin for an agent chat UI.</sub>
- **[技能书架](https://skill.lemonation.cloud)**：给 AI 编程助手装技能的书架，复制一句指令，交给 Claude Code、Codex 或 OpenCode 自动安装。<sub>Installable skills for coding agents.</sub>
- **[codex-retry](https://github.com/jimmer-code/codex-retry)**：Codex / ChatGPT 桌面端提示模型满载时自动点「重试」，后台运行，不用 OCR。<sub>Auto-retry for the Codex macOS app when the model is at capacity.</sub>

#### 安卓 · Android

- **[Chessy](https://github.com/jimmer-code/chess-coach)**：像真人的对手（Maia）加 Stockfish 教练，把开局、对手意图和下一步直接画在棋盘上。<sub>Chess with a human-like opponent and an on-board coach.</sub>
- **[对页 Fold Reader](https://github.com/jimmer-code/fold-reader)**：为折叠屏做的离线 EPUB 阅读器，内屏真双页排版，中英译本逐段左右对齐。<sub>Offline EPUB reader for foldables with true two-page spreads and side-by-side bilingual text.</sub>
- **[Orange Reader](https://github.com/jimmer-code/orange-reader)**：英文原版书阅读器，带离线词典，可选接入自己的 AI。<sub>ePub reader with an offline dictionary and optional AI.</sub>

#### 其他 · More

- **[nba2k](https://github.com/jimmer-code/nba2k)**：可以玩的 NBA 总经理模拟器。<sub>A playable NBA GM simulator.</sub>
- **[spotify-sync-qqmusic](https://github.com/jimmer-code/spotify-sync-qqmusic)**：Spotify 歌单每天自动同步到 QQ 音乐。<sub>Daily Spotify → QQ Music playlist sync.</sub>

---

#### 我怎么做东西 · How I build

- **Agent 写代码，我定规则。** 每个项目有一份 `AGENTS.md` 讲清边界和约束，几个 Agent 并行开发、交叉审查。<sub>Agents write the code; I write the rules. Every repo has an `AGENTS.md`, agents work in parallel and review each other.</sub>
- **事实交给代码，不交给模型。** 涨跌、时间、数字这类事实都由确定性代码计算，LLM 只负责写作，输出再过一道校验闸门。<sub>Facts come from deterministic code, never from the model; LLM output is validated before it ships.</sub>
- **做完就上线。** 小服务器加静态发布，用 cron 和 launchd 调度，统一监控，成本很低。<sub>Ship it: small servers, static publishing, cron/launchd and one ops hub.</sub>

<sub>TypeScript · Python · Kotlin · Swift · React · Next.js · Jetpack Compose · MCP · Claude / GPT / DeepSeek</sub>
