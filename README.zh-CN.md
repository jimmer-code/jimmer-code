<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jimmer — 系统工程、形式化验证与 AI 工具链" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://x.com/JimmerAI"><strong>𝕏 @JimmerAI</strong></a>
  &nbsp;·&nbsp;
  <a href="https://world.acity.me"><strong>world.acity.me</strong></a>
  &nbsp;·&nbsp;
  <a href="https://skill.lemonation.cloud"><strong>skill.lemonation.cloud</strong></a>
</p>

### 工程方向与技术域

| 能力域 | 核心技术栈与方法 |
| :--- | :--- |
| **系统底层与端侧运行** | Rust · WebAssembly (WASM) · Kotlin · Android NDK · Swift（macOS Accessibility） |
| **AI 工程与确定性验证** | Z3 不变量证明 · 确定性事实闸门 · MCP 协议服务 · ONNX 端侧推理 |
| **全栈产品与数据管线** | TypeScript · React · Next.js · Python · D3 · 零数据库静态构建 |

### 核心工程代表作

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://world.acity.me">
        <img src="./assets/world.jpg" alt="今日世界 — 亚洲中心 3D 地球新闻态势站" width="100%" />
      </a>
      <br /><br />
      <strong>今日世界 · World Today</strong>
      <br />
      <sub><a href="https://world.acity.me">在线访问</a> · <a href="https://github.com/jimmer-code/jimmy-world">源码</a> · <code>Python</code> <code>D3</code> <code>Z3</code> <code>LLM</code></sub>
      <p>以亚洲为中心的 3D 地球新闻态势站，每日发布两版中文全球动态，集成 A 股复盘、美联储预期与航运数据。引入 <strong>Z3 形式化不变量证明</strong>与 <strong>14 道确定性事实闸门</strong>，从流水线底层杜绝 LLM 幻觉。</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://poker.acity.me">
        <img src="./assets/poker.jpg" alt="Pixel Poker — 浏览器端 WASM 德州 GTO 求解器" width="100%" />
      </a>
      <br /><br />
      <strong>德州牌室 · Pixel Poker</strong>
      <br />
      <sub><a href="https://poker.acity.me">在线访问</a> · <a href="https://github.com/jimmer-code/pixel-poker">源码</a> · <code>Rust</code> <code>WASM</code> <code>TypeScript</code> <code>React</code></sub>
      <p>面向实战的 GTO 德州扑克训练场，提供 AI 对战、每日局面快练、漏洞报告与胜率计算。基于开源 <code>postflop-solver</code> 同时封装后端批量求解与<strong>浏览器端 WASM 求解</strong>，并保证两端数值结果严格一致。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jimmer-code/chess-coach">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-chess-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-chess-light.svg" />
          <img src="./assets/card-chess-light.svg" alt="Chessy — Android NDK 双引擎国际象棋教练" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>Chessy · 端侧双引擎国际象棋教练</strong>
      <br />
      <sub><a href="https://github.com/jimmer-code/chess-coach">源码</a> · <code>Kotlin</code> <code>Android NDK</code> <code>ONNX</code> <code>Stockfish</code></sub>
      <p>完全离线运行的安卓国际象棋应用，将拟人化 <strong>Maia（ONNX）</strong>对手与原生 <strong>Stockfish</strong> 教练结合，直接在 Jetpack Compose 棋盘上绘制开局思路、对手意图与最佳续着。</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jimmer-code/jq-docs-mcp">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-mcp-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-mcp-light.svg" />
          <img src="./assets/card-mcp-light.svg" alt="jq-docs-mcp — 聚宽量化 API 文档 MCP 服务器" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>jq-docs-mcp · 聚宽量化 API 文档服务</strong>
      <br />
      <sub><a href="https://github.com/jimmer-code/jq-docs-mcp">源码</a> · <code>MCP</code> <code>Quant</code> <code>LLM Tooling</code></sub>
      <p>面向编程 Agent 的 MCP 服务器，结构化索引 <strong>221 个聚宽量化函数</strong>与 <strong>2,479 个字段</strong>，让模型实时查询真实文档而非依赖记忆编造接口。</p>
    </td>
  </tr>
</table>

### 在线产品与工具

| 项目 | 核心能力 | 技术栈 | 入口 |
| :--- | :--- | :--- | :--- |
| **旅界雷达 Hotel Radar** | 东南亚酒店业每日情报，复古报纸版式；39 个信源、17 家集团对比，引文溯源防幻觉，零数据库纯静态发布 | `Python` `LLM` | [在线](https://hotel.acity.me) · [源码](https://github.com/jimmer-code/hotel-radar) |
| **地铁打字 Subway Typing** | 18 座城市真实地铁线路逐站打字竞速，支持全拼、双拼、粤拼、英文及实时 1v1 联机 | `TypeScript` `Next.js` | [在线](https://typing.lemonation.cloud) · [源码](https://github.com/jimmer-code/subway-typing) |
| **看球啦 SportsBoard** | 像素风 NBA / 网球 / F1 实时体育看板，内置东西部排名、赛季档案与 OpenF1 实时 Pit Wall | `Python` `React` `Flask` | [在线](https://sport.lemonation.cloud) · [源码](https://github.com/jimmer-code/sports-board) |
| **技能书架 Skill Shelf** | AI 编程助手技能分发站，一条指令为 Claude Code、Codex、OpenCode 安装技能 | `AI Agents` | [在线](https://skill.lemonation.cloud) |
| **codex-retry** | macOS 后台守护工具，基于系统 Accessibility API（无需 OCR）在 Codex/ChatGPT 满载时自动重试 | `Swift` `macOS` | [源码](https://github.com/jimmer-code/codex-retry) |
| **对页 Fold Reader** | 专为折叠屏设计的离线 EPUB 阅读器，内屏真双页排版，支持中英译本逐段左右对齐 | `Kotlin` `Compose` | [源码](https://github.com/jimmer-code/fold-reader) |
| **dsh-next-message** | Agent 对话界面下一句预测插件，输入框内联灰字补全，按 `Tab` 一键填入 | `JavaScript` `LLM` | [源码](https://github.com/jimmer-code/dsh-next-message) |

<details>
<summary><strong>更多上线与实验项目</strong>（柠檬新闻、Orange Reader、NBA 总经理模拟器、Spotify 歌单同步）</summary>
<br />

- **[柠檬新闻 Lemonation News](https://news.acity.me)** — 自动抓取、翻译并发布 Bloomberg、卫报、The Verge、半岛电视台中文镜像。
- **[Orange Reader](https://github.com/jimmer-code/orange-reader)** — 安卓英文原版书 ePub 阅读器，内置离线词典，可选接入自有 AI。
- **[nba2k](https://github.com/jimmer-code/nba2k)** — 基于 Next.js 与 TypeScript 构建的可玩 NBA 总经理模拟器。
- **[spotify-sync-qqmusic](https://github.com/jimmer-code/spotify-sync-qqmusic)** — 每日自动将 Spotify 歌单同步至 QQ 音乐。

</details>
