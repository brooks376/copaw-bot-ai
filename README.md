# 🐾 CoPaw — Personal AI Assistant Workstation

**CoPaw** is an open-source, high-performance **Personal AI Assistant Workstation** built on top of **AgentScope**, **AgentScope Runtime**, and **ReMe**. It enables developers and users to deploy, customize, and manage intelligent assistants with multi-channel access, persistent memory, and workflow automation — locally or in the cloud. ([copaw.agentscope.io][1])

> 🧠 **Works for you, grows with you** — simple install, flexible deployment, multi-endpoint support, and extensible skills.

---

## 🚀 Features

* 🛠 **Local & Cloud Deployment**
  Install with minimal setup and run CoPaw locally or in cloud environments. 
* 🌐 **Multi-Channel Reach**
  Connect your Assistant to apps like DingTalk, Feishu, QQ, or other channels via configurable integrations. 
* 🧩 **Extensible Skills & Workflow**
  Built-in support for custom skills allows expanding CoPaw’s capabilities. 
* 🧠 **Persistent Memory Support**
  Powered by ReMe, CoPaw maintains long-term memory to improve assistant continuity and personalization. 
* 🔧 **Web Console Management**
  Administer agents, channels, skills, models, and more through a browser-based UI (default port `8088`). 

---

## 📦 Quick Start

### Prerequisites

* Docker (optional but recommended)
* Node.js & Python (if running from source)
* Model provider API keys for LLM integration

---

### 🧪 Running Locally

1. **Clone the repo**

   ```bash
   git clone https://github.com/yourorg/copaw.git
   cd copaw
   ```

2. **Install dependencies**

   ```bash
   # Example (adjust per language/runtime)
   pip install -r requirements.txt
   npm install
   ```

3. **Start CoPaw**

   ```bash
   # Starts the server + console
   npm start
   ```

4. **Open console**
   Visit: `http://127.0.0.1:8088/` to configure your Assistant. 
---

## 📌 Configuration

CoPaw uses a console and config files to:

* Set **LLM model** providers and API keys
* Define **channels** for chat access
* Enable or disable specific **skills**
* Configure **memory** and workflows

Example config snippet:

```yaml
model:
  provider: openai
  api_key: $OPENAI_API_KEY
channels:
  - dingding
  - qq
skills:
  - task_management
  - knowledge_base
```

*(Adjust according to your deployment and channel needs.)*

---

## 📚 Documentation

For detailed setup, CLI options, and advanced guides, see the **Docs**:
🔗 [https://copaw.bot/docs/](https://copaw.bot/)

---

## 🧠 Architecture Overview

CoPaw layers on top of the core AgentScope ecosystem:

* **AgentScope** — base multi-agent framework and orchestration engine. 
* **AgentScope Runtime** — runtime infrastructure and sandboxing for agent execution. 
* **ReMe** — memory management toolkit for persistent and context-aware AI. ([GitHub][8])

Together, these provide robust and scalable AI agent experiences.

---

## 🤝 Contributing

We welcome contributions! Please follow the **CONTRIBUTING.md** guidelines for code, docs, and issue workflows.

---

## 📜 License

This project is released under the **Apache-2.0 License**.

---

## 🙌 Acknowledgments

* Built with ❤️ atop **AgentScope** and its ecosystem of agent tools. 
* Inspired by open-source personal assistant platforms and AI agent frameworks.

---

## Copaw vs Maxclaw overview

| Aspect          | CoPaw (Alibaba Cloud)                                                                                 | [MaxClaw (MiniMax) ](https://maxclaw.ai/)                                                                                    |
| --------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Provider        | Alibaba Cloud.                                                                                   | MiniMax.                                                                              |
| Core idea       | General AI agent platform usable on both client and cloud.​                                       | Commercial bundle of OpenClaw agent system + M2.5 model + hosting.                        |
| Ecosystem focus | Integrates with DingTalk, Feishu, QQ; part of Alibaba Cloud’s broader MaaS push.​                 | Built around the OpenClaw ecosystem; aims to grow skills via open‑source contributions.  |
| Deployment      | Client and cloud deployment, oriented to enterprise collaboration environments.                 | Managed hosting across major chat apps for easy deployment of agents.                   |
| Strategy        | “Open‑source + ecological integration,” positioning Alibaba Cloud as base computing/AI provider.​ | Productized, vertically integrated agent solution (framework + model + hosting).           |
| Target users    | Enterprises already on Alibaba Cloud, especially in China’s MaaS market.                         | Developers/companies wanting an OpenClaw‑based, hosted agent solution with MiniMax models.​ |

---

## CoPaw vs OpenClaw overview
| Dimension       | CoPaw                                                                                                                                                              | [OpenClaw](https://openclaw.ai/)                                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Origin          | Alibaba AI division; open‑sourced Feb 2026.                                                                                                         | Independent OSS personal assistant project (formerly Clawdbot/Moltbot).                                                             |
| Main role       | Personal agent workstation for multi‑agent “agentic apps.”marktechpost​                                                                                            | Always‑running personal AI assistant daemon for your chat apps.                                                                        |
| Tech stack      | Python, built on AgentScope and AgentScope Runtime.                                                                                                      | TypeScript/Node.js single gateway process.                                                                                             |
| Agent model     | Multi‑agent collaboration and orchestration first‑class.                                                                                             | Primarily a single orchestrator runtime with multi‑agent routing patterns via sessions and config.milvus​                                      |
| Memory          | ReMe module for long‑term, hybrid local/cloud memory across sessions.​                                                                                 | Built‑in persistent memory in the gateway process; session‑aware queues and logs.milvus​                                                       |
| Models          | Strong for local models (Ollama, llama.cpp), plus Alibaba DashScope/ModelScope and Qianwen series; aims at low deployment threshold for local or cloud. | Model‑agnostic; routes to multiple LLM providers configured in openclaw.json, with failover and fallback chains.milvus​                        |
| Channels        | DingTalk, Feishu (Lark), QQ, Discord, iMessage, others via “all‑domain multi‑channel access.”                                                        | WhatsApp, Telegram, Discord, iMessage, plus more via extension packages.                                                              |
| Skills / tools  | HTTP Agent interface + pluggable Skills; compatible with MCP servers and can use ClawHub skills.                                                         | First‑class tools (browser, canvas, cron, nodes, etc.); skills configured via gateway with one process wrapping tools and model calls.|
| Deployment      | One‑click local install (Windows/macOS/Linux), plus one‑click cloud deployment via Alibaba Cloud Nest and related services.                        | Run openclaw gateway on your machine or VPS; always‑on daemon that calls out to LLM APIs.milvus​                                               |
| Ecosystem focus | Alibaba Cloud, AgentScope, ReMe, Chinese enterprise chat ecosystem.news.                                                                                 | Node.js, multi‑provider LLM routing, broad global messaging app support.                                                               |
| Best fit        | Python users, multi‑agent workflows, heavy local‑model use, Alibaba Cloud environments.                                                                   | JS/TS users, chat‑first workflows, model‑agnostic routing, self‑hosted assistant that “lives” in messaging apps.                       |




