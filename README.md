<a id="top"></a>

<p align="center"><img src="assets/banner.svg" width="100%" alt="Awesome Skills and MCP. Wires run from SKILL.md and MCP to Gemini CLI, Codex, Claude Code, Cursor, GitHub Copilot, OpenCode, Qwen Code and Kimi Code."></p>

<p align="center">
  <img src="https://img.shields.io/badge/Entries-105-10201b?style=for-the-badge" alt="Entries: 105">
  <img src="https://img.shields.io/badge/Checked-2026.12.30-10201b?style=for-the-badge" alt="Checked: 2026.12.30">
  <a href="https://github.com/Levi-crown/utos-extension"><img src="https://img.shields.io/badge/Featured-Utos-1d4ed8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Featured: Utos"></a>
</p>

<p align="center">
  <b>Popular agent skills and MCP servers, sorted by what you want to do.</b><br>
  <sub>Works across Gemini, Codex, Claude, Cursor, Copilot, OpenCode, Qwen, Kimi, and more.</sub>
</p>

<p align="center">
  <a href="#general-and-design"><img src="assets/general-and-design.svg" width="49%" alt="General and design: Design, writing, Notion, Figma, n8n"></a>
  <a href="#research-and-papers"><img src="assets/research-and-papers.svg" width="49%" alt="Research and papers: arXiv, Zotero, Overleaf, writing"></a>
</p>
<p align="center">
  <a href="#coding"><img src="assets/coding.svg" width="49%" alt="Coding: Workflows, docs, databases, testing"></a>
  <a href="#pentesting-and-security"><img src="assets/pentesting-and-security.svg" width="49%" alt="Pentesting and security: Recon, CTF, Ghidra, Burp, IDA"></a>
</p>
<p align="center">
  <a href="#video-automation"><img src="assets/video-automation.svg" width="49%" alt="Video automation: Remotion, FFmpeg, Resolve, Premiere"></a>
  <a href="#3d-and-cad"><img src="assets/3d-and-cad.svg" width="49%" alt="3D and CAD: Blender, Three.js, KiCad, AutoCAD"></a>
</p>
<p align="center">
  <a href="#game-development"><img src="assets/game-development.svg" width="49%" alt="Game development: Unity, Godot, Unreal, Roblox"></a>
  <a href="#more-lists"><img src="assets/more-lists.svg" width="49%" alt="More lists: Bigger collections to dig through"></a>
</p>

## Featured: Utos

<a href="https://github.com/Levi-crown/utos-extension"><img src="https://raw.githubusercontent.com/Levi-crown/utos-extension/main/assets/logo.svg" width="72" align="left" hspace="12" alt="Utos logo"></a>

