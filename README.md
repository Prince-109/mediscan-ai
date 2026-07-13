<div align="center">

# 🩺 MediScan AI

**An offline-first, multimodal AI health-screening assistant for low-resource communities.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square)](LICENSE)

</div>

---

## 🎯 What It Does

MediScan AI is a **privacy-first, multimodal health-screening platform** built for communities with limited access to doctors and stable internet. A patient can describe symptoms by **photo, voice, or text** — the system classifies the issue and generates a preliminary assessment, entirely **without sending data to the cloud**.

Built as a submission to **Samsung Solve for Tomorrow**.

## ✨ Key Features

- 🖼️ **Skin condition classification** — fine-tuned EfficientNet-B3 model for visual symptom screening
- 🎙️ **Voice-based symptom intake** — Whisper transcribes spoken symptoms in multiple languages
- 🧠 **RAG-powered symptom analysis** — BioMistral-7B + LangChain + FAISS retrieve relevant medical context before generating an assessment, reducing hallucination
- 📱 **Cross-platform mobile app** — Flutter frontend designed for low-end devices and intermittent connectivity
- 🔒 **Privacy by design** — inference runs locally/offline wherever possible; no raw patient data leaves the device unnecessarily
- 🌍 **Multilingual support** — built for accessibility across non-English-speaking communities

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────────┐     ┌────────────────────┐
│ Flutter App │ ──▶ │ FastAPI       │ ──▶ │ EfficientNet-B3     │  (image → classification)
│ (Patient UI)│     │ Backend       │ ──▶ │ Whisper              │  (voice → text)
└─────────────┘     │               │ ──▶ │ BioMistral-7B        │  (RAG symptom analysis)
                     └──────────────┘     │  + LangChain + FAISS │
                                           └────────────────────┘
```

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Image Model | PyTorch, EfficientNet-B3 |
| Speech-to-Text | OpenAI Whisper |
| Symptom Reasoning | BioMistral-7B, LangChain, FAISS (RAG) |
| Mobile Frontend | Flutter |
| License | Apache 2.0 |

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/Prince-109/mediscan-ai.git
cd mediscan-ai

# Backend setup
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

# Mobile app setup
cd ../mobile
flutter pub get
flutter run
```

> Update the commands above to match your actual folder structure and entrypoint filenames.

## 📸 Screenshots / Demo

<!-- Add 2–4 screenshots or a short GIF of the app here — this is the single highest-impact addition you can make to this README. -->

## 🗺️ Roadmap

- [ ] Patient / Doctor / Admin portals (Next.js + PostgreSQL)
- [ ] JWT-based authentication
- [ ] Docker + Vercel/Render deployment
- [ ] Expanded language coverage

## 📄 License

Licensed under the [Apache License 2.0](LICENSE).

## 🙋 Author

**Prince Kumar** — [LinkedIn](https://linkedin.com/in/prince-kumar-493037195) · [GitHub](https://github.com/Prince-109)
