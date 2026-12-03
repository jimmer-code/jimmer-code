<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jimmer — Systems, Verification & AI Tooling" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://x.com/JimmerAI"><strong>𝕏 @JimmerAI</strong></a>
  &nbsp;·&nbsp;
  <a href="https://world.acity.me"><strong>world.acity.me</strong></a>
  &nbsp;·&nbsp;
  <a href="https://skill.lemonation.cloud"><strong>skill.lemonation.cloud</strong></a>
</p>

### Engineering Focus

| Domain | Core Stack & Methods |
| :--- | :--- |
| **Systems & Native Runtime** | Rust · WebAssembly (WASM) · Kotlin · Android NDK · Swift (macOS Accessibility) |
| **AI & Formal Verification** | Z3 Invariant Proving · Deterministic Fact Gates · MCP Servers · ONNX Runtime |
| **Full-Stack Web & Product** | TypeScript · React · Next.js · Python · D3 · Zero-DB Static Pipelines |

### Selected Engineering

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://world.acity.me">
        <img src="./assets/world.jpg" alt="World Today — 3D Asia-Centred News Globe" width="100%" />
      </a>
      <br /><br />
      <strong>World Today · 今日世界</strong>
      <br />
      <sub><a href="https://world.acity.me">Live</a> · <a href="https://github.com/jimmer-code/jimmy-world">Source</a> · <code>Python</code> <code>D3</code> <code>Z3</code> <code>LLM</code></sub>
      <p>Asia-centred 3D news globe publishing two Chinese editions daily alongside A-share recaps, Fed rate expectations, and shipping data. Uses <strong>Z3-proved pipeline invariants</strong> and <strong>14 deterministic fact gates</strong> to prevent LLM hallucinations.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://poker.acity.me">
        <img src="./assets/poker.jpg" alt="Pixel Poker — In-Browser WASM GTO Solver" width="100%" />
      </a>
      <br /><br />
      <strong>Pixel Poker · 德州牌室</strong>
      <br />
      <sub><a href="https://poker.acity.me">Live</a> · <a href="https://github.com/jimmer-code/pixel-poker">Source</a> · <code>Rust</code> <code>WASM</code> <code>TypeScript</code> <code>React</code></sub>
      <p>Interactive GTO Texas Hold'em trainer with AI opponents, daily drills, leak reports, and an equity calculator. Wraps open-source <code>postflop-solver</code> for both batch solving and <strong>in-browser WASM</strong> with verified output parity.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jimmer-code/chess-coach">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-chess-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-chess-light.svg" />
          <img src="./assets/card-chess-light.svg" alt="Chessy — Android NDK Dual-Engine Chess Coach" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>Chessy · On-Device Chess Coach</strong>
      <br />
      <sub><a href="https://github.com/jimmer-code/chess-coach">Source</a> · <code>Kotlin</code> <code>Android NDK</code> <code>ONNX</code> <code>Stockfish</code></sub>
      <p>Offline Android chess app pairing a human-like <strong>Maia (ONNX)</strong> opponent with a native <strong>Stockfish</strong> coach that renders openings, opponent intent, and best continuations directly onto the Jetpack Compose board.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jimmer-code/jq-docs-mcp">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-mcp-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-mcp-light.svg" />
          <img src="./assets/card-mcp-light.svg" alt="jq-docs-mcp — JoinQuant API Docs MCP Server" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>jq-docs-mcp · JoinQuant MCP Server</strong>
      <br />
      <sub><a href="https://github.com/jimmer-code/jq-docs-mcp">Source</a> · <code>MCP</code> <code>Quant</code> <code>LLM Tooling</code></sub>
      <p>Model Context Protocol server indexing <strong>221 JoinQuant API functions</strong> and <strong>2,479 fields</strong>, grounding coding agents in exact quantitative API documentation rather than memorized signatures.</p>
    </td>
  </tr>
</table>

### Live Products & Tooling

| Project | What It Does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **Hotel Radar** | Daily Southeast Asia hospitality intelligence styled as a vintage newspaper — 39 sources, 17 hotel groups, citation provenance, zero-DB static build | `Python` `LLM` | [Live](https://hotel.acity.me) · [Code](https://github.com/jimmer-code/hotel-radar) |
| **Subway Typing** | Typing game along real metro lines across 18 cities (Full/Double Pinyin, Jyutping, English) with live 1v1 racing | `TypeScript` `Next.js` | [Live](https://typing.lemonation.cloud) · [Code](https://github.com/jimmer-code/subway-typing) |
| **SportsBoard** | Pixel-art live dashboard for NBA, tennis, and F1 with standings, season archives, and an OpenF1 real-time Pit Wall | `Python` `React` `Flask` | [Live](https://sport.lemonation.cloud) · [Code](https://github.com/jimmer-code/sports-board) |
| **Skill Shelf** | Installable skills directory for coding agents — one-line setup for Claude Code, Codex, and OpenCode | `AI Agents` | [Live](https://skill.lemonation.cloud) |
| **codex-retry** | Background macOS daemon using native Accessibility APIs (no OCR) to auto-click Retry when Codex/ChatGPT hits capacity | `Swift` `macOS` | [Code](https://github.com/jimmer-code/codex-retry) |
| **Fold Reader** | Offline EPUB reader built for foldables with true two-page spreads and paragraph-aligned bilingual text | `Kotlin` `Compose` | [Code](https://github.com/jimmer-code/fold-reader) |
| **dsh-next-message** | Next-message prediction plugin for agent chat UIs with inline ghost-text and `Tab` acceptance | `JavaScript` `LLM` | [Code](https://github.com/jimmer-code/dsh-next-message) |

<details>
<summary><strong>More Shipped & Side Projects</strong> (Lemonation News, Orange Reader, NBA GM Sim, Spotify → QQ Music)</summary>
<br />

- **[Lemonation News](https://news.acity.me)** — Automated Chinese mirror translating Bloomberg, The Guardian, The Verge, and Al Jazeera.
- **[Orange Reader](https://github.com/jimmer-code/orange-reader)** — Android English ePub reader with an offline dictionary and optional BYO-AI integration.
- **[nba2k](https://github.com/jimmer-code/nba2k)** — Playable NBA General Manager simulator built with Next.js and TypeScript.
- **[spotify-sync-qqmusic](https://github.com/jimmer-code/spotify-sync-qqmusic)** — Automated daily Spotify → QQ Music playlist synchronization.

</details>
