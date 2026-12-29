<div align="center">

# Hi, I'm Nicolas 👋

**Data & AI engineer in the making**, based in Toulouse, France.<br>
I build AI systems that run on *your* machine, not someone else's.

[![Portfolio](https://img.shields.io/badge/Portfolio-gonicolas12.github.io-ff6b47?style=flat)](https://gonicolas12.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nicolas--gouy-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nicolas-gouy/)
[![Location](https://img.shields.io/badge/📍_Toulouse,_France-grey?style=flat)](#)

</div>

---

## 🚀 Featured projects

### 🤖 [My_AI](https://github.com/gonicolas12/My_AI) · your private AI assistant, 100% local

Chat, agents, documents, images and voice, powered by [Ollama](https://ollama.com), in 12 languages. Your conversations, files and memory stay on your machine.

<a href="https://github.com/gonicolas12/My_AI"><img src="https://raw.githubusercontent.com/gonicolas12/My_AI/main/docs/images/en/chat.gif" alt="My_AI answering a question: reasoning, web search, then an answer with cited sources" width="100%"></a>

- **9 specialized agents** and a visual workflow editor, with scheduled tasks
- **Documents and images** : Word, PDF, Excel and PowerPoint generation, local image generation
- **Voice, phone and VS Code** : local voice input and output, end-to-end encrypted access from your phone, an agentic VS Code extension
- **Memory you control** : up to 10M tokens of local vector memory, which you can browse, edit and delete

[![Stars](https://img.shields.io/github/stars/gonicolas12/My_AI?style=social)](https://github.com/gonicolas12/My_AI/stargazers)
[![Release](https://img.shields.io/github/v/release/gonicolas12/My_AI?color=ff6b47)](https://github.com/gonicolas12/My_AI/releases)
[![License](https://img.shields.io/github/license/gonicolas12/My_AI)](https://github.com/gonicolas12/My_AI/blob/main/LICENSE)
&nbsp; **[Explore My_AI →](https://github.com/gonicolas12/My_AI)**

### 🖥️ [My_OS](https://github.com/gonicolas12/My_OS) · a Linux distribution with a built-in local AI

A global hotkey (`Ctrl+Alt+Space`) opens an assistant that organizes files, installs packages, tweaks settings and controls your PC in natural language, in English or French, with a confirmation for every risky action. The model runs locally (Qwen via Ollama, GPU through Vulkan); Claude can be turned on per request.

<a href="https://github.com/gonicolas12/My_OS"><img src="https://raw.githubusercontent.com/gonicolas12/My_OS/main/docs/media/en/controle.gif" alt="My_OS v1.6: the local model fills in and submits a form in Firefox, then reports back" width="100%"></a>

- **English and French** : the interface, the model's answers, confirmations and computer control all follow your language. My_OS picks your Linux language at first launch, and a 🌐 button switches it at any time.
- **Computer control** : the local model reads the screen through the accessibility tree and OCR, then acts with the mouse and keyboard. In the lab, 27 to 28 tasks out of 28 succeed, against 3 when clicking by coordinates. The screen edges glow while it works, and `Esc` stops it.
- **Secure by design** : 4 permission levels with "Deny" as the default, a daemon without root (one-off elevation through polkit) and an audit log of every action. On screen, sensitive actions (a terminal, a "Delete" or "Submit" button, even Enter in a form) are confirmed one by one, in both languages. What the model reads on screen or in files stays data, never instructions.
- **Bootable live ISO** : Arch Linux + Xfce, tested in VMs (BIOS and UEFI) in both languages, ~1,300 automated tests.

[![Stars](https://img.shields.io/github/stars/gonicolas12/My_OS?style=social)](https://github.com/gonicolas12/My_OS/stargazers)
[![Release](https://img.shields.io/github/v/release/gonicolas12/My_OS?color=ff8c00)](https://github.com/gonicolas12/My_OS/releases/latest)
[![License](https://img.shields.io/github/license/gonicolas12/My_OS)](https://github.com/gonicolas12/My_OS/blob/main/LICENSE)
&nbsp; **[Explore My_OS →](https://github.com/gonicolas12/My_OS)** · **[💿 Download the ISO →](https://github.com/gonicolas12/My_OS/releases/latest)**

---

## 🛠️ Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-4A154B?style=for-the-badge)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## 🔭 Right now

- 🤖 **[My_AI](https://github.com/gonicolas12/My_AI) v9.4.0** is out : skills, reusable know-how in the open SKILL.md format. My_AI applies one on its own when a request matches it, reads its files and runs its scripts with your approval at each run, in the chat and in VS Code
- 🖥️ **[My_OS](https://github.com/gonicolas12/My_OS) v1.15** is out : a security update of the ISO, with the packages of December 28 and the fix for a Vim flaw that ran commands hidden in an opened file. In cloud mode, you now choose the Claude model and its effort in the popup, and computer control asks before pressing buttons it could miss until now, such as an image button "Delete"
- 📊 Building **data automation pipelines** with n8n, Power Automate and Python
- 🧠 Going deeper into **AI engineering** : RAG, MCP, orchestration patterns (ReAct, Plan & Execute)

---

<div align="center">

*I believe AI should be local, private and accessible to everyone.*<br>
*If that resonates, take a look at [My_AI](https://github.com/gonicolas12/My_AI) and [My_OS](https://github.com/gonicolas12/My_OS), and leave them a ⭐*

</div>
