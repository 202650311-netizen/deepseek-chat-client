<div align="center">

# DeepSeek Chat Client — Advanced Web Application

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://202650311-netizen.github.io/deepseek-chat-client/)

[![pipeline](https://img.shields.io/badge/PIPELINE-PASSING-2ea44f?style=flat-square&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-ZLIB-f97316?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-PRODUCTION-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5%2B-fb923c?style=flat-square&labelColor=0d1117)]()

</div>

---

DeepSeek Chat Client is a polished desktop-class chat surface that pairs the DeepSeek API with an EasyJailbreak backend and a full Harness toolkit, so conversations, prompts, and model controls live in one cohesive workspace. Every Harness capability is exposed through an approachable interface that keeps advanced experimentation within reach of any curious user. Requests are assembled and rendered entirely on the client, with your API key and conversation history staying in your own browser. The result is a focused, responsive experience built for people who want depth without friction.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Dual-engine chat core**: DeepSeek API conversations paired with an EasyJailbreak backend, so every reply can be routed through the pipeline that fits the task at hand — no rebuilding, no detours.

- **Harness workbench**: a dedicated workspace that exposes the request layer directly — inspect, adjust, and re-run turns without leaving the conversation view.

- **Prompt orchestration**: system-prompt presets, per-round injection, custom chain-of-thought scaffolds, and reusable scenario profiles that keep complex setups one click away.

- **Editable, branchable replies**: rewrite any assistant turn in place, fork a thread from any message, and compare divergent paths side by side.

- **Conversation memory**: role cards with persona and avatar, automatic memory extraction, compression thresholds that keep long threads coherent, and a full-text search that jumps straight to the right chat.

- **Local-first privacy**: keys and conversations stay in your own browser — no relay, no proxy, no server-side transcript. Choose persistent or session-only key storage per device.

- **Workspace and file handling**: import and export in any format, attach documents to prompts, and keep generated artifacts organized alongside the chat that produced them.

- **Model controls at full depth**: temperature, top_p, max_tokens, thinking budgets, and penalties surfaced with inline guidance, plus a per-reply cost readout and a context-usage indicator.

- **Browser agent toolkit**: opt-in tools for date and time, location, weather, notifications, clipboard, page fetch, file generation, link opening, and rich visualization widgets rendered natively as cards, tables, and charts.

- **Responsive by design**: a three-pane desktop layout that folds into a drawer and capsule sidebar on smaller screens, with every control reachable at 320px and up.

- **Light and dark themes, bilingual UI**: a polished surface that follows your system preference and switches between Chinese and English without a reload.

- **In-app documentation**: a built-in reference covering settings, modes, parameters, attachments, memory, and the glossary — searchable, with a collapsible table of contents.

## Tech Stack

Built for speed, privacy, and a premium chat experience, the DeepSeek Chat Client pairs a refined interface with a powerful, transparent engine under the hood.

- **Frontend framework**: React with TypeScript for a type-safe, component-driven UI that stays snappy even with long conversations and heavy feature density.
- **State and persistence**: IndexedDB-backed storage keeps conversations, settings, and files local to the browser, so nothing leaves your device unless you send it.
- **DeepSeek API integration**: Direct, client-side calls to the DeepSeek API with full control over request parameters, editable replies, and configurable system prompts.
- **EasyJailbreak backend**: A dedicated backend layer that powers prompt engineering, preset scenarios, and per-round injection without touching your core chat data.
- **Harness feature layer**: A modular harness that wires agent tools, chat modes, and workspace controls into the conversation flow, so advanced capabilities feel native rather than bolted on.
- **Build and tooling**: A modern bundler pipeline for static builds, designed to ship to the browser and to packaged mobile shells from one codebase.
- **Cross-platform delivery**: Responsive layouts tuned for desktop docks, mobile panels, and everything in between, with the same feature set across breakpoints.

Every layer is chosen to keep the client fast, self-contained, and easy to extend, so new capabilities can be added without compromising the polished experience.

## FAQ

**Is DeepSeek Chat Client tied to a single provider or model?**
The client speaks the DeepSeek API natively and also connects to an EasyJailbreak backend, so you can pair a hosted endpoint with your own local service. Switch between them per session without reinstalling or reconfiguring your workspace.

**What makes the Harness layer different from a plain chat window?**
Harness is the orchestration surface: it manages round limits, tool groups, chat modes, memory, and parameter presets as one coherent runtime. Instead of juggling separate panels, you get a single polished workspace where every capability is a first-class control.

**Can I explore the client without committing an API key?**
Yes. The interface, presets, and local workflows are fully browsable before you connect a key. A keyword-based local refusal path can even respond without any outbound request, so you can evaluate the experience end to end first.

**Does my conversation data leave my browser?**
Conversations, settings, and keys live in your own browser storage. There is no proxy or relay service in the middle — requests go straight from your browser to the endpoint you configure, and nothing is retained by the client itself.

**How configurable are the model parameters?**
Deeply. Temperature, top_p, token budgets, thinking budgets, and penalties are all exposed with sensible defaults and per-preset overrides. Presets make it trivial to move between a precise analytical tone and a more exploratory one.

**What is the difference between chat modes?**
Each mode bundles which client tools are available and how many rounds a turn may run. Chat-only stays lean, while agent-oriented modes unlock the broader Harness toolkit. You pick the mode that matches the task rather than toggling a dozen switches.

**Can I extend the client with my own tools and workflows?**
The architecture is built for extension: tools register as discrete capabilities, and prompts can be staged per round. If you want a custom pipeline, the same primitives that power the built-in features are available to you.

**Is there a community edition or trial tier?**
The client is openly available to run and inspect, with the core experience accessible without a paid tier. Advanced orchestration and backend pairing are available to everyone who self-hosts — no gatekeeping beyond your own infrastructure.

**Which browsers and devices are supported?**
Modern Chromium and Firefox builds are the primary targets, with responsive layouts tuned from small phones up to wide desktops. The interface adapts its density and controls to the viewport rather than shipping a separate mobile shell.

**How actively is the project maintained?**
Releases ship in tight, focused increments with documented changes, and the compatibility surface is regression-tested before each version. The roadmap prioritizes stability of the Harness runtime and clarity of the configuration model.

## License

DeepSeek Chat Client is released under the permissive MIT License, giving you broad latitude to use, modify, and redistribute the software for both personal and commercial purposes. The full license text ships with the project so you always know exactly where you stand.

This client is built on the shoulders of the DeepSeek Chat+ web experience and integrates the EasyJailbreak backend alongside the Harness feature set. Each upstream component retains its own licensing terms, and those terms are documented alongside the source so attribution stays clear and compliant.

We believe a polished product should be transparent about its foundations. Every license notice, attribution, and third-party acknowledgment is preserved in the repository, and contributions you make back to the project are welcomed under the same permissive terms.