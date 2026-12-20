# Awesome AI Coding [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI-powered coding tools, libraries, and resources for developers

[English](README.md) | [简体中文](README.zh-CN.md)

This collection focuses on AI tools that enhance the software development workflow - from code completion and generation to testing, review, and deployment.

## Contents

- [🤖 AI Code Assistants & Editors](#-ai-code-assistants--editors)
- [⚡ Code Completion Tools](#-code-completion-tools)
- [🦾 Coding Agents](#-coding-agents)
- [🔍 Code Review & Quality](#-code-review--quality)
- [🧭 Code Search & Navigation](#-code-search--navigation)
- [🧪 Testing & QA](#-testing--qa)
- [🧠 AI Code Models](#-ai-code-models)
- [🏗️ App Builders & Generators](#%EF%B8%8F-app-builders--generators)
- [🎨 UI Generators](#-ui-generators)
- [⌨️ Shell & CLI Assistants](#%EF%B8%8F-shell--cli-assistants)
- [📚 Documentation Tools](#-documentation-tools)
- [☁️ DevOps & Infrastructure](#%EF%B8%8F-devops--infrastructure)
- [🛡️ Security & Vulnerability Detection](#%EF%B8%8F-security--vulnerability-detection)
- [🗄️ Database & API Tools](#%EF%B8%8F-database--api-tools)
- [🔌 Editor Integrations](#-editor-integrations)
- [🔗 Similar Lists](#-similar-lists)

## How to Choose

Browse by category below, or use these quick filters:

### By AI Provider
- **GitHub/OpenAI**: GitHub Copilot, OpenAI Codex, GPT Engineer, AutoGPT
- **Anthropic/Claude**: Claude Code
- **Multi-model** (configurable): Continue, Cursor, Codeium, Cline
- **Open source models**: Code Llama, StarCoder, DeepSeek Coder
- **Proprietary**: Devin AI, Cursor, most commercial services

### By Interface Type
- **Full IDEs**: Cursor, Zed, Devin Desktop
- **IDE Extensions**: Continue, CodeGPT, Codeium (see [Editor Integrations](#editor-integrations))
- **CLI Tools**: Claude Code, Aider, Plandex, GitHub Copilot CLI
- **Web Services**: Most review, testing, and app builder tools
- **Self-hosted**: FauxPilot, TabbyML, OpenHands

### By Deployment Model
- **Cloud-based**: Most commercial tools (GitHub Copilot, Cursor, etc.)
- **Self-hosted**: FauxPilot, TabbyML, OpenHands
- **Hybrid** (local + cloud): Tabnine, Codeium
- **Local-only**: Some self-hosted options with local models

## 🤖 AI Code Assistants & Editors

Full-featured AI-powered development environments and intelligent code assistants.

- [GitHub Copilot](https://github.com/features/copilot) - AI coding assistant with agent mode, background cloud agents, Copilot Spaces, and MCP registry integration.
- [Cursor](https://cursor.sh/) - AI-first code editor built on VSCode with native chat and editing capabilities.
- [Devin Desktop](https://devin.ai/desktop) - Agentic IDE by Cognition (formerly Windsurf) with multi-agent orchestration and built-in Kanban task management.
- [Claude Code](https://claude.ai/code) - Anthropic's official CLI agent with parallel subagents, scheduled routines, computer use, and IDE integrations for VS Code and JetBrains.
- [Sourcegraph Amp](https://sourcegraph.com/amp) - AI coding assistant by Sourcegraph with codebase context awareness.
- [Continue](https://continue.dev/) - Open-source autopilot for VS Code and JetBrains with customizable LLM support.
- [Pieces for Developers](https://pieces.app/) - AI-powered code snippet manager with context-aware suggestions.
- [OpenAI Codex](https://openai.com/codex) - Cloud-based software engineering agent integrated into GitHub Copilot and major AI-native editors.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source terminal AI coding agent powered by Gemini with file system access and MCP support.
- [Antigravity](https://antigravity.google/) - Google's AI-powered coding assistant for development environments.
- [Kiro](https://kiro.dev/) - AWS agentic AI IDE with spec-driven development that converts requirements into code automatically, powered by Claude.
- [Kiro CLI](https://kiro.dev/cli/) - AWS terminal AI coding agent with conversational coding, smart hooks, custom agents, and MCP integration.
- [Zed](https://zed.dev/) - High-performance, multiplayer code editor written in Rust with built-in AI, native agent support (ACP protocol), and an integrated debugger.
- [Amazon Q Developer](https://aws.amazon.com/q/developer/) - AWS AI coding assistant with real-time code suggestions, agentic task handling, and security scanning across VS Code, JetBrains, and CLI.
- [Google Gemini Code Assist](https://codeassist.google/) - Google's enterprise AI coding assistant powered by Gemini models for VS Code and JetBrains.
- [Augment Code](https://www.augmentcode.com/) - Agentic software development platform with organizational context engine, model routing, and pre-built agents for PR authoring, code review, and security.
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

## ⚡ Code Completion Tools

Real-time AI-powered code completion and suggestion engines.

- [Codeium](https://codeium.com/) - Free AI code completion supporting 70+ languages.
- [Tabnine](https://www.tabnine.com/) - AI code completions trained on open source code, offers local and cloud options.
- [FauxPilot](https://github.com/fauxpilot/fauxpilot) - Self-hosted GitHub Copilot alternative.
- [TabbyML](https://tabby.tabbyml.com/) - Self-hosted AI coding assistant with RAG support.
- [Safurai](https://www.safurai.com/) - AI code assistant for Visual Studio Code.
- [Supermaven](https://supermaven.com/) - Fast AI code completion with large context window.
- [CodeGPT](https://codegpt.co/) - Code completion with customizable AI models.

## 🦾 Coding Agents

Autonomous AI agents that can write, debug, and deploy code independently.

- [Devin AI](https://devin.ai/) - Autonomous AI software engineer capable of end-to-end development, integrating with GitHub, AWS, Azure, Slack, and Linear.
- [Devon](https://github.com/entropy-research/Devon) - Open-source pair programmer agent.
- [OpenHands](https://github.com/All-Hands-AI/OpenHands) - Open-source AI agent platform for autonomous software development across entire repositories.
- [Aider](https://aider.chat/) - AI pair programmer that edits code in your local git repository.
- [GPT Engineer](https://github.com/gpt-engineer-org/gpt-engineer) - Build entire codebases from natural language prompts.
- [Smol Developer](https://github.com/smol-ai/developer) - Personal junior developer AI agent.
- [MetaGPT](https://github.com/geekan/MetaGPT) - Multi-agent framework for software development.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - Autonomous GPT-4 agent for development tasks.
- [Plandex](https://plandex.ai/) - Terminal-based AI coding agent for complex tasks.
- [Air](https://air.dev/) - AI agent platform for multitasking development workflows with human-in-the-loop control.
- [Cline](https://cline.bot/) - Open-source VS Code coding agent with plan-and-act mode, MCP support, and compatibility with every major model provider.
- [JetBrains Junie](https://www.jetbrains.com/junie/) - JetBrains' native AI coding agent integrated directly into JetBrains IDEs for autonomous coding tasks.

## 🔍 Code Review & Quality

Automated code review, quality analysis, and refactoring tools.

- [CodeRabbit](https://coderabbit.ai/) - AI-powered code review bot with contextual feedback.
- [Qodo (formerly Codium)](https://www.qodo.ai/) - Automated code review and test generation.
- [Sourcery](https://sourcery.ai/) - AI-powered code review and refactoring for Python.
- [CodeReviewBot](https://github.com/anc95/ChatGPT-CodeReview) - Automated code review using GPT-4.
- [Sweep](https://sweep.dev/) - AI junior developer for pull requests and bug fixes.
- [What The Diff](https://whatthediff.ai/) - AI-powered code review assistant for pull requests.
- [JetBrains Qodana](https://www.jetbrains.com/qodana/) - Smart code quality platform with AI insights.

## 🧭 Code Search & Navigation

Tools for intelligent code search, understanding, and navigation across codebases.

- [Cosine](https://cosine.sh/) - AI-powered codebase indexing and search.
- [Phind](https://www.phind.com/) - AI search engine for developers.
- [Bloop](https://bloop.ai/) - Code search and navigation powered by GPT-4.

## 🧪 Testing & QA

AI-powered testing, test generation, and quality assurance tools.

- [Meticulous](https://meticulous.ai/) - Automated frontend testing without writing tests.
- [TestRigor](https://testrigor.com/) - Plain English test automation using AI.
- [Applitools](https://applitools.com/) - Visual testing and monitoring with AI.
- [Functionize](https://www.functionize.com/) - AI-powered test automation platform.
- [Testim](https://www.testim.io/) - AI-based test automation with self-healing tests.
- [Diffblue Cover](https://www.diffblue.com/) - AI-powered unit test generation for Java.

## 🧠 AI Code Models

Large language models specifically trained for code generation and understanding.

- [Code Llama](https://github.com/facebookresearch/codellama) - Meta's open-source code generation model.
- [StarCoder](https://huggingface.co/bigcode/starcoder) - Open-source LLM for code by BigCode.
- [WizardCoder](https://github.com/nlpxucan/WizardLM) - Enhanced code generation based on StarCoder.
- [Phi-3](https://azure.microsoft.com/en-us/products/phi-3) - Microsoft's small language model with code capabilities.
- [CodeGen](https://github.com/salesforce/CodeGen) - Salesforce's family of code generation models.
- [Replit Code V1.5](https://huggingface.co/replit/replit-code-v1_5-3b) - Replit's code completion model.
- [DeepSeek Coder](https://github.com/deepseek-ai/DeepSeek-Coder) - Open-source code model trained on 2T tokens.

## 🏗️ App Builders & Generators

Low-code/no-code platforms and rapid application generators powered by AI.

- [Bolt.new](https://bolt.new/) - StackBlitz's prompt-to-full-stack app in the browser.
- [Lovable (formerly GPT Engineer)](https://lovable.dev/) - Build full applications from prompts.
- [Pythagora](https://pythagora.ai/) - Build production-ready apps from scratch using GPT-4.
- [Replit](https://replit.com/) - Browser-based IDE with AI-powered app generation.
- [FlutterFlow](https://flutterflow.io/) - Visual app builder with AI code generation.
- [Glide](https://www.glideapps.com/) - Build apps from spreadsheets with AI.
- [Softr](https://www.softr.io/) - Turn Airtable into web apps with AI assistance.
- [Durable](https://durable.co/) - AI website and app builder.
- [Capacity](https://capacity.com/) - AI-powered business app builder.

## 🎨 UI Generators

Design-to-code and UI generation tools powered by AI.

- [v0.dev](https://v0.dev/) - Vercel's AI UI generator from text prompts.
- [Magic Patterns](https://www.magicpatterns.com/) - Generate React components from prompts.
- [Kombai](https://kombai.com/) - Convert Figma designs to React/HTML code.
- [Galileo AI](https://www.usegalileo.ai/) - Text-to-UI design tool.
- [Uizard](https://uizard.io/) - AI-powered UI design and prototyping.
- [Figma AI](https://www.figma.com/ai/) - Native AI features in Figma for design generation.
- [Locofy](https://www.locofy.ai/) - Figma/Adobe XD to production-ready code.

## ⌨️ Shell & CLI Assistants

AI-powered command-line and shell assistants for developers.

- [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli/) - AI command-line assistant from GitHub.
- [Warp](https://www.warp.dev/) - AI-powered terminal with natural language commands.
- [ShellGPT](https://github.com/TheR1D/shell_gpt) - Command-line AI assistant using ChatGPT.
- [AI Shell](https://github.com/BuilderIO/ai-shell) - Natural language to shell commands.
- [Fig](https://fig.io/) - Terminal autocomplete and AI assistant (now part of AWS).
- [RTK](https://github.com/rtk-ai/rtk) - CLI proxy that compresses developer tool output before sending to LLMs, reducing token consumption by 60-90%.
- [CodexBar](https://github.com/steipete/CodexBar) - macOS menu bar app that monitors token usage and rate limits across 15+ AI coding assistants.

## 📚 Documentation Tools

Automated documentation generation and maintenance using AI.

- [Mintlify](https://mintlify.com/) - AI-powered documentation builder.
- [Trelent](https://trelent.ai/) - Automated docstring generation for your code.
- [README-AI](https://github.com/eli64s/readme-ai) - Generate README files using AI.
- [DocuWriter.ai](https://www.docuwriter.ai/) - AI-powered code documentation.
- [Stenography](https://stenography.dev/) - Automatic code documentation generator.
- [Swimm](https://swimm.io/) - AI-powered documentation platform for code.

## ☁️ DevOps & Infrastructure

AI tools for deployment automation, infrastructure management, and DevOps.

- [K8sGPT](https://k8sgpt.ai/) - AI-powered Kubernetes diagnostics.
- [Kubiya](https://www.kubiya.ai/) - AI assistant for DevOps workflows.
- [AutoCloud](https://www.autocloud.io/) - Automated cloud infrastructure diagrams and documentation.
- [Pulumi AI](https://www.pulumi.com/ai/) - Natural language to infrastructure as code.
- [Firefly](https://www.firefly.ai/) - Cloud asset management with AI insights.

## 🛡️ Security & Vulnerability Detection

AI-powered security analysis, vulnerability detection, and compliance tools.

- [Snyk](https://snyk.io/) - Developer security with AI-powered fixes.
- [Snyk Code](https://snyk.io/product/snyk-code/) - AI-powered security code review.
- [GitGuardian](https://www.gitguardian.com/) - Secrets detection and remediation.
- [Semgrep](https://semgrep.dev/) - Static analysis with AI-assisted rule creation.
- [Socket](https://socket.dev/) - AI-powered supply chain security.
- [Pixee](https://pixee.ai/) - Automated security and code quality improvements.
- [CodeQL](https://codeql.github.com/) - GitHub's semantic code analysis engine.

## 🗄️ Database & API Tools

AI-powered database query generation, API development, and data tools.

- [Text2SQL.AI](https://text2sql.ai/) - Generate SQL queries from natural language.
- [AI2sql](https://www.ai2sql.io/) - SQL query builder using AI.
- [Airbook](https://www.airbook.io/) - AI-powered data analysis and SQL generation.
- [Patterns](https://www.patterns.app/) - Data pipeline building with AI assistance.
- [Supabase AI](https://supabase.com/ai) - AI SQL editor and database assistant.

## 🔌 Editor Integrations

ChatGPT and LLM integrations for various editors and IDEs.

- [ChatGPT.nvim](https://github.com/jackMort/ChatGPT.nvim) - Neovim plugin for ChatGPT.
- [gptel](https://github.com/karthink/gptel) - ChatGPT integration for Emacs.

## 🔗 Similar Lists

Other curated lists related to AI coding and development.

- [awesome-code-ai](https://github.com/sourcegraph/awesome-code-ai) - Sourcegraph's curated list of AI coding tools.
- [awesome-ai-coding-tools](https://github.com/ai-for-developers/awesome-ai-coding-tools) - Comprehensive list organized by aifordevelopers.org.
- [awesome-chatgpt](https://github.com/humanloop/awesome-chatgpt) - ChatGPT and GPT-4 resources.
- [awesome-llm](https://github.com/Hannibal046/Awesome-LLM) - Large language models and applications.
- [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) - Autonomous AI agents.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
