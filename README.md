# 🛣️ Multilingual AI Highway & FASTag Voice Agent

An AI-powered conversational voice assistant designed for **Intelligent Transportation Systems (ITS)** and **Multi-Lane Free-Flow (MLFF)** highway tolling in India (such as Delhi–Jaipur and Chennai–Delhi corridors).

Built using **ElevenLabs Conversational AI (`ElevenAgents`)** and **Sarvam AI (`Saaras` ASR + `Bulbul` TTS)** to solve real-world commuter and commercial truck driver support challenges across **Telugu, Hindi, Tamil, Marathi, and English**.

---

## 🎯 Real-World Problem Addressed
As Indian highways transition from physical toll booths to barrier-free **Multi-Lane Free-Flow (MLFF)** gantries, drivers face urgent questions while driving—ranging from blacklisted/low-balance FASTags and 72-hour E-Notice grace periods to double-deduction disputes. Traditional English-only IVR systems fail commercial drivers on the road.

## ✨ Key Capabilities
- **Multilingual & Code-Mixed Speech:** Understands and responds naturally in Telugu, Hindi, Tamil, Marathi, English, and Hinglish/Tenglish.
- **Knowledge-Grounded Retrieval (RAG):** Uses a structured NHAI & MLFF tolling Knowledge Base (`viaplus_toll_faq.txt`) to prevent hallucinations.
- **Dispute & Escalation Workflows:** Collects structured vehicle registration, toll plaza, and bank details for double-deduction disputes and provides instant **1033 NHAI emergency helpline** escalation.
- **Dual-Persona Call Routing:** Seamlessly switches between Highway Toll Support and Personal Assistant message-taking.

## 📂 Repository Structure
- `viaplus_toll_faq.txt` — Structured domain Knowledge Base covering MLFF tolling, FASTag reactivation rules, and dispute procedures.
- `system_prompt.md` — Persona, safety guardrails, and multilingual conversational instructions.
- `index.html` — Live web interface embedding the conversational voice widget (hosted via GitHub Pages).
