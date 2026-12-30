# Awesome Skills & MCP

An awesome list of 516 agent skills, MCP servers, and related tools in 34 topics. Many of them work with more than one agent: Gemini CLI, Codex, Claude Code, Cursor, Copilot, OpenCode, Qwen Code, Kimi Code, and others.

Star counts are from GitHub on 2026-12-30.

I have not tested or security-checked everything here. Skills and MCP servers can run code and read your files, so look at the source before you install one. Use the pentesting tools only on systems you own or have written permission to test.

## Popular

<table>
  <tr>
    <td align="center" width="16%"><a href="https://github.com/anthropics/skills"><img src="https://github.com/anthropics.png?size=128" width="56" height="56" alt=""><br>Anthropic skills</a></td>
    <td align="center" width="16%"><a href="https://github.com/openai/skills"><img src="https://github.com/openai.png?size=128" width="56" height="56" alt=""><br>OpenAI skills</a></td>
    <td align="center" width="16%"><a href="https://github.com/google-gemini/gemini-skills"><img src="https://github.com/google-gemini.png?size=128" width="56" height="56" alt=""><br>Gemini skills</a></td>
    <td align="center" width="16%"><a href="https://github.com/vercel-labs/agent-skills"><img src="https://github.com/vercel-labs.png?size=128" width="56" height="56" alt=""><br>Vercel skills</a></td>
    <td align="center" width="16%"><a href="https://github.com/github/github-mcp-server"><img src="https://github.com/github.png?size=128" width="56" height="56" alt=""><br>GitHub MCP</a></td>
    <td align="center" width="16%"><a href="https://github.com/microsoft/playwright-mcp"><img src="https://github.com/microsoft.png?size=128" width="56" height="56" alt=""><br>Playwright MCP</a></td>
  </tr>
  <tr>
    <td align="center" width="16%"><a href="https://github.com/JuliusBrussee/caveman"><img src="https://github.com/JuliusBrussee.png?size=128" width="56" height="56" alt=""><br>Caveman</a></td>
    <td align="center" width="16%"><a href="https://github.com/DietrichGebert/ponytail"><img src="https://github.com/DietrichGebert.png?size=128" width="56" height="56" alt=""><br>Ponytail</a></td>
    <td align="center" width="16%"><a href="https://github.com/obra/superpowers"><img src="https://github.com/obra.png?size=128" width="56" height="56" alt=""><br>Superpowers</a></td>
    <td align="center" width="16%"><a href="https://github.com/upstash/context7"><img src="https://github.com/upstash.png?size=128" width="56" height="56" alt=""><br>Context7</a></td>
    <td align="center" width="16%"><a href="https://github.com/ahujasid/mcp-for-blender"><img src="https://github.com/ahujasid.png?size=128" width="56" height="56" alt=""><br>Blender MCP</a></td>
    <td align="center" width="16%"><a href="https://github.com/CoplayDev/unity-mcp"><img src="https://github.com/CoplayDev.png?size=128" width="56" height="56" alt=""><br>Unity MCP</a></td>
  </tr>
</table>

## Topics

<table>
  <tr><td><a href="#token-saving-and-context">Token saving and context</a> (8)</td><td><a href="#computer-control">Computer control</a> (7)</td><td><a href="#3d-and-cad">3D and CAD</a> (16)</td></tr>
  <tr><td><a href="#memory">Memory</a> (17)</td><td><a href="#research-and-papers">Research and papers</a> (33)</td><td><a href="#games">Games</a> (19)</td></tr>
  <tr><td><a href="#coding-skills">Coding skills</a> (37)</td><td><a href="#writing">Writing</a> (11)</td><td><a href="#pentesting-and-security">Pentesting and security</a> (18)</td></tr>
  <tr><td><a href="#code-search-and-docs">Code search and docs</a> (14)</td><td><a href="#documents-slides-and-sheets">Documents, slides, and sheets</a> (12)</td><td><a href="#reverse-engineering">Reverse engineering</a> (10)</td></tr>
  <tr><td><a href="#agent-teams">Agent teams</a> (21)</td><td><a href="#notes-and-office-apps">Notes and office apps</a> (14)</td><td><a href="#smart-home-and-hardware">Smart home and hardware</a> (3)</td></tr>
  <tr><td><a href="#coding-agents">Coding agents</a> (20)</td><td><a href="#chat-and-social-media">Chat and social media</a> (12)</td><td><a href="#health-law-and-school">Health, law, and school</a> (8)</td></tr>
  <tr><td><a href="#design-and-frontend">Design and frontend</a> (30)</td><td><a href="#marketing-and-seo">Marketing and SEO</a> (11)</td><td><a href="#travel">Travel</a> (4)</td></tr>
  <tr><td><a href="#mobile-apps">Mobile apps</a> (15)</td><td><a href="#business-and-jobs">Business and jobs</a> (13)</td><td><a href="#websites-and-stores">Websites and stores</a> (3)</td></tr>
  <tr><td><a href="#testing-and-review">Testing and review</a> (11)</td><td><a href="#finance">Finance</a> (9)</td><td><a href="#making-and-running-mcp-servers-and-skills">Making and running MCP servers and skills</a> (24)</td></tr>
  <tr><td><a href="#databases-and-data">Databases and data</a> (15)</td><td><a href="#diagrams">Diagrams</a> (11)</td><td><a href="#more-lists">More lists</a> (21)</td></tr>
  <tr><td><a href="#cloud-and-devops">Cloud and DevOps</a> (12)</td><td><a href="#video">Video</a> (23)</td><td></td></tr>
  <tr><td><a href="#browsers-search-and-scraping">Browsers, search, and scraping</a> (27)</td><td><a href="#images-music-and-voice">Images, music, and voice</a> (7)</td><td></td></tr>
</table>

