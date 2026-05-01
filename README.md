# Standly Bot 🤖

## 📌 Overview
Standly Bot is a Microsoft Teams-based automation bot designed to streamline daily standup reporting, track tasks, manage blockers, and monitor team activity using LLM-based understanding.

The bot processes natural language messages from users, extracts meaningful information such as tasks and blockers, and responds intelligently.

---

## 🚀 Features

- ✅ Standup parsing (Today, Yesterday, Blockers)
- ✅ Jira ID extraction and validation
- ✅ Automatic attendance tracking
- ✅ Blocker detection and assignment
- ✅ Smart replies using LLM (Mistral/Gemma via Ollama)
- ✅ Reminder system for pending blockers
- ✅ Escalation system (e.g., notifying team leads)
- ✅ Task status tracking (Planned, In Progress, Completed, Blocked)

---

## 🏗 Architecture

User (Microsoft Teams)
        ↓
Azure Bot Service
        ↓
Node.js Backend
        ↓
LLM (Ollama - Mistral / Gemma)
        ↓
Database (Standups, Users, Blockers)

---

## 🛠 Tech Stack

- Node.js (Backend)
- Microsoft Teams Bot Framework (Azure)
- Ollama (Local LLM Runtime)
- Mistral / Gemma (LLM Models)
- SQL Database (MySQL/PostgreSQL)

---

## 🔄 Workflow

1. User sends a message in Microsoft Teams  
2. Bot receives the message via Azure Bot Service  
3. Backend processes the message  
4. LLM analyzes and extracts:
   - Tasks
   - Blockers
   - Status
5. Data is stored in the database  
6. Bot sends response back in Teams  

---

## 💬 Example

**Input:**
Today: Working on API integration (AG-12)  
Blockers: Database connection issue  

**Output:**
- Task recorded: API integration (AG-12)  
- Blocker detected and assigned to relevant expert  

---

## 🧠 LLM Integration

The bot uses Ollama to run local LLM models such as Mistral or Gemma.

LLM is used for:
- Understanding user intent  
- Extracting structured data from free-text messages  
- Identifying blockers and task status  

**API Endpoint:**
http://localhost:11434/api/generate

---

## ⚙️ Setup (High-Level)

1. Install Ollama  
2. Start Ollama
3. Pull model
4. Configure environment variables  
5. Run backend server  

---

## ⚠️ Limitations

- Requires local LLM setup (Ollama)  
- Accuracy depends on prompt quality  
- Jira ID formatting must be correct  
- May require tuning for complex inputs  

---

## 🔮 Future Enhancements

- Improved LLM prompt engineering  
- Multi-language support  
- Analytics dashboard  
- Smarter blocker prediction  
- Integration with more tools  

---

## 🔒 Note

Due to organizational restrictions, the source code is not publicly available.  
This repository contains only documentation and system design details.

---
