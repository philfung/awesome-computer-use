# <img src="https://github.com/user-attachments/assets/d167261f-b73f-42af-bddf-0ec2ed1b21d9" height="150"/> Awesome Computer Use 
Curated list of papers + libraries related to computer GUI use via LLMs.\
Highly opinionated, focus on quality vs quantity.

## Frameworks

*🔴 target · 🟣 interface · 🟨 host · 🟧 method · 🟢 license*

* **[Agent QA](https://github.com/vostride/agent-qa) ★ 838** - Self-improving QA agent for natural-language web and mobile regression tests, with execution memory and UI-change adaptation. 🔴 web+mobile 🟣 test-harness 🟢 FSL
* **[computer-use-linux](https://github.com/m3lonxd/computer-use-linux) ★ 13** - CLI, 32-tool MCP server, and HTTP/skill toolkit for Linux (Wayland/X11), Windows, and macOS: AT-SPI/UIA/AX identity-proof refs, 0.1s PipeWire screenshots, batched `--after` diffs, live terminal reading/typing, and parallel agents with distinct visible cursors. 🔴 Linux+Windows+macOS 🟣 MCP+CLI+HTTP 🟨 local 🟧 a11y+pixel 🟢 MIT
* **[deskwright](https://github.com/tristanmuzzu/deskwright) ★ 12** - MCP server for computer use on a real GNOME/Wayland Linux desktop: presses widgets through their AT-SPI accessibility actions instead of pixel coordinates, and can run on a headless GNOME session on a virtual monitor so it never takes the user's screen. 🔴 Linux 🟣 MCP 🟨 local 🟧 a11y 🟢 Apache
* **[easi.run](https://github.com/julianosig/easi.run) ★ 205** - Self-hosted Chrome for AI agents via MCP/REST, with live viewing, encrypted profiles and human takeover for logins, 2FA and approvals. 🔴 Chrome 🟣 MCP+REST 🟨 self-hosted 🟢 AGPL
* **[ESP32 iPhone Agent](https://github.com/onehumanbeing/esp32-iphone-agent) ★ 6,141** - Agent that lets any OpenAI-compatible vision model use a real iPhone: it sees the screen through AirPlay mirroring and taps, swipes and types through an ESP32-S3 plugged in as a USB mouse and keyboard, with no Mac, developer account or jailbreak. 🔴 iPhone 🟨 local-real-phone 🟧 pixel 🟢 MIT
* **[Fazm](https://github.com/mediar-ai/fazm) ★ 357** - Voice-controlled AI agent for macOS using accessibility APIs and ScreenCaptureKit. 🔴 macOS 🟣 voice 🟧 a11y 🟢 MIT
* **[Glass](https://github.com/Ntarasiuk/glass) ★ 280** - Remote desktop for macOS, Windows and Linux with an MCP server (`glass mcp`): agents get screenshots, pointer, keyboard and, on a Mac, the Accessibility tree of real computers on your tailnet, while you watch live and approve risky steps from your phone. 🔴 macOS+Windows+Linux 🟣 MCP 🟧 pixel+a11y 🟢 MIT
* **[gripui](https://github.com/DO-SAY-GO/gripui) ★ 0** - Commercial local CLI and stdio MCP server (`com.gripui/grip`) that lets AI agents drive local Chrome (CDP) or Firefox (WebDriver BiDi) through structured page state (`gripui hud`) and numbered action refs (`gripui do <n>`), with mid-run `human-drives` / `agent-drives` handoff for logins, 2FA, and CAPTCHAs. Paid ($79/yr Solo Dev, $499/yr Pro Runner; no free tier; [pricing](https://gripui.com/go/gh-philfung-cua?to=pricing)). 🔴 Chrome+Firefox 🟣 CLI+MCP 🟧 structured 🟢 Proprietary
* **[ibara](https://github.com/MayberryDT/ibara) ★ 16** - MCP server that lets agents use the desktops, browsers and apps on Omarchy computers you own, connected over your Tailscale network. 🔴 Linux 🟣 MCP 🟨 tailscale 🟢 MIT
* **[kumoba](https://github.com/Parassharmaa/kumoba) ★ 5** - Self-hosted sandboxes for computer use: each one is a hardware-isolated VM (KVM on Linux, Hypervisor.framework on Apple silicon) that boots in under a second with a Linux desktop and Chromium, which agents drive through CLI commands or MCP tools (screenshot, ui-tree, click, type) while you watch live in the browser. 🔴 desktop-VM 🟣 CLI+MCP 🟨 sandbox 🟧 pixel+a11y 🟢 Apache
* **[Lookma](https://github.com/liuyoshio/lookma) ★ 2** - Voice-driven agent for macOS: Claude Code operates real apps through accessibility-based MCP tools, with an on-screen overlay that marks each step and spoken approvals. 🔴 macOS 🟣 MCP+voice 🟧 a11y 🟢 MIT
* **[Manina](https://github.com/Manina-AI/manina) ★ 67** - CLI and MCP server (`npx -y manina mcp`) that lets coding agents use a real iPhone or Android phone from a Mac or Windows PC: iPhone screen over AirPlay mirroring with input over Bluetooth (no jailbreak), Android over adb. 🔴 iPhone+Android 🟣 CLI+MCP 🟨 local-real-phone 🟧 pixel 🟢 BUSL
* **[Mobilebox](https://github.com/mobilebox-dev/mobilebox) ★ 2** - Computer use for phones in the cloud: Android 14 phones and iPhone/iPad simulators that any agent drives over a hosted MCP server or REST API, reading the screen as numbered elements and tapping, typing, swiping and installing apps. The phones are a paid hosted service. 🔴 Android+iOS-simulator 🟣 MCP+REST 🟨 cloud 🟧 structured 🟢 MIT
* **[Openpals](https://github.com/borjasolerme/Openpals) ★ 8** - Self-hosted chat app of AI bots (Claude Code, Codex and other agent CLIs) that can each work on a computer you lend them: they click, browse and install things on a Mac or other computer running Openpals, with Accessibility and Screen Recording permissions and shared logged-in browsers. 🔴 desktop 🟣 chat 🟨 self-hosted 🟧 a11y+pixel 🟢 Apache
* **[OpenPhoneUse](https://github.com/joungminsung/OpenPhoneUse) ★ 143** - Computer use for Android: an on-device agent reads the accessibility tree and a Set-of-Mark screenshot, then taps, types and switches apps, with no PC, root or ADB. 🔴 Android 🟨 on-device 🟧 a11y+pixel 🟢 MIT
* **[Openwork](https://github.com/accomplish-ai/coworker) ★ 10,761** - Alternative to Anthropic's Cowork with multi-LLM support for browser automation. 🔴 desktop 🟢 MIT
* **[optics-framework](https://github.com/mozarkai/optics-framework) ★ 567** - Framework for LLM-driven GUI automation of mobile, web and Smart TV apps: a natural-language ReAct mode operates live apps through screenshot → LLM → validated action loops, and an MCP server exposes tap/swipe/verify keywords so any AI agent can drive real devices. 🔴 mobile+web+TV 🟣 MCP 🟨 real-devices 🟧 pixel 🟢 Apache
* **[POK-Agent](https://github.com/Acekorneya/POK-Agent) ★ 6** - Windows computer-use agent where an LLM plans and a fast System 1 decision model acts on UI Automation and OCR targets, replaying recorded action programs for repeated tasks. 🔴 Windows 🟧 a11y+OCR 🟢 Apache
* **[starfall](https://github.com/isonlycoolie/starfall) ★ 0** - Desktop app where Claude Code, Codex, an API key or a local model operates real apps by voice or text: the model gets the controls as short text from UI Automation or the macOS Accessibility API, and a picture only when words are not enough. 🔴 Windows+macOS 🟣 voice+text 🟧 a11y 🟢 Apache-2.0
* **[Swai](https://github.com/shuwei-ai/swai) ★ 71** - On-device personal agent and system-automation platform for HarmonyOS NEXT: embeds DeepSeek Harness in-process (libnode.so), drives uitest / CoreVision OCR / ArkWeb CDP over the device's wireless debugging channel for root-free cross-app automation, and talks directly to HarmonyOS Calendar Kit, files and gallery. 🔴 HarmonyOS 🟨 on-device 🟧 structured+OCR 🟢 Apache
* **[TODO for AI](https://github.com/todoforai/edge) ★ 86** - Agent runtime that runs on your own machine and drives your real logged-in browser (via extension), shell and files, with any model (Claude, GPT, Gemini, Grok, Ollama). 🔴 browser 🟣 extension 🟨 local 🟢 MIT
* **[Thursday](https://github.com/cgoinglove/thursday-agent) ★ 60** - Voice assistant for macOS: a live call on GPT-Live hands work to background agents that drive a real browser and a shell while the conversation continues. 🔴 macOS 🟣 voice 🟢 MIT
* **[UCU (Universal Computer Use)](https://github.com/betoxf/universal-computer-use) ★ 4** - MCP server for computer use on macOS: agents read and operate real apps through the accessibility tree in the background, without moving the pointer or taking window focus. Built on Vercel Labs' agent-desktop. 🔴 macOS 🟣 MCP 🟨 local-background 🟧 a11y 🟢 Apache
* **[wechat-mac-rpa](https://github.com/wq19901103wq/wechat-mac-rpa) ★ 169** - WeChat automation via multimodal AI vision. No protocol hacking, operates through UI. Features memory system, digital twin, smart home skills. 🔴 macOS 🟧 pixel 🟢 MIT

*Number of GitHub stars as of 12/13/2026.*

## Papers
* [ClawBench: Can AI Agents Complete Everyday Online Tasks?](https://arxiv.org/abs/2604.08523) ([code](https://github.com/reacher-z/ClawBench)) ([project](https://claw-bench.com/)) (*UBC, Vector Institute, UWaterloo*) (04/26, cited by 56)
* [OpenCUA: Open Foundations for Computer-Use Agents](https://arxiv.org/abs/2508.09123) ([code](https://github.com/xlang-ai/OpenCUA)) ([project](https://opencua.xlang.ai/)) (*HKU, XLANG Lab*) (08/25, cited by 306)
* [ShowUI: One Vision-Language-Action Model for GUI Visual Agent](https://arxiv.org/abs/2411.17465) ([code](https://github.com/showlab/ShowUI)) (*NUS, Microsoft*) (06/25, cited by 372)
* [WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning](https://arxiv.org/html/2411.02337v1) (*Tsinghua U*) (11/24, cited by 408)
* [Anthropic Claude Computer Use API](https://docs.anthropic.com/en/docs/build-with-claude/computer-use) (*Anthropic*) (10/24)
* [OmniParser for Pure Vision Based GUI Agent](https://microsoft.github.io/OmniParser/) ([code](https://github.com/microsoft/OmniParser)) (*Microsoft*) (08/24, cited by 298)
* [ECLAIR: Enterprise sCaLe AI for woRkflows](https://hazyresearch.stanford.edu/blog/2024-05-18-eclair)([code](https://github.com/HazyResearch/eclair-agents)) (*Stanford U*) (05/24)
* [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://os-world.github.io/) ([code](https://github.com/xlang-ai/OSWorld)) (*HKU*) (05/24, cited by 2,167)
* [Ferret-UI: Grounded Mobile UI Understanding with Multimodal LLMs](https://arxiv.org/abs/2404.05719) ([code](https://github.com/apple/ml-ferret/tree/main/ferretui)) (*Apple*) (04/24, cited by 288)
* [SeeAct: GPT-4V(ision) is a Generalist Web Agent, if Grounded](https://osu-nlp-group.github.io/SeeAct/) ([code](https://github.com/OSU-NLP-Group/SeeAct)) (*OSU*) (01/24, cited by 789)
* [CogAgent: A Visual Language Model for GUI Agents](https://github.com/THUDM/CogVLM2) (*ZhiPu*)(12/23, cited by 1,148)
* [AppAgent: Multimodal Agents as Smartphone Users](https://appagent-official.github.io/) ([code](https://github.com/mnotgod96/AppAgent)) (*TenCent*) (12/23, cited by 695)
* [SoM : Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V](https://som-gpt4v.github.io/) ([code](https://github.com/microsoft/SoM)) (*Microsoft*) (10/23, cited by 1,045)

# Talks
* [LLMs as Computer Users: An Overview](https://www.figma.com/deck/rsWK4sRl0dOahG59bfMhql)