**[Utos](https://github.com/Levi-crown/utos-extension)** is a side panel for Chrome, Edge, and other Chromium browsers. It lets your AI see, click, and type in the page you have open. *Utos* is Filipino for "command".

<br clear="left">

<p align="center"><a href="https://github.com/Levi-crown/utos-extension"><img src="https://raw.githubusercontent.com/Levi-crown/utos-extension/main/assets/tour/hero.webp" width="100%" alt="Utos opens Wikipedia, searches for Mayon, and answers how tall it is"></a></p>

| Use it with | How |
| :--- | :--- |
| **Gemini** | Your Google account, through the Antigravity CLI |
| **ChatGPT** | Your ChatGPT account |
| **API key** | OpenAI, Gemini, Anthropic, OpenRouter, xAI, DeepSeek, Mistral, Qwen, Kimi, GLM, and more |
| **Local models** | Ollama, LM Studio, or another OpenAI-compatible server |
| **MCP** | Claude Code, Codex, or another app that supports MCP |

It asks before it acts by default, and it also takes skills and MCP servers of its own. Free for personal use, and still in beta. [See what has been tested and how to install it](https://github.com/Levi-crown/utos-extension#install).

<sub>Utos is made by the owner of this list.</sub>

## Set up your agent

### Add a skill

The [`skills`](https://github.com/vercel-labs/skills) installer supports more than 70 agents. Give it a repo and the agent you use:

```bash
npx skills add anthropics/skills -a gemini-cli
```

| Agent | `-a` name | Project skills folder |
| :--- | :--- | :--- |
| Gemini CLI | `gemini-cli` | `.agents/skills/` |
| Antigravity | `antigravity` | `.agents/skills/` |
| Codex | `codex` | `.agents/skills/` |
| Claude Code | `claude-code` | `.claude/skills/` |
| Cursor | `cursor` | `.agents/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` |
| OpenCode | `opencode` | `.agents/skills/` |
| Qwen Code | `qwen-code` | `.agents/skills/` |
| Kimi Code | `kimi-code-cli` | `.agents/skills/` |
| Grok Build | `grok` | `.agents/skills/` |
| Cline | `cline` | `.agents/skills/` |
| Goose | `goose` | `.agents/skills/` |
| Windsurf | `windsurf` | `.agents/skills/` |
| Zed | `zed` | `.agents/skills/` |
| Pi | `pi` | `.agents/skills/` |
| OpenClaw | `openclaw` | `.agents/skills/` |
| Continue | `continue` | `.continue/skills/` |
| Trae | `trae` | `.trae/skills/` |

[See every supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Some repos need their own installer, so check the README of the one you want.

### Add an MCP server

These examples add Playwright. Swap in the name and command of the server you want.

| Agent | Command or place |
| :--- | :--- |
| Gemini CLI | `gemini mcp add playwright npx @playwright/mcp@latest` |
| Codex | `codex mcp add playwright npx @playwright/mcp@latest` |
| Claude Code | `claude mcp add playwright npx @playwright/mcp@latest` |
| Qwen Code | `qwen mcp add playwright npx @playwright/mcp@latest` |
| Grok Build | `grok mcp add playwright -- npx @playwright/mcp@latest` |
| Amp | `amp mcp add playwright -- npx @playwright/mcp@latest` |
| Droid | `droid mcp add playwright "npx @playwright/mcp@latest"` |
| GitHub Copilot CLI | Type `/mcp add` |
| Kimi Code | Type `/mcp-config` |
| Cursor | Cursor Settings, MCP, Add new MCP Server |
| Goose | Advanced settings, Extensions, Add custom extension |
| Warp | Settings, AI, Manage MCP Servers, Add |

<details>
<summary><b>Config for Antigravity, Windsurf, Kiro, Cline, LM Studio, and most other apps</b></summary>

Put this in the MCP config file of your app:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

OpenCode uses its own format. See the [OpenCode MCP docs](https://opencode.ai/docs/mcp-servers/).

</details>

> [!WARNING]
> A listing here is not a security review. Skills and MCP servers can run code and read your files, so check the source before installing. Use the pentesting tools only on systems you own or have written permission to test.

## General and design

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**skills**](https://github.com/anthropics/skills)<br><sub>anthropics</sub> | `Skill` | 213.6k | Anthropic's public Agent Skills repository |
| [**taste-skill**](https://github.com/Leonxlnx/taste-skill)<br><sub>Leonxlnx</sub> | `Skill` | 135.2k | Art direction and browser checks for better-looking pages |
| [**impeccable**](https://github.com/pbakaus/impeccable)<br><sub>pbakaus</sub> | `Skill` | 133.4k | Design vocabulary with polish, critique, and audit commands |
| [**servers**](https://github.com/modelcontextprotocol/servers)<br><sub>modelcontextprotocol</sub> | `MCP` | 93.3k | Reference MCP servers |
| [**humanizer**](https://github.com/blader/humanizer)<br><sub>blader</sub> | `Skill` | 85.9k | Removes signs of AI-generated writing from text |
| [**marketingskills**](https://github.com/coreyhaines31/marketingskills)<br><sub>coreyhaines31</sub> | `Skill` | 69.5k | CRO, copywriting, SEO, and analytics |
| [**obsidian-skills**](https://github.com/obsidianmd/obsidian-skills)<br><sub>obsidianmd</sub> | `Skill` | 60.3k | Obsidian, Markdown, Bases, and JSON Canvas |
| [**skills**](https://github.com/vercel-labs/skills)<br><sub>vercel-labs</sub> | `Tool` | 45.7k | Installs skills into almost any coding agent |
| [**skills**](https://github.com/openai/skills)<br><sub>openai</sub> | `Skill` | 30.9k | OpenAI's skills catalog for Codex |
| [**n8n-mcp**](https://github.com/czlonkowski/n8n-mcp)<br><sub>czlonkowski</sub> | `MCP` | 23.5k | Build, test, and debug n8n workflows |
| [**Figma-Context-MCP**](https://github.com/GLips/Figma-Context-MCP)<br><sub>GLips</sub> | `MCP` | 16.5k | Gives agents Figma layout data |
| [**gemini-skills**](https://github.com/google-gemini/gemini-skills)<br><sub>google-gemini</sub> | `Skill` | 8.7k | Google's skills for the Gemini API and SDK |
| [**notion-mcp-server**](https://github.com/makenotion/notion-mcp-server)<br><sub>makenotion</sub> | `MCP` | 4.8k | Notion's official MCP server |

<p align="right"><a href="#top">Back to top</a></p>

## Research and papers

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**last30days-skill**](https://github.com/mvanhorn/last30days-skill)<br><sub>mvanhorn</sub> | `Skill` | 88.9k | Researches a topic across Reddit, X, YouTube, HN, and more |
| [**scientific-agent-skills**](https://github.com/K-Dense-AI/scientific-agent-skills)<br><sub>K-Dense-AI</sub> | `Skill` | 62.2k | Biology, chemistry, medicine, and other science skills |
| [**academic-research-skills**](https://github.com/Imbad0202/academic-research-skills)<br><sub>Imbad0202</sub> | `Skill` | 62.2k | Research, write, review, revise, and finalize a paper |
| [**apify-mcp-server**](https://github.com/apify/apify-mcp-server)<br><sub>apify</sub> | `MCP` | 23.1k | Extract data from websites and social media |
| [**Auto-claude-code-research-in-sleep**](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)<br><sub>wanshuiyin</sub> | `Skill` | 21.5k | Autonomous ML research with cross-model review |
| [**AI-Research-SKILLs**](https://github.com/Orchestra-Research/AI-Research-SKILLs)<br><sub>Orchestra-Research</sub> | `Skill` | 15.5k | AI research and engineering skills |
| [**Research-Paper-Writing-Skills**](https://github.com/Master-cai/Research-Paper-Writing-Skills)<br><sub>Master-cai</sub> | `Skill` | 9.3k | Paper writing for ML, CV, and NLP |
| [**firecrawl-mcp-server**](https://github.com/firecrawl/firecrawl-mcp-server)<br><sub>firecrawl</sub> | `MCP` | 8.2k | Web search, scraping, and crawling |
| [**zotero-mcp**](https://github.com/54yyyu/zotero-mcp)<br><sub>54yyyu</sub> | `MCP` | 6.7k | Connects a Zotero library to AI assistants |
| [**claude-scholar**](https://github.com/Galaxy-Dawn/claude-scholar)<br><sub>Galaxy-Dawn</sub> | `Skill` | 6.3k | Semi-automated academic research assistant |
| [**paper-search-mcp**](https://github.com/openags/paper-search-mcp)<br><sub>openags</sub> | `MCP` | 3.4k | Search and download papers from arXiv, PubMed, bioRxiv, and more |
| [**arxiv-mcp-server**](https://github.com/blazickjp/arxiv-mcp-server)<br><sub>blazickjp</sub> | `MCP` | 3.4k | arXiv reading, BibTeX, and topic watches |
| [**DeepPaperNote**](https://github.com/917Dhj/DeepPaperNote)<br><sub>917Dhj</sub> | `Skill` | 1.6k | Turns a paper into an Obsidian note |
| [**gs-skills**](https://github.com/cookjohn/gs-skills)<br><sub>cookjohn</sub> | `Skill` | 558 | Google Scholar search, citation tracking, and Zotero export |
| [**paper2anything**](https://github.com/QuZhan51496/paper2anything)<br><sub>QuZhan51496</sub> | `Skill` | 526 | Turns a paper PDF into slides, a poster, or a webpage |
| [**labrat**](https://github.com/fcakyon/labrat)<br><sub>fcakyon</sub> | `Skill` | 515 | Paper reproduction, experiment design, and paper review |
| [**nature-academic-search**](https://github.com/wp-a/nature-academic-search)<br><sub>wp-a</sub> | `Skill` | 462 | Literature search and citation verification; also an MCP server |
| [**Google-Scholar-MCP-Server**](https://github.com/JackKuo666/Google-Scholar-MCP-Server)<br><sub>JackKuo666</sub> | `MCP` | 442 | Google Scholar search |
| [**OverleafMCP**](https://github.com/mjyoo2/OverleafMCP)<br><sub>mjyoo2</sub> | `MCP` | 388 | Read and update Overleaf LaTeX projects |

<p align="right"><a href="#top">Back to top</a></p>

## Coding

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**skills**](https://github.com/mattpocock/skills)<br><sub>mattpocock</sub> | `Skill` | 361.4k | Engineering skills from Matt Pocock's own agent setup |
| [**superpowers**](https://github.com/obra/superpowers)<br><sub>obra</sub> | `Skill` | 345.7k | Skills framework and software development methodology |
| [**ponytail**](https://github.com/DietrichGebert/ponytail)<br><sub>DietrichGebert</sub> | `Skill` | 222.2k | Pushes the agent toward the least code that works |
| [**gstack**](https://github.com/garrytan/gstack)<br><sub>garrytan</sub> | `Skill` | 146.5k | Code review, QA, and a guard against destructive commands |
| [**agent-skills**](https://github.com/addyosmani/agent-skills)<br><sub>addyosmani</sub> | `Skill` | 127.5k | Production-grade engineering skills |
| [**context7**](https://github.com/upstash/context7)<br><sub>upstash</sub> | `MCP` | 67.1k | Up-to-date library docs for agents |
| [**chrome-devtools-mcp**](https://github.com/ChromeDevTools/chrome-devtools-mcp)<br><sub>ChromeDevTools</sub> | `MCP` | 65k | Chrome DevTools for coding agents |
| [**codebase-memory-mcp**](https://github.com/DeusData/codebase-memory-mcp)<br><sub>DeusData</sub> | `MCP` | 50.5k | Local code intelligence in a persistent graph |
| [**playwright-mcp**](https://github.com/microsoft/playwright-mcp)<br><sub>microsoft</sub> | `MCP` | 41.7k | Browser automation with Playwright |
| [**agent-skills**](https://github.com/vercel-labs/agent-skills)<br><sub>vercel-labs</sub> | `Skill` | 36.5k | Vercel's official skills |
| [**github-mcp-server**](https://github.com/github/github-mcp-server)<br><sub>github</sub> | `MCP` | 35.6k | GitHub's official MCP server |
| [**serena**](https://github.com/oraios/serena)<br><sub>oraios</sub> | `MCP` | 32.6k | Semantic code retrieval and editing |
| [**planning-with-files**](https://github.com/OthmanAdi/planning-with-files)<br><sub>OthmanAdi</sub> | `Skill` | 28.9k | Markdown planning that survives context resets |
| [**mcp-toolbox**](https://github.com/googleapis/mcp-toolbox)<br><sub>googleapis</sub> | `MCP` | 17.4k | MCP server for databases |
| [**mobile-mcp**](https://github.com/mobile-next/mobile-mcp)<br><sub>mobile-next</sub> | `MCP` | 11.7k | Drive iOS and Android apps, simulators, and devices |
| [**dbhub**](https://github.com/bytebase/dbhub)<br><sub>bytebase</sub> | `MCP` | 4.2k | Postgres, MySQL, SQL Server, SQLite, and more |
| [**code-review-skill**](https://github.com/awesome-skills/code-review-skill)<br><sub>awesome-skills</sub> | `Skill` | 2.5k | Code review for React, Vue, Rust, TypeScript, and more |

<p align="right"><a href="#top">Back to top</a></p>

## Pentesting and security

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**reverse-skill**](https://github.com/zhaoxuya520/reverse-skill)<br><sub>zhaoxuya520</sub> | `Skill` | 47k | Reverse engineering and authorized pentest skill router |
| [**Claude-BugHunter**](https://github.com/elementalsouls/Claude-BugHunter)<br><sub>elementalsouls</sub> | `Skill` | 41.3k | Bug hunting and external red-team skills |
| [**Anthropic-Cybersecurity-Skills**](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)<br><sub>mukul975</sub> | `Skill` | 38.4k | Community cybersecurity skills mapped to MITRE ATT&CK and NIST CSF |
| [**SkillSpector**](https://github.com/NVIDIA/SkillSpector)<br><sub>NVIDIA</sub> | `Tool` | 31.2k | Scans agent skills for vulnerabilities and malicious patterns |
| [**hexstrike-ai**](https://github.com/0x4m4/hexstrike-ai)<br><sub>0x4m4</sub> | `MCP` | 17.4k | Lets agents run 150+ cybersecurity tools |
| [**ida-pro-mcp**](https://github.com/mrexodia/ida-pro-mcp)<br><sub>mrexodia</sub> | `MCP` | 13.9k | Reverse engineering through IDA Pro |
| [**Claude-Red**](https://github.com/SnailSploit/Claude-Red)<br><sub>SnailSploit</sub> | `Skill` | 13.7k | Offensive security skill library |
| [**GhidraMCP**](https://github.com/LaurieWired/GhidraMCP)<br><sub>LaurieWired</sub> | `MCP` | 12.4k | Reverse engineering through Ghidra |
| [**ghidra-mcp**](https://github.com/bethington/ghidra-mcp)<br><sub>bethington</sub> | `MCP` | 6.6k | Ghidra GUI plugin and headless server |
| [**raptor**](https://github.com/gadievron/raptor)<br><sub>gadievron</sub> | `Skill` | 4.2k | Turns Claude Code into an offensive and defensive security agent |
| [**ctf-skills**](https://github.com/ljagiello/ctf-skills)<br><sub>ljagiello</sub> | `Skill` | 4k | CTF web, pwn, crypto, reversing, forensics, and OSINT |
| [**burp-ai-agent**](https://github.com/six2dez/burp-ai-agent)<br><sub>six2dez</sub> | `MCP` | 1.6k | Burp Suite extension with MCP tools and AI analysis |
| [**recon-skills**](https://github.com/uphiago/recon-skills)<br><sub>uphiago</sub> | `Skill` | 1.5k | Recon and web pentest skills |
| [**MCP-Kali-Server**](https://github.com/Wh0am123/MCP-Kali-Server)<br><sub>Wh0am123</sub> | `MCP` | 919 | Connects an agent to a Kali Linux machine |

<p align="right"><a href="#top">Back to top</a></p>

## Video automation

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**hyperframes**](https://github.com/heygen-com/hyperframes)<br><sub>heygen-com</sub> | `Skill` | 116.6k | Edit, create, and remake videos with coding agents |
| [**video-shotcraft**](https://github.com/Vincentwei1021/video-shotcraft)<br><sub>Vincentwei1021</sub> | `Skill` | 29.9k | Product promos with Remotion |
| [**ffmpeg-skill**](https://github.com/kajisho5/ffmpeg-skill)<br><sub>kajisho5</sub> | `Skill` | 19.2k | Local video editing with FFmpeg |
| [**stickman-video-director**](https://github.com/doorlessai/stickman-video-director)<br><sub>doorlessai</sub> | `Skill` | 15.5k | Turns a script into an animated stickman video |
| [**skills**](https://github.com/remotion-dev/skills)<br><sub>remotion-dev</sub> | `Skill` | 10.6k | Remotion's agent skills |
| [**claude-animated-shorts**](https://github.com/mromidev/claude-animated-shorts)<br><sub>mromidev</sub> | `Skill` | 8.1k | Animated story shorts with three.js and Remotion |
| [**davinci-resolve-mcp**](https://github.com/samuelgursky/davinci-resolve-mcp)<br><sub>samuelgursky</sub> | `MCP` | 5k | Control DaVinci Resolve Studio |
| [**anything2explainer**](https://github.com/Vincentwei1021/anything2explainer)<br><sub>Vincentwei1021</sub> | `Skill` | 4.4k | Turns a topic into a narrated explainer video |
| [**motion-skills**](https://github.com/iart-ai/motion-skills)<br><sub>iart-ai</sub> | `Skill` | 3.9k | Motion graphics, animation, and video skills |
| [**herk-edit-kit**](https://github.com/nateherkai/herk-edit-kit)<br><sub>nateherkai</sub> | `Skill` | 3.9k | Edit videos, reels, and Shorts from transcripts |
| [**Adobe_Premiere_Pro_MCP**](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP)<br><sub>hetpatel-11</sub> | `MCP` | 1.2k | Control Adobe Premiere Pro |
| [**comfyui-mcp**](https://github.com/artokun/comfyui-mcp)<br><sub>artokun</sub> | `MCP` | 1.1k | Image, video, and audio generation through ComfyUI |

<p align="right"><a href="#top">Back to top</a></p>

## 3D and CAD

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**mcp-for-blender**](https://github.com/ahujasid/mcp-for-blender)<br><sub>ahujasid</sub> | `MCP` | 42.5k | Control Blender with an LLM |
| [**sculta**](https://github.com/wrong-nebula/sculta)<br><sub>wrong-nebula</sub> | `MCP` | 42.1k | 3D modeling engine for agents |
| [**solidcraft**](https://github.com/tangency-labs/solidcraft)<br><sub>tangency-labs</sub> | `MCP` | 23.6k | Parametric CAD application with MCP automation |
| [**blender-skills**](https://github.com/arjun988/blender-skills)<br><sub>arjun988</sub> | `Skill` | 10.3k | Blender production pipeline from blockout to engine export |
| [**blender-skills**](https://github.com/EL4CTEO/blender-skills)<br><sub>EL4CTEO</sub> | `Skill` | 8.4k | Blender modeling, UVs, PBR, and baking workflows |
| [**threejs-skills**](https://github.com/CloudAI-X/threejs-skills)<br><sub>CloudAI-X</sub> | `Skill` | 5.9k | Three.js skills |
| [**KiCAD-MCP-Server**](https://github.com/mixelpixx/KiCAD-MCP-Server)<br><sub>mixelpixx</sub> | `MCP` | 4.2k | PCB design through KiCad |
| [**solidworks-automation-skill**](https://github.com/wzyn20051216/solidworks-automation-skill)<br><sub>wzyn20051216</sub> | `Skill` | 3.7k | Desktop CAD automation; also an MCP toolkit |
| [**3dviz-pro-max**](https://github.com/viettranx/3dviz-pro-max)<br><sub>viettranx</sub> | `Skill` | 1.9k | Turns an idea into a Three.js or Blender scene |
| [**Autocad-MCP**](https://github.com/U-C4N/Autocad-MCP)<br><sub>U-C4N</sub> | `MCP` | 765 | Draw, edit, and read AutoCAD drawings |

<p align="right"><a href="#top">Back to top</a></p>

## Game development

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**awesome-gamedev-agent-skills**](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)<br><sub>gamedev-skills</sub> | `Skill` | 19.4k | Skills for Godot, Unity, and other engines |
| [**unity-mcp**](https://github.com/CoplayDev/unity-mcp)<br><sub>CoplayDev</sub> | `MCP` | 17.2k | Control the Unity Editor |
| [**opengame**](https://github.com/nexu-io/opengame)<br><sub>nexu-io</sub> | `Skill` | 8.1k | Unity and Unreal game agent |
| [**godogen**](https://github.com/htdt/godogen)<br><sub>htdt</sub> | `Skill` | 8k | Build games with Claude Code, Codex, or Antigravity |
| [**godot-mcp**](https://github.com/Coding-Solo/godot-mcp)<br><sub>Coding-Solo</sub> | `MCP` | 7.5k | Launch Godot, run projects, and read debug output |
| [**Unity-MCP**](https://github.com/IvanMurzak/Unity-MCP)<br><sub>IvanMurzak</sub> | `MCP` | 4.9k | Unity skills, MCP tools, and CLI |
| [**godot-ai**](https://github.com/hi-godot/godot-ai)<br><sub>hi-godot</sub> | `MCP` | 4.4k | MCP server and AI tools for Godot |
| [**threejs-game-skills**](https://github.com/majidmanzarpour/threejs-game-skills)<br><sub>majidmanzarpour</sub> | `Skill` | 4.1k | Playable Three.js browser games |
| [**unreal-mcp**](https://github.com/chongdashu/unreal-mcp)<br><sub>chongdashu</sub> | `MCP` | 2.2k | Control Unreal Engine with natural language |
| [**Unreal_mcp**](https://github.com/ChiR24/Unreal_mcp)<br><sub>ChiR24</sub> | `MCP` | 1.2k | Unreal levels, Blueprints, UI, and materials |
| [**roblox-game-skill**](https://github.com/brockmartin/roblox-game-skill)<br><sub>brockmartin</sub> | `Skill` | 740 | Roblox game development |
| [**robloxstudio-mcp**](https://github.com/Chrrxs/robloxstudio-mcp)<br><sub>Chrrxs</sub> | `MCP` | 483 | Roblox Studio debugging and playtesting |

<p align="right"><a href="#top">Back to top</a></p>

## More lists

| Repo | Type | Stars | What it does |
| :--- | :--- | ---: | :--- |
| [**awesome-mcp-servers**](https://github.com/punkpeye/awesome-mcp-servers)<br><sub>punkpeye</sub> | `List` | 99.7k | Curated MCP servers |
| [**awesome-claude-skills**](https://github.com/ComposioHQ/awesome-claude-skills)<br><sub>ComposioHQ</sub> | `List` | 82.5k | Curated Claude Skills |
| [**awesome-claude-code**](https://github.com/hesreallyhim/awesome-claude-code)<br><sub>hesreallyhim</sub> | `List` | 61.1k | Curated Claude Code resources |
| [**awesome-openclaw-skills**](https://github.com/VoltAgent/awesome-openclaw-skills)<br><sub>VoltAgent</sub> | `List` | 54.5k | Curated OpenClaw skills |
| [**awesome-copilot**](https://github.com/github/awesome-copilot)<br><sub>github</sub> | `List` | 42.6k | Instructions, agents, and skills for GitHub Copilot |
| [**awesome-blender**](https://github.com/agmmnn/awesome-blender)<br><sub>agmmnn</sub> | `List` | 8.2k | Blender add-ons, assets, tutorials, and AI tools |
| [**awesome-claude-video-skills**](https://github.com/zhuyansen/awesome-claude-video-skills)<br><sub>zhuyansen</sub> | `List` | 4.5k | Video skills and toolkits for coding agents |

<p align="right"><a href="#top">Back to top</a></p>

<p align="center"><sub>Star counts are from GitHub on 2026-12-30. Each section is sorted by stars.</sub></p>
