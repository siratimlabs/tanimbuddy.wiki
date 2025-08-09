# 🚀 Getting Started

Welcome to **TanimBuddy**, the SMS-based AI agri-advisory tool for Filipino farmers. This guide will help you set up the project locally or in the cloud, and get both the frontend (`tanimbuddy`) and backend (`bantayani`) running smoothly.

---

## 🗂️ Project Structure

TanimBuddy is organized into two separate repositories:

* [tanimbuddy](https://github.com/siratimlabs/tanimbuddy):
  Frontend & SMS layer (Next.js, Twilio)

* [bantayani](https://github.com/siratimlabs/bantayani):
  AI + rule engine backend (FastAPI or Express)

These services communicate via REST and can be hosted independently.

---

## 🧰 Prerequisites

Make sure you have the following installed:

* Node.js (v18+)
* Python 3.9+ (if using FastAPI backend)
* Git
* A Twilio account (with a US number)
* A Vercel account (for frontend deployment)
* OpenAI API key (for NLP)
* OpenWeatherMap API key (for weather data)
* Google Translate API key (for language translation)

---

## ⚙️ Environment Variables

Create a `.env` file in each repo with the following:

### tanimbuddy (`.env`):

```env
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1XXXXXXXXXX
BANTAYANI_API_URL=https://your-bantayani-url.com/query
```

### bantayani (`.env`):

```env
OPENAI_API_KEY=your_openai_key
OPENWEATHER_API_KEY=your_weather_key
GOOGLE_TRANSLATE_API_KEY=your_translate_key
```

---

## 🖥️ Local Development

### 1. Clone the repos:

```bash
git clone https://github.com/siratimlabs/tanimbuddy.git
git clone https://github.com/siratimlabs/bantayani.git
```

### 2. Install dependencies:

**Frontend:**

```bash
cd tanimbuddy
npm install
```

**Backend:**

> comming soon

### 3. Start the servers:

```bash
# In tanimbuddy
npm run dev

# In bantayani
uvicorn main:app --reload --port 8000
```

---

## ✅ Test Your Setup

1. Text your Twilio number from a verified phone.
2. The SMS should be received and processed by `tanimbuddy`.
3. It will send a request to `bantayani`, which will return an AI-generated reply.
4. You’ll get a localized SMS response.

---

## 🧪 Sandbox Testing

* Use trial mode on Twilio with verified numbers
* Mock external API calls in `bantayani` if you lack real API keys

---

## 📦 Deploy to Vercel or Railway

You can deploy `tanimbuddy` via Vercel and `bantayani` via Railway or Render.

Need help? Drop into [Issues](https://github.com/siratimlabs/tanimbuddy/issues) or ping us on email.

---

## 💡 Pro Tip

TanimBuddy works best when replies are:

* Under 160 characters
* Localized
* Based on real-time triggers

---

**You’re now ready to build the future of Filipino agriculture — one SMS at a time.** 🌾

---

## ✨ Next Step:

[Contribute to the project →](https://github.com/siratimlabs/tanimbuddy/wiki/Contributing)