New to this? See [how to install](#how-to-install) skills and MCP servers.

## Token saving and context

- [caveman](https://github.com/JuliusBrussee/caveman) - Makes the agent answer in fewer words, plus a local proxy. (skill, 130k)
- [headroom](https://github.com/headroomlabs-ai/headroom) - Compresses tool output, logs, and files before the model reads them. (tool, 83k)
- [context-mode](https://github.com/mksglu/context-mode) - Keeps tool output out of the context window. (tool, 45k)
- [OpenViking](https://github.com/volcengine/OpenViking) - Context database for memory, documents, and skills. (tool, 44k)
- [Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) - Context engineering and multi-agent design. (skill, 19k)
- [lean-ctx](https://github.com/yvgude/lean-ctx) - Picks only the context a task needs. (tool, 4.1k)
- [ripwire](https://github.com/redhat-et/ripwire) - Finds relevant code with fewer tokens. (tool, 2.7k)
- [tokenfold](https://github.com/snchimata/tokenfold) - Reversible compression for schemas and logs. (tool, 949)

## Memory

- [claude-mem](https://github.com/thedotmack/claude-mem) - Saves what the agent did and brings it back next session. (skill, 125k)
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) - Reference servers, including a simple memory server. (MCP, 93k)
- [mem0](https://github.com/mem0ai/mem0) - Memory layer for agents and apps. (tool, 71k)
- [graphiti](https://github.com/getzep/graphiti) - Real-time knowledge graphs for agents. (tool, 34k)
- [cognee](https://github.com/topoteretes/cognee) - AI memory for agents. (tool, 34k)
- [TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) - Shared team memory from chats, docs, and code. (tool, 32k)
- [agentmemory](https://github.com/rohitg00/agentmemory) - Persistent memory for coding agents. (tool, 31k)
- [beads](https://github.com/gastownhall/beads) - Memory upgrade for coding agents. (tool, 30k)
- [letta](https://github.com/letta-ai/letta) - Platform for agents that keep long-term memory. (tool, 26k)
- [Memori](https://github.com/MemoriLabs/Memori) - Memory layer that works with any LLM. (tool, 19k)
- [memU](https://github.com/NevaMind-AI/memU) - Personal memory shared across agents. (tool, 15k)
- [EverOS](https://github.com/EverMind-AI/EverOS) - Local Markdown memory for many agents. (tool, 14k)
- [MemOS](https://github.com/MemTensor/MemOS) - Long-term memory with hybrid search. (tool, 13k)
- [engram](https://github.com/Gentleman-Programming/engram) - Memory in one Go binary with SQLite. (MCP, 8.8k)
- [basic-memory](https://github.com/basicmachines-co/basic-memory) - Keeps conversations as notes you can read. (MCP, 5.2k)
- [pro-workflow](https://github.com/rohitg00/pro-workflow) - Learns from your corrections. (skill, 3k)
- [funes](https://github.com/huggingface/funes) - Search your past agent sessions. (tool, 1.9k)

## Coding skills

- [mattpocock/skills](https://github.com/mattpocock/skills) - Engineering skills from Matt Pocock's own agent setup. (skill, 361k)
- [superpowers](https://github.com/obra/superpowers) - Skills framework and software development methodology. (skill, 346k)
- [ECC](https://github.com/affaan-m/ECC) - Skills, memory, and security setup for coding agents. (skill, 332k)
- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) - One CLAUDE.md based on Andrej Karpathy's notes on LLM coding mistakes. (skill, 244k)
- [ponytail](https://github.com/DietrichGebert/ponytail) - Pushes the agent toward the least code that works. (skill, 222k)
- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic's public Agent Skills repository. (skill, 214k)
- [gstack](https://github.com/garrytan/gstack) - Code review, QA, and a guard against destructive commands. (skill, 146k)
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) - Production-grade engineering skills. (skill, 127k)
- [i-have-adhd](https://github.com/ayghri/i-have-adhd) - Stops the agent from burying the answer. (skill, 68k)
- [ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) - Clones a website with one command. (skill, 42k)
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) - Vercel's official skills. (skill, 37k)
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) - Large mixed set of skills, agents, and commands. (skill, 32k)
- [openai/skills](https://github.com/openai/skills) - OpenAI's skills catalog for Codex. (skill, 31k)
- [planning-with-files](https://github.com/OthmanAdi/planning-with-files) - Markdown planning that survives context resets. (skill, 29k)
- [baoyu-skills](https://github.com/JimLiu/baoyu-skills) - More than 20 everyday work skills. (skill, 29k)
- [google/skills](https://github.com/google/skills) - Google products and technologies. (skill, 28k)
- [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) - Skills for full-stack developers. (skill, 13k)
- [replica-skill](https://github.com/Jakeschincariol/replica-skill) - Studies an app, rebuilds it, and tests the copy. (skill, 13k)
- [huggingface/skills](https://github.com/huggingface/skills) - Hugging Face's official skills. (skill, 12k)
- [pstack](https://github.com/backnotprop/pstack) - Principles for careful AI-assisted engineering. (skill, 10k)
- [gemini-skills](https://github.com/google-gemini/gemini-skills) - Google's skills for the Gemini API and SDK. (skill, 8.7k)
- [Waza](https://github.com/tw93/Waza) - Engineering habits turned into skills. (skill, 7.8k)
- [dotnet/skills](https://github.com/dotnet/skills) - Official .NET and C# skills. (skill, 6.7k)
- [antfu/skills](https://github.com/antfu/skills) - Anthony Fu's collection. (skill, 6.2k)
- [tstack](https://github.com/t3dotgg/tstack) - Theo's daily agent skills. (skill, 5.6k)
- [unlazy](https://github.com/Leonxlnx/unlazy) - Splits a task into layers so the agent does not cut corners. (skill, 4.8k)
- [BuilderIO/skills](https://github.com/BuilderIO/skills) - Small skills that work together. (skill, 4.7k)
- [NVIDIA/skills](https://github.com/NVIDIA/skills) - Official skills for NVIDIA products. (skill, 4.7k)
- [spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp) - Spec-driven development workflow. (MCP, 4.3k)
- [cc-skills-golang](https://github.com/samber/cc-skills-golang) - Go development. (skill, 4.2k)
- [cc-sdd](https://github.com/gotalab/cc-sdd) - Turns approved specs into working code. (skill, 3.8k)
- [cloudflare/skills](https://github.com/cloudflare/skills) - Building on Cloudflare. (skill, 3.8k)
- [boost](https://github.com/laravel/boost) - Laravel's server for AI-assisted development. (MCP, 3.7k)
- [mcp-feedback-enhanced](https://github.com/Minidoracat/mcp-feedback-enhanced) - Asks for your feedback while the agent works. (MCP, 3.7k)
- [agent-rules-books](https://github.com/ciembor/agent-rules-books) - Rules based on Clean Code, Refactoring, and DDD. (skill, 3.6k)
- [BeautifulRust](https://github.com/morganlinton/BeautifulRust) - Idiomatic Rust. (skill, 2.4k)
- [dzhng/skills](https://github.com/dzhng/skills) - Specs, unattended builds, and cleanup. (skill, 1.6k)

## Code search and docs

- [graphify](https://github.com/Graphify-Labs/graphify) - Turns code, docs, and PDFs into a graph you can query. (skill, 167k)
- [Understand-Anything](https://github.com/KnowifyLab/Understand-Anything) - Explorable knowledge graph of a codebase. (skill, 98k)
- [context7](https://github.com/upstash/context7) - Up-to-date library docs for agents. (MCP, 67k)
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) - Local code intelligence in a persistent graph. (MCP, 50k)
- [github-mcp-server](https://github.com/github/github-mcp-server) - GitHub's official MCP server. (MCP, 36k)
- [code-review-graph](https://github.com/tirth8205/code-review-graph) - Map of your code for cheaper reviews. (MCP, 33k)
- [serena](https://github.com/oraios/serena) - Semantic code retrieval and editing. (MCP, 33k)
- [xerj](https://github.com/xerj-org/xerj) - Search engine for code, docs, logs, and PDFs. (MCP, 28k)
- [claude-context](https://github.com/zilliztech/claude-context) - Code search across a whole codebase. (MCP, 13k)
- [CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext) - Indexes local code into a graph database. (MCP, 4.5k)
- [gitlab-mcp](https://github.com/zereight/gitlab-mcp) - GitLab projects, merge requests, and pipelines. (MCP, 2.2k)
- [DevDocs](https://github.com/cyberagiinc/DevDocs) - Private docs server with a UI. (MCP, 2.1k)
- [MicrosoftDocs/mcp](https://github.com/MicrosoftDocs/mcp) - Official Microsoft Learn docs. (MCP, 2.1k)
- [apple-docs-mcp](https://github.com/kimsungwhee/apple-docs-mcp) - Apple developer docs and WWDC videos. (MCP, 1.4k)

## Agent teams

- [orca](https://github.com/stablyai/orca) - Runs many coding agents on your own subscriptions. (tool, 224k)
- [paperclip](https://github.com/paperclipai/paperclip) - Manage many agents from one app. (tool, 125k)
- [t3code](https://github.com/pingdotgg/t3code) - Controls Claude Code, Codex, and others from a computer or phone. (tool, 118k)
- [ruflo](https://github.com/ruvnet/ruflo) - Runs swarms of agents. (tool, 86k)
- [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) - Agent orchestration for OpenCode and others. (tool, 72k)
- [crewAI](https://github.com/crewAIInc/crewAI) - Framework for agents that play different roles. (tool, 62k)
- [herdr](https://github.com/herdrdev/herdr) - Keeps agent terminals running and shows which one is stuck. (tool, 57k)
- [langgraph](https://github.com/langchain-ai/langgraph) - Framework for building agents. (tool, 47k)
- [wshobson/agents](https://github.com/wshobson/agents) - Marketplace of plugins, agents, and skills. (skill, 44k)
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Agent teams for Claude Code. (tool, 41k)
- [paseo](https://github.com/getpaseo/paseo) - Runs several coding agents from desktop or mobile. (tool, 29k)
- [vibe-kanban](https://github.com/BloopAI/vibe-kanban) - Kanban board for coding agents. (tool, 29k)
- [claude-task-master](https://github.com/eyaltoledano/claude-task-master) - Task management for AI coding tools. (tool, 29k)
- [happy](https://github.com/slopus/happy) - One app for Claude, Codex, and Grok. (tool, 25k)
- [plannotator](https://github.com/backnotprop/plannotator) - Review and annotate agent plans. (tool, 18k)
- [agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) - Supervises agents from task to merged PR. (tool, 16k)
- [pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) - Lets one agent ask Gemini, OpenAI, Grok, and other models. (MCP, 12k)
- [harness](https://github.com/revfactory/harness) - Designs an agent team and the skills it needs. (skill, 9.5k)
- [ccpm](https://github.com/automazeio/ccpm) - Project management with GitHub Issues and Git worktrees. (skill, 8.5k)
- [claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council) - Sends a decision through five AI advisors. (skill, 3.8k)
- [cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator) - Coordinates several coding CLIs. (tool, 2.1k)

## Coding agents

- [openclaw](https://github.com/openclaw/openclaw) - Personal agent for any OS. (agent, 397k)
- [hermes-agent](https://github.com/NousResearch/hermes-agent) - Personal agent from Nous Research. (agent, 278k)
- [opencode](https://github.com/anomalyco/opencode) - Open source coding agent. (agent, 238k)
- [claude-code](https://github.com/anthropics/claude-code) - Anthropic's terminal agent. (agent, 161k)
- [openai/codex](https://github.com/openai/codex) - OpenAI's terminal agent. (agent, 141k)
- [pi](https://github.com/earendil-works/pi) - Small agent toolkit and coding CLI. (agent, 131k)
- [gemini-cli](https://github.com/google-gemini/gemini-cli) - Google's terminal agent. (agent, 110k)
- [zed](https://github.com/zed-industries/zed) - Fast code editor with agents. (agent, 98k)
- [deer-flow](https://github.com/bytedance/deer-flow) - Researches, codes, and creates over long tasks. (agent, 88k)
- [cline](https://github.com/cline/cline) - Agent for your IDE or terminal. (agent, 72k)
- [goose](https://github.com/aaif-goose/goose) - Extensible desktop and terminal agent. (agent, 58k)
- [aider](https://github.com/Aider-AI/aider) - Pair programming in the terminal. (agent, 51k)
- [nanobot](https://github.com/HKUDS/nanobot) - Lightweight personal agent. (agent, 51k)
- [oh-my-pi](https://github.com/can1357/oh-my-pi) - Coding agent connected to your IDE. (agent, 42k)
- [continue](https://github.com/continuedev/continue) - Open source coding agent. (agent, 37k)
- [qwen-code](https://github.com/QwenLM/qwen-code) - Qwen's coding agent. (agent, 32k)
- [nanoclaw](https://github.com/nanocoai/nanoclaw) - Personal agent that runs in containers. (agent, 31k)
- [crush](https://github.com/charmbracelet/crush) - Terminal agent from Charm. (agent, 30k)
- [copilot-cli](https://github.com/github/copilot-cli) - Copilot in the terminal. (agent, 12k)
- [kimi-code](https://github.com/MoonshotAI/kimi-code) - Kimi's coding CLI. (agent, 8.5k)

## Design and frontend

- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - UI and UX guidance for many platforms. (skill, 176k)
- [taste-skill](https://github.com/Leonxlnx/taste-skill) - Art direction and browser checks for better-looking pages. (skill, 135k)
- [impeccable](https://github.com/pbakaus/impeccable) - Design vocabulary with polish, critique, and audit commands. (skill, 133k)
- [open-design](https://github.com/nexu-io/open-design) - Local design workspace for agents. (tool, 114k)
- [hallmark](https://github.com/Nutlope/hallmark) - Avoids the usual AI-made look. (skill, 74k)
- [emilkowalski/skills](https://github.com/emilkowalski/skills) - Skills for designers and engineers. (skill, 69k)
- [unslop](https://github.com/heydamir/unslop) - Redesigns AI-looking UI. (skill, 35k)
- [anatomy](https://github.com/wheresryan22/anatomy) - Interactive isometric illustrations of machines. (skill, 34k)
- [huashu-design](https://github.com/alchaincyf/huashu-design) - Prototypes, slides, and infographics from one prompt. (skill, 33k)
- [gsap-skills](https://github.com/greensock/gsap-skills) - Official GSAP animation skills. (skill, 21k)
- [stitch-skills](https://github.com/google-labs-code/stitch-skills) - Works with Google's Stitch MCP server. (skill, 19k)
- [Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP) - Gives agents Figma layout data. (MCP, 17k)
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills) - Building better interfaces. (skill, 15k)
- [MengTo/Skills](https://github.com/MengTo/Skills) - For designers and builders, from DesignCode. (skill, 15k)
- [ui-skills](https://github.com/ibelick/ui-skills) - For design engineers. (skill, 13k)
- [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) - Logo design. (skill, 10k)
- [apple-design-skill](https://github.com/dickwu/apple-design-skill) - Reviews UI against Apple's Human Interface Guidelines. (skill, 10k)
- [transitions.dev](https://github.com/Jakubantalik/transitions.dev) - Library of UI transitions. (skill, 8.7k)
- [magic-mcp](https://github.com/21st-dev/magic-mcp) - Finds real UI components with their code. (MCP, 7.3k)
- [cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) - Lets an agent read and edit Figma. (MCP, 7.2k)
- [scroll-craft](https://github.com/nateherkai/scroll-craft) - Scroll-driven websites. (skill, 6.8k)
- [unslop-anything](https://github.com/erkamyaman/unslop-anything) - Finds and fixes AI-looking UI. (skill, 5.4k)
- [design-extract](https://github.com/Manavarya09/design-extract) - Extracts a website's design system. (MCP, 5.4k)
- [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) - Timing, easing, and choreography. (skill, 5.3k)
- [oil-ui](https://github.com/oil-oil/oil-ui) - Compares several UI directions side by side. (skill, 5k)
- [benjitaylor/skills](https://github.com/benjitaylor/skills) - Realistic product UI scenes in React. (skill, 4.9k)
- [dembrandt](https://github.com/dembrandt/dembrandt) - Extracts design tokens and themes from a website. (tool, 4.4k)
- [designer-skills](https://github.com/Owl-Listener/designer-skills) - Design research, systems, and UI. (skill, 3.9k)
- [figma-console-mcp](https://github.com/southleft/figma-console-mcp) - Reads, creates, and debugs Figma design systems. (MCP, 3.8k)
- [mcp-server-guide](https://github.com/figma/mcp-server-guide) - Guide to Figma's own MCP server. (MCP, 2.7k)

## Mobile apps

- [docker-android](https://github.com/budtmo/docker-android) - Android emulator in Docker. (MCP, 16k)
- [mobile-mcp](https://github.com/mobile-next/mobile-mcp) - Drive iOS and Android apps, simulators, and devices. (MCP, 12k)
- [mobilerun](https://github.com/droidrun/mobilerun) - Automates Android and iOS devices. (MCP, 11k)
- [android/skills](https://github.com/android/skills) - Google's official Android skills. (skill, 11k)
- [app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots) - Makes App Store screenshots. (skill, 8.4k)
- [SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) - SwiftUI, by Paul Hudson. (skill, 6.9k)
- [MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) - Builds and tests iOS and macOS apps. (MCP, 6.7k)
- [appllama-skills](https://github.com/Appllama/appllama-skills) - Mobile screens based on top-grossing apps. (skill, 6.5k)
- [agent-device](https://github.com/callstack/agent-device) - Controls mobile, web, and TV devices. (MCP, 5.9k)
- [expo/skills](https://github.com/expo/skills) - Official Expo skills. (skill, 4.5k)
- [SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) - SwiftUI best practices. (skill, 4k)
- [kotlin-footguns](https://github.com/maxrave-dev/kotlin-footguns) - Common Kotlin and Compose Multiplatform mistakes. (skill, 3.9k)
- [pinky](https://github.com/DIYgod/pinky) - Lets an agent use your iPhone or Android phone. (MCP, 3.7k)
- [argent](https://github.com/software-mansion/argent) - Drives and tests iOS, Android, and web apps. (tool, 3.5k)
- [app-store-connect-cli-skills](https://github.com/rorkai/app-store-connect-cli-skills) - Automates App Store releases. (skill, 1.2k)

## Testing and review

- [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Chrome DevTools for coding agents. (MCP, 65k)
- [open-code-review](https://github.com/alibaba/open-code-review) - Code review from Alibaba. (tool, 62k)
- [playwright-mcp](https://github.com/microsoft/playwright-mcp) - Browser automation with Playwright. (MCP, 42k)
- [langfuse](https://github.com/langfuse/langfuse) - Tracing, evals, and prompt management. (tool, 39k)
- [fast-anything](https://github.com/EL4CTEO/fast-anything) - Finds slow code and proves the fix. (tool, 8.6k)
- [browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp) - Browser logs inside Cursor and other IDEs. (MCP, 7.3k)
- [jscpd](https://github.com/kucherenko/jscpd) - Finds copied code. (tool, 6.8k)
- [btrace](https://github.com/btraceio/btrace) - Traces a running JVM without a restart. (tool, 6k)
- [playwright-skill](https://github.com/lackeyjb/playwright-skill) - Playwright automation. (skill, 3.4k)
- [code-review-skill](https://github.com/awesome-skills/code-review-skill) - Code review for React, Vue, Rust, TypeScript, and more. (skill, 2.5k)
- [getsentry/toolkit](https://github.com/getsentry/toolkit) - Agent tools for Sentry. (MCP, 1k)

## Databases and data

- [dbx](https://github.com/t8y2/dbx) - Client for more than 100 databases. (MCP, 35k)
- [Chat2DB](https://github.com/OtterMind/Chat2DB) - SQL workspace with AI. (tool, 28k)
- [WrenAI](https://github.com/Canner/WrenAI) - Asks your database questions in plain language. (tool, 19k)
- [mcp-toolbox](https://github.com/googleapis/mcp-toolbox) - MCP server for databases. (MCP, 17k)
- [OpenMetadata](https://github.com/open-metadata/OpenMetadata) - Data catalog and context for agents. (tool, 16k)
- [lieflat-charts](https://github.com/larashero3-dotcom/lieflat-charts) - Interactive HTML charts. (skill, 7.3k)
- [tabularis](https://github.com/TabularisDB/tabularis) - SQL workspace for MySQL, SQLite, and PostgreSQL. (tool, 5.9k)
- [prest](https://github.com/prest/prest) - REST and MCP APIs for PostgreSQL and MySQL. (MCP, 4.6k)
- [mcp-server-chart](https://github.com/antvis/mcp-server-chart) - Makes more than 25 kinds of charts. (MCP, 4.5k)
- [dbhub](https://github.com/bytebase/dbhub) - Postgres, MySQL, SQL Server, SQLite, and more. (MCP, 4.2k)
- [google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp) - Official Google Analytics server. (MCP, 4.1k)
- [postgres-mcp](https://github.com/crystaldba/postgres-mcp) - Postgres access and performance checks. (MCP, 3.6k)
- [supabase/mcp](https://github.com/supabase/mcp) - Official Supabase server. (MCP, 3.1k)
- [mcp-server-mysql](https://github.com/benborla/mcp-server-mysql) - Read-only MySQL. (MCP, 2.2k)
- [mongodb-mcp-server](https://github.com/mongodb-js/mongodb-mcp-server) - Official MongoDB server. (MCP, 1.2k)

## Cloud and DevOps

- [nightingale](https://github.com/ccfos/nightingale) - Alerting for metrics and logs. (MCP, 14k)
- [kubeshark](https://github.com/kubeshark/kubeshark) - Network traffic inside Kubernetes. (tool, 12k)
- [awslabs/mcp](https://github.com/awslabs/mcp) - Official AWS servers. (MCP, 10k)
- [mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) - Official Cloudflare servers. (MCP, 4.6k)
- [radar](https://github.com/skyhook-io/radar) - Kubernetes UI with a built-in server. (MCP, 4.6k)
- [microsoft/mcp](https://github.com/microsoft/mcp) - Catalog of official Microsoft servers. (MCP, 4k)
- [agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws) - Official AWS servers, skills, and plugins. (MCP, 3.9k)
- [mcp-grafana](https://github.com/grafana/mcp-grafana) - Official Grafana server. (MCP, 3.8k)
- [terraform-skill](https://github.com/antonbabenko/terraform-skill) - Terraform and OpenTofu. (skill, 2.5k)
- [terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) - Official Terraform server. (MCP, 1.6k)
- [DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) - Kubernetes, infrastructure, and compliance. (skill, 1.3k)
- [proxmox-mcp-server](https://github.com/ry-ops/proxmox-mcp-server) - Manages Proxmox VE. (MCP, 193)

## Browsers, search, and scraping

- [firecrawl](https://github.com/firecrawl/firecrawl) - Web search, scraping, and crawling API. (tool, 226k)
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) - Reads X, Reddit, YouTube, GitHub, and more. (tool, 131k)
- [browser-use](https://github.com/browser-use/browser-use) - Browser automation for agents. (tool, 125k)
- [Scrapling](https://github.com/D4Vinci/Scrapling) - Web scraping, from one request to a full crawl. (MCP, 111k)
- [crawl4ai](https://github.com/unclecode/crawl4ai) - Crawling and extraction for AI. (tool, 90k)
- [OpenCLI](https://github.com/jackwener/OpenCLI) - Turns websites into command line tools. (tool, 34k)
- [ego-lite](https://github.com/citrolabs/ego-lite) - Browser that shares your signed-in state with agents. (tool, 31k)
- [page-agent](https://github.com/alibaba/page-agent) - Agent that runs inside a web page. (tool, 30k)
- [stagehand](https://github.com/browserbase/stagehand) - SDK for browser automation. (tool, 26k)
- [moli](https://github.com/lexmount/moli) - Headless browser written in Rust. (tool, 26k)
- [apify-mcp-server](https://github.com/apify/apify-mcp-server) - Extract data from websites and social media. (MCP, 23k)
- [browser-harness](https://github.com/browser-use/browser-harness) - Uses your own signed-in Chrome. (tool, 20k)
- [BrowserOS](https://github.com/browseros-ai/BrowserOS) - Browser built for agents. (tool, 15k)
- [mcp-chrome](https://github.com/hangwin/mcp-chrome) - Controls Chrome through an extension. (MCP, 13k)
- [BrowserSkill](https://github.com/Tencent/BrowserSkill) - Uses your signed-in browser in the background. (skill, 11k)
- [web-access](https://github.com/eze-is/web-access) - Web access for local agents. (skill, 9.6k)
- [firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) - Web search, scraping, and crawling. (MCP, 8.2k)
- [steel-browser](https://github.com/steel-dev/steel-browser) - Browser sandbox with an API. (tool, 8.2k)
- [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) - Controls your own browser. (MCP, 7.6k)
- [anysearch-skill](https://github.com/anysearch-ai/anysearch-skill) - Web and specialized search. (skill, 7k)
- [dev-browser](https://github.com/SawyerHood/dev-browser) - Gives the agent a web browser. (skill, 6.8k)
- [browser-act/skills](https://github.com/browser-act/skills) - Browser automation for agents. (skill, 6.5k)
- [wigolo](https://github.com/KnockOutEZ/wigolo) - Local search, fetch, and crawl without API keys. (MCP, 5.8k)
- [exa-mcp-server](https://github.com/exa-labs/exa-mcp-server) - Exa web search. (MCP, 5.4k)
- [stealth-browser-mcp](https://github.com/vibheksoni/stealth-browser-mcp) - Browser automation through DevTools. (MCP, 3.5k)
- [tavily-mcp](https://github.com/tavily-ai/tavily-mcp) - Tavily search and extraction. (MCP, 2.6k)
- [utos-extension](https://github.com/Levi-crown/utos-extension) - Side panel that lets Gemini, ChatGPT, Claude, or a local model use the page you have open. My own project, in beta. (tool)

## Computer control

- [freefall](https://github.com/walidboulanouar/freefall) - Voice and screen agent for macOS. (tool, 47k)
- [agent-desktop](https://github.com/vercel-labs/agent-desktop) - Computer use from the command line. (tool, 30k)
- [screenpipe](https://github.com/screenpipe/screenpipe) - Records your screen work locally and finds what to automate. (tool, 23k)
- [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) - Controls Windows. (MCP, 13k)
- [DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) - Terminal, file search, and file edits. (MCP, 11k)
- [DeskDive](https://github.com/lymvista/DeskDive) - Small native desktop control tool. (MCP, 7.2k)
- [Peekaboo](https://github.com/openclaw/Peekaboo) - Screenshots of macOS apps. (MCP, 5.7k)

## Research and papers

- [last30days-skill](https://github.com/mvanhorn/last30days-skill) - Researches a topic across Reddit, X, YouTube, HN, and more. (skill, 89k)
- [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) - Biology, chemistry, medicine, and other science skills. (skill, 62k)
- [academic-research-skills](https://github.com/Imbad0202/academic-research-skills) - Research, write, review, revise, and finalize a paper. (skill, 62k)
- [nature-skills](https://github.com/Yuan1z0825/nature-skills) - Nature-style writing and figures. (skill, 59k)
- [PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) - Translates papers and keeps the layout. (tool, 39k)
- [gpt-researcher](https://github.com/assafelovic/gpt-researcher) - Autonomous deep research. (tool, 31k)
- [Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) - Autonomous ML research with cross-model review. (skill, 21k)
- [notebooklm-py](https://github.com/teng-lin/notebooklm-py) - Unofficial Google notebook API and skill. (skill, 21k)
- [AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) - AI research and engineering skills. (skill, 16k)
- [Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) - From research idea to paper submission. (skill, 16k)
- [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) - Paper writing for ML, CV, and NLP. (skill, 9.3k)
- [autoresearch](https://github.com/uditgoenka/autoresearch) - Repeats experiments toward a goal. (skill, 7k)
- [PaperSpine](https://github.com/WUBING2023/PaperSpine) - Literature review, analysis, and figures. (skill, 6.8k)
- [zotero-mcp](https://github.com/54yyyu/zotero-mcp) - Connects a Zotero library to AI assistants. (MCP, 6.7k)
- [claude-scholar](https://github.com/Galaxy-Dawn/claude-scholar) - Semi-automated academic research assistant. (skill, 6.3k)
- [Auto-Empirical-Research-Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills) - Empirical research in the social sciences. (skill, 5.7k)
- [science-skills](https://github.com/google-deepmind/science-skills) - Science skills from Google DeepMind. (skill, 3.9k)
- [llm-for-zotero](https://github.com/yilewang/llm-for-zotero) - Research agent inside Zotero. (tool, 3.8k)
- [paper-search-mcp](https://github.com/openags/paper-search-mcp) - Search and download papers from arXiv, PubMed, bioRxiv, and more. (MCP, 3.4k)
- [arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) - arXiv reading, BibTeX, and topic watches. (MCP, 3.4k)
- [papersgpt-for-zotero](https://github.com/papersgpt/papersgpt-for-zotero) - Chat with the PDFs in Zotero. (tool, 2.7k)
- [paperbanana](https://github.com/llmsresearch/paperbanana) - Makes academic figures and diagrams. (tool, 2.6k)
- [Awesome-Journal-Skills](https://github.com/brycewang-stanford/Awesome-Journal-Skills) - Submission rules for journals and conferences. (skill, 1.7k)
- [DeepPaperNote](https://github.com/917Dhj/DeepPaperNote) - Turns a paper into an Obsidian note. (skill, 1.6k)
- [ClawBio](https://github.com/ClawBio/ClawBio) - Bioinformatics. (skill, 1.2k)
- [gs-skills](https://github.com/cookjohn/gs-skills) - Google Scholar search, citation tracking, and Zotero export. (skill, 558)
- [paper2anything](https://github.com/QuZhan51496/paper2anything) - Turns a paper PDF into slides, a poster, or a webpage. (skill, 526)
- [labrat](https://github.com/fcakyon/labrat) - Paper reproduction, experiment design, and paper review. (skill, 515)
- [nature-academic-search](https://github.com/wp-a/nature-academic-search) - Literature search and citation verification; also an MCP server. (skill, 462)
- [Google-Scholar-MCP-Server](https://github.com/JackKuo666/Google-Scholar-MCP-Server) - Google Scholar search. (MCP, 442)
- [OverleafMCP](https://github.com/mjyoo2/OverleafMCP) - Read and update Overleaf LaTeX projects. (MCP, 388)
- [olcli](https://github.com/aloth/olcli) - Syncs Overleaf projects from the terminal. (tool, 338)
- [paper-preflight](https://github.com/Fanglei-Liu/paper-preflight) - Checks every reference before you submit. (skill, 334)

## Writing

- [humanizer](https://github.com/blader/humanizer) - Removes signs of AI-generated writing from text. (skill, 86k)
- [Humanizer-zh](https://github.com/op7418/Humanizer-zh) - Humanizer for Chinese. (skill, 26k)
- [oh-story](https://github.com/zenstory-ai/oh-story) - Chinese web novels. (skill, 10k)
- [linkedin-skills](https://github.com/sergebulaev/linkedin-skills) - LinkedIn posts and comments. (skill, 9.5k)
- [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) - Removes AI tells from papers and grant proposals. (skill, 8.2k)
- [asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) - Rewrites unclear text in Simplified Technical English. (skill, 7.8k)
- [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) - Audits text for AI patterns. (skill, 7.1k)
- [chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) - Chinese novels of 10 to 50 chapters. (skill, 6.9k)
- [sepia](https://github.com/Nanako0129/sepia) - Makes AI writing sound less like AI. (skill, 4.2k)
- [yomiyasu](https://github.com/nanaism/yomiyasu) - Makes AI-written Japanese read naturally. (skill, 3.9k)
- [natural-japanese](https://github.com/coji/natural-japanese) - Clear business Japanese. (skill, 2.2k)

## Documents, slides, and sheets

- [book-to-skill](https://github.com/virgiliojr94/book-to-skill) - Turns a book into a skill. (skill, 41k)
- [frontend-slides](https://github.com/zarazhangrui/frontend-slides) - Web slides. (skill, 35k)
- [OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) - Reads and edits Word, Excel, and PowerPoint files. (tool, 34k)
- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) - HTML slides in magazine and Swiss styles. (skill, 32k)
- [genoffice](https://github.com/genspark-ai/genoffice) - AI office suite for docs, sheets, slides, and PDFs. (tool, 16k)
- [dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill) - Presentations you can edit in the browser. (skill, 12k)
- [codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill) - Image-based PowerPoint slides. (skill, 8.7k)
- [answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) - Answers hard questions with a one-page HTML file. (skill, 7.2k)
- [GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) - Chinese PowerPoint templates. (skill, 4.7k)
- [excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) - Creates and edits Excel files. (MCP, 4.5k)
- [image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) - Turns slide images into editable slides. (skill, 3.8k)
- [latex-document-skill](https://github.com/ndpvt-web/latex-document-skill) - LaTeX templates and scripts. (skill, 884)

## Notes and office apps

- [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) - Obsidian, Markdown, Bases, and JSON Canvas. (skill, 60k)
- [siyuan](https://github.com/siyuan-note/siyuan) - Self-hosted notes for people and agents. (tool, 48k)
- [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) - Build, test, and debug n8n workflows. (MCP, 23k)
- [larksuite/cli](https://github.com/larksuite/cli) - Official Lark and Feishu command line tool. (tool, 19k)
- [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) - Organizes an Obsidian vault for you. (skill, 17k)
- [claudian](https://github.com/YishenTu/claudian) - Puts Claude Code and Codex inside Obsidian. (tool, 16k)
- [n8n-skills](https://github.com/czlonkowski/n8n-skills) - Builds n8n workflows. (skill, 6.9k)
- [mcp-atlassian](https://github.com/sooperset/mcp-atlassian) - Jira and Confluence. (MCP, 6.3k)
- [notion-mcp-server](https://github.com/makenotion/notion-mcp-server) - Notion's official MCP server. (MCP, 4.8k)
- [mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) - Obsidian through its REST API. (MCP, 4.6k)
- [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) - Builds and maintains an Obsidian wiki. (skill, 4.2k)
- [google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) - Gmail, Calendar, Docs, Sheets, and Drive. (MCP, 3.7k)
- [obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) - API and MCP server for your vault. (MCP, 3.3k)
- [slack-mcp-server](https://github.com/korotovsky/slack-mcp-server) - Slack. (MCP, 1.9k)

## Chat and social media

- [postiz-app](https://github.com/gitroomhq/postiz-app) - Schedules social media posts. (tool, 45k)
- [xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) - Xiaohongshu (RedNote). (MCP, 18k)
- [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) - Instagram and Reels. (skill, 15k)
- [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) - YouTube scripts, titles, and thumbnails. (skill, 13k)
- [social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) - Posts, comments, ads, and trends. (skill, 10k)
- [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) - Social cards and covers. (skill, 8.7k)
- [whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) - WhatsApp. (MCP, 7.2k)
- [go-whatsapp-web-multidevice](https://github.com/aldinokemal/go-whatsapp-web-multidevice) - WhatsApp REST API and MCP server. (MCP, 5.4k)
- [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) - LinkedIn posts, comments, and profile. (skill, 5.1k)
- [linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server) - LinkedIn profiles, companies, and jobs. (MCP, 4.6k)
- [twitter-cli](https://github.com/jackwener/twitter-cli) - X feed and bookmarks in the terminal. (tool, 3.1k)
- [AgentPhone-AI/skills](https://github.com/AgentPhone-AI/skills) - Phone calls and SMS. (skill, 1.3k)

## Marketing and SEO

- [marketingskills](https://github.com/coreyhaines31/marketingskills) - CRO, copywriting, SEO, and analytics. (skill, 70k)
- [claude-seo](https://github.com/AgriciDaniel/claude-seo) - Technical SEO, schema, and content. (skill, 37k)
- [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) - Search optimization for AI answers. (skill, 13k)
- [open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) - SEO audits, keywords, and rank tracking. (skill, 13k)
- [claude-ads](https://github.com/AgriciDaniel/claude-ads) - Paid ads on 12 platforms. (skill, 12k)
- [marketing-engineering-skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills) - Google Ads, Meta Ads, and more. (skill, 10k)
- [google-ads-meta-ads-mcp](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp) - Google Ads, Meta Ads, and Analytics. (MCP, 9.9k)
- [notfair-plugin](https://github.com/nowork-studio/notfair-plugin) - Google, Microsoft, and Meta ads. (skill, 4.5k)
- [claude-blog](https://github.com/AgriciDaniel/claude-blog) - Researches and writes blog posts. (skill, 3.3k)
- [aso-skills](https://github.com/appeeky/aso-skills) - App Store optimization. (skill, 2.5k)
- [Brand-building-skills](https://github.com/arnabbagxd/Brand-building-skills) - Naming, identity, and positioning. (skill, 1.1k)

## Business and jobs

- [career-ops](https://github.com/career-ops-hq/career-ops) - Job search agent. (tool, 92k)
- [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) - Job applications built on Claude Code. (tool, 77k)
- [Jobs_Applier_AI_Agent](https://github.com/feder-cr/Jobs_Applier_AI_Agent) - Fills in job applications for you to review. (tool, 33k)
- [pm-skills](https://github.com/phuryn/pm-skills) - Product management, from discovery to launch. (skill, 29k)
- [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) - Product management. (skill, 8.5k)
- [founder-skill](https://github.com/Jakeschincariol/founder-skill) - Tests a business idea before launch. (skill, 7.4k)
- [wondelai/skills](https://github.com/wondelai/skills) - Methods from well-known business and design books. (skill, 4.7k)
- [freehire](https://github.com/strelov1/freehire) - Search engine for tech jobs. (MCP, 4.3k)
- [ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills) - Resumes and job applications. (skill, 3.8k)
- [stripe/ai](https://github.com/stripe/ai) - Stripe's tools for AI products. (MCP, 2.2k)
- [lenny-skills](https://github.com/RefoundAI/lenny-skills) - Product skills from Lenny's Podcast. (skill, 1.7k)
- [product-engineering](https://github.com/phuryn/product-engineering) - From product decisions to shipping. (skill, 1.3k)
- [claude-skills-founder](https://github.com/emotixco/claude-skills-founder) - Briefs, competitors, and pricing. (skill, 1.1k)

## Finance

- [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) - Daily stock analysis for several markets. (tool, 79k)
- [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) - Trading research agent. (tool, 45k)
- [ai-berkshire](https://github.com/xbtlin/ai-berkshire) - Value investing research. (skill, 18k)
- [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) - Day trading charts, news, and timing. (skill, 14k)
- [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) - Market analysis, charts, and screeners. (skill, 11k)
- [tradingmcp](https://github.com/atilaahmettaner/tradingmcp) - Quotes, options, and backtests. (MCP, 5.4k)
- [finance-skills](https://github.com/himself65/finance-skills) - Financial analysis. (skill, 3.8k)
- [AlphaGBM/skills](https://github.com/AlphaGBM/skills) - Stock and options research. (skill, 3.6k)
- [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) - Stock market data. (MCP, 2.3k)

## Diagrams

- [archify](https://github.com/tt-a1i/archify) - Diagrams from an idea or a codebase. (skill, 116k)
- [diagram-design](https://github.com/cathrynlavery/diagram-design) - Editorial diagrams in 54 types. (skill, 85k)
- [next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) - Draws draw.io diagrams from a chat. (tool, 38k)
- [visual-explainer](https://github.com/nicobailon/visual-explainer) - HTML pages for diagrams, diffs, and plans. (skill, 12k)
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill) - draw.io diagrams from text or code. (skill, 12k)
- [architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) - System architecture diagrams. (skill, 7.8k)
- [excalidraw-mcp](https://github.com/excalidraw/excalidraw-mcp) - Official Excalidraw server. (MCP, 5.8k)
- [excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) - Excalidraw diagrams. (skill, 5.5k)
- [effective-html](https://github.com/plannotator/effective-html) - Wireframes, plans, and diagrams as HTML. (skill, 4.5k)
- [axton-obsidian-visual-skills](https://github.com/axtonliu/axton-obsidian-visual-skills) - Canvas, Excalidraw, and Mermaid for Obsidian. (skill, 3.7k)
- [Pretty-mermaid-skills](https://github.com/imxv/Pretty-mermaid-skills) - Mermaid diagrams as SVG or ASCII. (skill, 1.6k)

## Video

- [hyperframes](https://github.com/heygen-com/hyperframes) - Edit, create, and remake videos with coding agents. (skill, 117k)
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) - Video production from plain language. (tool, 92k)
- [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) - Film styles made in code. (skill, 35k)
- [Concat](https://github.com/jub0t/Concat) - Open source video editor like CapCut. (MCP, 31k)
- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) - Product promos with Remotion. (skill, 30k)
- [autoclip](https://github.com/zhouxiaoka/autoclip) - Cuts long videos into clips. (tool, 26k)
- [brag](https://github.com/latent-spaces/brag) - Makes a launch video for your project. (skill, 25k)
- [openmotion](https://github.com/nexu-io/openmotion) - Turns a reference video into editable motion graphics. (tool, 22k)
- [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) - Local video editing with FFmpeg. (skill, 19k)
- [cinetic](https://github.com/Leonxlnx/cinetic) - Launch films and motion design from code. (skill, 16k)
- [stickman-video-director](https://github.com/doorlessai/stickman-video-director) - Turns a script into an animated stickman video. (skill, 16k)
- [remotion-dev/skills](https://github.com/remotion-dev/skills) - Remotion's agent skills. (skill, 11k)
- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) - Code animation in 35 art styles. (skill, 9.3k)
- [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) - Animated story shorts with three.js and Remotion. (skill, 8.1k)
- [explainer-video](https://github.com/doorlessai/explainer-video) - Explainers in the style of popular channels. (skill, 7.8k)
- [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) - Control DaVinci Resolve Studio. (MCP, 5k)
- [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) - Animations for reels. (skill, 4.5k)
- [anything2explainer](https://github.com/Vincentwei1021/anything2explainer) - Turns a topic into a narrated explainer video. (skill, 4.4k)
- [bang-motion](https://github.com/bangtutorial/bang-motion) - Openers, promos, and kinetic type. (skill, 4.1k)
- [motion-skills](https://github.com/iart-ai/motion-skills) - Motion graphics, animation, and video skills. (skill, 3.9k)
- [herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) - Edit videos, reels, and Shorts from transcripts. (skill, 3.9k)
- [OpenChatCut](https://github.com/0xsline/OpenChatCut) - Edits video through chat, with a timeline. (MCP, 3.9k)
- [Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP) - Control Adobe Premiere Pro. (MCP, 1.2k)

## Images, music, and voice

- [garden-skills](https://github.com/ConardLi/garden-skills) - Web design and image generation. (skill, 17k)
- [pixelfx](https://github.com/patch-gg/pixelfx) - Pixel art effects in code. (skill, 15k)
- [GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) - Prompt gallery and skill for GPT Image. (skill, 6.4k)
- [ableton-mcp](https://github.com/ahujasid/ableton-mcp) - Ableton Live. (MCP, 3.7k)
- [MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - Speech, image, and video generation. (MCP, 1.6k)
- [banana-claude](https://github.com/AgriciDaniel/banana-claude) - Images with Gemini. (skill, 1.4k)
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) - Image, video, and audio generation through ComfyUI. (MCP, 1.1k)

## 3D and CAD

- [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) - Control Blender with an LLM. (MCP, 43k)
- [sculta](https://github.com/wrong-nebula/sculta) - 3D modeling engine for agents. (MCP, 42k)
- [pascalorg/editor](https://github.com/pascalorg/editor) - 3D architecture editor. (MCP, 27k)
- [solidcraft](https://github.com/tangency-labs/solidcraft) - Parametric CAD application with MCP automation. (MCP, 24k)
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) - Blender production pipeline from blockout to engine export. (skill, 10k)
- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) - Blender modeling, UVs, PBR, and baking workflows. (skill, 8.4k)
- [scenario-labs/skills](https://github.com/scenario-labs/skills) - Images, video, audio, and 3D with Scenario. (skill, 6.2k)
- [threejs-skills](https://github.com/CloudAI-X/threejs-skills) - Three.js skills. (skill, 5.9k)
- [teardown](https://github.com/elvarofficial/teardown) - Turns a machine into a 3D model you can take apart. (skill, 5.6k)
- [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - PCB design through KiCad. (MCP, 4.2k)
- [freecad-mcp](https://github.com/neka-nat/freecad-mcp) - Controls FreeCAD. (MCP, 3.9k)
- [solidworks-automation-skill](https://github.com/wzyn20051216/solidworks-automation-skill) - Desktop CAD automation; also an MCP toolkit. (skill, 3.7k)
- [3dviz-pro-max](https://github.com/viettranx/3dviz-pro-max) - Turns an idea into a Three.js or Blender scene. (skill, 1.9k)
- [CAD-MCP](https://github.com/daobataotie/CAD-MCP) - Controls CAD programs. (MCP, 829)
- [Autocad-MCP](https://github.com/U-C4N/Autocad-MCP) - Draw, edit, and read AutoCAD drawings. (MCP, 765)
- [freecad-ai](https://github.com/ghbalf/freecad-ai) - AI assistant for FreeCAD. (tool, 684)

## Games

- [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) - Sets up Claude Code as a game studio. (skill, 45k)
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) - Skills for Godot, Unity, and other engines. (skill, 19k)
- [unity-mcp](https://github.com/CoplayDev/unity-mcp) - Control the Unity Editor. (MCP, 17k)
- [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) - 2D characters, maps, and small games. (skill, 14k)
- [universal-modder](https://github.com/rehan-remade/universal-modder) - Mods for PC games you own. (skill, 10k)
- [opengame](https://github.com/nexu-io/opengame) - Unity and Unreal game agent. (skill, 8.1k)
- [godogen](https://github.com/htdt/godogen) - Build games with Claude Code, Codex, or Antigravity. (skill, 8k)
- [godot-mcp](https://github.com/Coding-Solo/godot-mcp) - Launch Godot, run projects, and read debug output. (MCP, 7.5k)
- [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP) - Unity skills, MCP tools, and CLI. (MCP, 4.9k)
- [sprite-gen](https://github.com/aldegad/sprite-gen) - 2D sprites and animation sheets. (skill, 4.9k)
- [godot-ai](https://github.com/hi-godot/godot-ai) - MCP server and AI tools for Godot. (MCP, 4.4k)
- [threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) - Playable Three.js browser games. (skill, 4.1k)
- [pixelcore](https://github.com/xikhar/pixelcore) - Pixel art games and animations. (skill, 4k)
- [unreal-mcp](https://github.com/chongdashu/unreal-mcp) - Control Unreal Engine with natural language. (MCP, 2.2k)
- [mcp-unity](https://github.com/CoderGamester/mcp-unity) - Another Unity Editor server. (MCP, 2k)
- [Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) - Unreal levels, Blueprints, UI, and materials. (MCP, 1.2k)
- [roblox-game-skill](https://github.com/brockmartin/roblox-game-skill) - Roblox game development. (skill, 740)
- [roblox-ai-skills](https://github.com/SyphoDev-yt/roblox-ai-skills) - Luau and Roblox games. (skill, 590)
- [robloxstudio-mcp](https://github.com/Chrrxs/robloxstudio-mcp) - Roblox Studio debugging and playtesting. (MCP, 483)

## Pentesting and security

- [security-audit-skill](https://github.com/cloudflare/security-audit-skill) - Security audits with verified findings. (skill, 91k)
- [ARTEX](https://github.com/BaaRai/ARTEX) - Self-hosted AI pentesting system. (tool, 59k)
- [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) - Bug hunting and external red-team skills. (skill, 41k)
- [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) - Community cybersecurity skills mapped to MITRE ATT&CK and NIST CSF. (skill, 38k)
- [pentagi](https://github.com/vxcontrol/pentagi) - Autonomous pentesting agents. (tool, 37k)
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - Scans agent skills for vulnerabilities and malicious patterns. (tool, 31k)
- [hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) - Lets agents run 150+ cybersecurity tools. (MCP, 17k)
- [Claude-Red](https://github.com/SnailSploit/Claude-Red) - Offensive security skill library. (skill, 14k)
- [trailofbits/skills](https://github.com/trailofbits/skills) - Security research and audits from Trail of Bits. (skill, 9.2k)
- [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) - Scans agents, skills, and MCP servers. (tool, 8.1k)
- [raptor](https://github.com/gadievron/raptor) - Turns Claude Code into an offensive and defensive security agent. (skill, 4.2k)
- [redamon](https://github.com/samugit83/redamon) - Self-hosted pentesting framework. (tool, 4k)
- [ctf-skills](https://github.com/ljagiello/ctf-skills) - CTF web, pwn, crypto, reversing, forensics, and OSINT. (skill, 4k)
- [pentest-ai-agents](https://github.com/0xSteph/pentest-ai-agents) - Subagents for authorized testing. (skill, 2.6k)
- [burp-ai-agent](https://github.com/six2dez/burp-ai-agent) - Burp Suite extension with MCP tools and AI analysis. (MCP, 1.6k)
- [recon-skills](https://github.com/uphiago/recon-skills) - Recon and web pentest skills. (skill, 1.5k)
- [MCP-Kali-Server](https://github.com/Wh0am123/MCP-Kali-Server) - Connects an agent to a Kali Linux machine. (MCP, 919)
- [PortSwigger/mcp-server](https://github.com/PortSwigger/mcp-server) - Official Burp Suite server. (MCP, 45)

## Reverse engineering

- [rea](https://github.com/morluto/rea) - Reverse engineering for apps, websites, and binaries. (skill, 516k)
- [reverse-skill](https://github.com/zhaoxuya520/reverse-skill) - Reverse engineering and authorized pentest skill router. (skill, 47k)
- [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) - Reverse engineering through IDA Pro. (MCP, 14k)
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) - Reverse engineering through Ghidra. (MCP, 12k)
- [bla](https://github.com/qybaihe/bla) - Hardens your own builds against AI reverse engineering. (MCP, 9.4k)
- [android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) - Android apps. (skill, 9k)
- [ghidra-mcp](https://github.com/bethington/ghidra-mcp) - Ghidra GUI plugin and headless server. (MCP, 6.6k)
- [hooker](https://github.com/CreditTone/hooker) - Frida toolkit for Android. (tool, 5.4k)
- [x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) - x64dbg debugger. (MCP, 3.1k)
- [jshookmcp](https://github.com/vmoranv/jshookmcp) - JavaScript and app analysis. (MCP, 2.2k)

## Smart home and hardware

- [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) - Voice assistant for ESP32 boards. (tool, 35k)
- [ha-mcp](https://github.com/homeassistant-ai/ha-mcp) - Home Assistant. (MCP, 8.7k)
- [tapo](https://github.com/mihai-dinculescu/tapo) - TP-Link Tapo devices. (MCP, 895)

## Health, law, and school

- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) - Socratic tutor from Jane Street. (skill, 22k)
- [openmed](https://github.com/maziyarpanahi/openmed) - Local tools for clinical text. (tool, 6.3k)
- [rederive](https://github.com/EricJujianZou/rederive) - Quizzes you on code that AI wrote for you. (skill, 2.8k)
- [learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) - Builds your skills while you code with AI. (skill, 2.7k)
- [mirobody](https://github.com/thetahealth/mirobody) - Self-hosted health records. (tool, 2k)
- [ai-legal-claude](https://github.com/zubair-trabzada/ai-legal-claude) - Contract review and NDAs. (skill, 1.9k)
- [Claude-Skills-Governance-Risk-and-Compliance](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) - ISO 27001 and other compliance work. (skill, 1.2k)
- [education-agent-skills](https://github.com/GarethManning/education-agent-skills) - Teaching and curriculum. (skill, 1.2k)

## Travel

- [TREK](https://github.com/liketrek/TREK) - Travel planner for groups. (MCP, 17k)
- [fli](https://github.com/punitarani/fli) - Google Flights search. (MCP, 3.7k)
- [LetsFG](https://github.com/LetsFG/LetsFG) - Finds flights and hotels. (tool, 2.4k)
- [travel-hacking-toolkit](https://github.com/borski/travel-hacking-toolkit) - Award flights, points, and miles. (skill, 1.2k)

## Websites and stores

- [mcp-adapter](https://github.com/WordPress/mcp-adapter) - Official WordPress adapter. (MCP, 2k)
- [novamira](https://github.com/use-novamira/novamira) - Full WordPress access. (MCP, 807)
- [elementor-mcp](https://github.com/msrbuilds/elementor-mcp) - Elementor pages. (MCP, 787)

## Making and running MCP servers and skills

- [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) - Anthropic's plugin directory. (list, 51k)
- [vercel-labs/skills](https://github.com/vercel-labs/skills) - Installs skills into almost any coding agent. (tool, 46k)
- [claude-code-templates](https://github.com/davila7/claude-code-templates) - Installs agents, commands, hooks, and skills. (tool, 35k)
- [composio](https://github.com/ComposioHQ/composio) - Connects agents to other apps and handles sign-in. (tool, 32k)
- [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) - Builds MCP servers in Python. (tool, 29k)
- [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK. (tool, 25k)
- [SkillOpt](https://github.com/microsoft/SkillOpt) - Improves skills by testing them. (tool, 20k)
- [Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) - Turns docs, repos, and PDFs into skills. (skill, 16k)
- [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) - Official TypeScript SDK. (tool, 14k)
- [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) - Tests MCP servers. (tool, 12k)
- [mcp-use](https://github.com/mcp-use/mcp-use) - Framework for MCP servers and apps. (tool, 11k)
- [modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) - The MCP specification. (tool, 10k)
- [skills-manager](https://github.com/xingkongliang/skills-manager) - Desktop app for managing skills. (tool, 8.3k)
- [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) - Official MCP server registry. (tool, 7.6k)
- [darwin-skill](https://github.com/alchaincyf/darwin-skill) - Tests and improves your skills. (skill, 7.5k)
- [agentgateway](https://github.com/agentgateway/agentgateway) - Proxy for agents and MCP servers. (tool, 7.1k)
- [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) - Tests skills for quality and security. (tool, 5.2k)
- [mcp-context-forge](https://github.com/IBM/mcp-context-forge) - MCP gateway and registry. (tool, 5.1k)
- [mcpo](https://github.com/open-webui/mcpo) - Turns an MCP server into an OpenAPI server. (tool, 4.5k)
- [one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) - Improves skills from your corrections. (skill, 4.3k)
- [skillshare](https://github.com/runkids/skillshare) - Syncs skills and MCP servers across agents. (tool, 3.9k)
- [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) - Builds MCP servers in TypeScript. (tool, 3.3k)
- [supergateway](https://github.com/supercorp-ai/supergateway) - Runs stdio servers over HTTP. (tool, 3.1k)
- [mcphub](https://github.com/samanhappy/mcphub) - Manages many MCP servers in one place. (tool, 3k)

## More lists

- [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) - AI agents, skills, and RAG apps. (list, 150k)
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Curated MCP servers. (list, 100k)
- [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) - Curated Claude Skills. (list, 82k)
- [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) - Claude Code tips. (list, 77k)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - Curated Claude Code resources. (list, 61k)
- [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) - Thousands of skills in one catalog. (list, 56k)
- [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) - Curated OpenClaw skills. (list, 55k)
- [awesome-copilot](https://github.com/github/awesome-copilot) - Instructions, agents, and skills for GitHub Copilot. (list, 43k)
- [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) - More than 1,000 skills. (list, 39k)
- [agentskills/agentskills](https://github.com/agentskills/agentskills) - The Agent Skills specification. (list, 29k)
- [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) - Subagents by use case. (list, 28k)
- [mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) - Microsoft's MCP course. (list, 18k)
- [awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) - Curated Codex skills. (list, 18k)
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - Claude Skills and resources. (list, 16k)
- [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) - Another list of Claude Skills. (list, 11k)
- [awesome-blender](https://github.com/agmmnn/awesome-blender) - Blender add-ons, assets, tutorials, and AI tools. (list, 8.2k)
- [awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) - Remote MCP servers. (list, 7.1k)
- [awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) - Skill directories and tutorials. (list, 6.5k)
- [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) - Video skills and toolkits for coding agents. (list, 4.5k)
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) - Another list of MCP servers. (list, 4.4k)
- [Awesome-REA](https://github.com/reacher-z/Awesome-REA) - Reverse engineering tools and papers. (list, 4.3k)

## How to install

### Skills

The [skills](https://github.com/vercel-labs/skills) installer works with more than 70 agents. Name the repo and your agent:

```bash
npx skills add JuliusBrussee/caveman -a gemini-cli
```

Other agent names: `antigravity`, `claude-code`, `cline`, `codex`, `continue`, `cursor`, `github-copilot`, `goose`, `grok`, `kimi-code-cli`, `openclaw`, `opencode`, `pi`, `qwen-code`, `trae`, `windsurf`, `zed`. The [full list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) also shows where each agent keeps its skills.

Some repos have their own installer, so check their README first.

### MCP servers

This adds Playwright. Change the name and the command for other servers.

```bash
gemini mcp add playwright npx @playwright/mcp@latest
codex mcp add playwright npx @playwright/mcp@latest
claude mcp add playwright npx @playwright/mcp@latest
qwen mcp add playwright npx @playwright/mcp@latest
grok mcp add playwright -- npx @playwright/mcp@latest
amp mcp add playwright -- npx @playwright/mcp@latest
```

In Copilot CLI, type `/mcp add`. In Kimi Code, type `/mcp-config`. In Cursor, open Settings, then MCP. OpenCode has [its own format](https://opencode.ai/docs/mcp-servers/).

Most other apps, including Antigravity, Windsurf, Kiro, and Cline, take this in their MCP config file:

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
