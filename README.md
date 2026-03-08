<div align="center">

# 🎙️ JTBD Interviewer

### AI That Runs Your User Interviews

**Simulates live user personas, dynamically adjusts follow-ups, synthesizes JTBD statements.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.31+-red.svg)](https://streamlit.io)
[![LLM](https://img.shields.io/badge/LLM-Powered-purple.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Simulates live user personas, dynamically adjusts follow-ups, synthesizes JTBD statements.**

You define the product and user. It simulates a live user persona, dynamically adjusts follow-up questions based on answers, and after the session synthesizes a JTBD statement with an opportunity score.

Designed for PMs who need discovery velocity without always having 18 participants available.

Traditional user research gives you signal but takes weeks. JTBD Interviewer gives you a structured first pass in 15 minutes — not to replace real users, but to sharpen your questions before you talk to them.

The AI persona remembers context, adds emotional sub-text, and deliberately introduces friction points that a real user would — the kind of responses that reveal jobs your feature spec never considered.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎭 **Dynamic Persona Simulation** | AI plays a realistic user with consistent backstory and motivations |
| 🗣️ **Adaptive Follow-ups** | Questions adjust based on previous answers — no scripted flow |
| 📊 **JTBD Synthesis** | Auto-generates job statement with opportunity score after session |
| 🎯 **Opportunity Scoring** | Quantifies unmet need strength on a 1-10 scale |
| 🎮 **Demo Mode** | Works without API keys — realistic interview simulation |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/jtbd-interviewer.git
cd jtbd-interviewer
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Define your product context and target user profile**
2. **The AI generates a persona with backstory and hidden motivations**
3. **Conduct a 10-turn structured interview**
4. **AI adjusts follow-ups dynamically based on your questions**
5. **Get a synthesized JTBD statement with opportunity score**

---

## 📁 Project Structure

```
jtbd-interviewer/
├── app.py                          # Streamlit entry point
├── src/
│   ├── core/
│   │   ├── persona_engine.py      # Dynamic persona generation and simulation
│   │   └── interview.py           # Interview flow management and JTBD synthesis
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

Persona Simulation · LLM Orchestration · RAG · Streamlit

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
