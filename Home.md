# 🌾 Welcome to TanimBuddy

**TanimBuddy** is an SMS-based AI agricultural advisory platform built to support smallholder farmers in the Philippines. It delivers real-time, location-aware, and crop-specific recommendations through basic text messaging — no smartphones, internet, or apps required.

This wiki serves as your guide to understanding, running, and contributing to the project.

---

## 🌟 What is TanimBuddy?

TanimBuddy is designed as a **digital barangay agri aide** — a virtual assistant that speaks the language of the farmer, responds instantly, and empowers rural communities with timely farming decisions.

It works entirely over SMS, enabling even farmers with the most basic mobile phones to access:

* 📆 Planting and fertilization advice
* 🌦 Weather forecasts in farmer-friendly language
* 🐛 Pest alerts based on region and crop
* 🧑‍🌾 Guidance on harvesting and field preparation
* 📲 Push notifications during critical farming windows

The system uses a backend engine called **BantayANI** (Artificial Narrow Intelligence), which powers decision logic, natural language processing, weather integration, and multilingual output.

---

## 🔧 How It Works

TanimBuddy operates in two major layers:

### 1. `tanimbuddy` (Frontend & SMS I/O)

* Built with **Next.js** and **Twilio**
* Receives SMS queries
* Sends queries to the backend engine
* Formats and returns short, clear SMS replies
* Hosts the admin dashboard for system monitoring

### 2. `bantayani` (AI & Decision Logic)

* Built with **FastAPI** (or Express/Node)
* Processes the query using OpenAI or rule-based NLP
* Fetches weather data and crop calendars
* Applies farming rules and generates advice
* Translates and shortens messages for SMS delivery

---

## 🎯 Why It Matters

Millions of Filipino farmers rely on gut instinct, outdated calendars, or inconsistent support. TanimBuddy bridges this gap with:

* **Real-time guidance** without needing the internet
* **Localized language support** for trust and clarity
* **Scalable infrastructure** to serve barangays nationwide
* **Low-cost communication** via SMS and missed call features

This platform is about **inclusion**, **resilience**, and **digital equity**.

---

## 📚 Quick Links

* 📦 [Getting Started Guide](https://github.com/your-org/tanimbuddy/wiki/Getting-Started)
* 🤝 [How to Contribute](https://github.com/your-org/tanimbuddy/wiki/Contributing)
* 🧠 [System Architecture (Coming Soon)](https://chatgpt.com/g/g-5XtVuRE8Y-prompt-engineer/c/688f2764-d370-8002-b9ee-98f4352e239b)
* 📝 [Project Roadmap (Coming Soon)](https://chatgpt.com/g/g-5XtVuRE8Y-prompt-engineer/c/688f2764-d370-8002-b9ee-98f4352e239b)
* 📄 [LICENSE](./LICENSE.md)

---

## 💡 Who Can Use TanimBuddy?

* Smallholder farmers
* Agricultural cooperatives
* Local government units (LGUs)
* NGOs and agri-tech advocates
* Educational institutions
* Research teams and developers

---

## 🛤️ Future Plans

* Integrate with national agriculture datasets (DA, PAGASA, PhilRice)
* Expand dialect support (e.g., Hiligaynon, Waray)
* Enable voice-to-text SMS input
* Add learning modules via text
* Launch open API for third-party use

---

## 🤖 Live Demo

> A pilot version is under development using Twilio trial + US number. Full functionality will be available after stable release (v1.0.0). Contact the core team for private test access.

---

## 🧑‍💻 Contributors

TanimBuddy is built by a community of engineers, farmers, data scientists, and rural tech advocates.
We welcome your contribution — in code, ideas, translations, or field testing.

[Start contributing →](https://github.com/siratimlabs/tanimbuddy/wiki/Contributing)

---

## 📫 Contact

Want to partner, integrate, or support the mission?
Reach us at **[siratimlabs@gmail.com](mailto:siratimlabs@gmail.com)** or open a discussion on GitHub.

