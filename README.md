# 📌 ClearTrade AI  
🛡️ Empowering Retail Investors with Safe & Transparent Investment Decisions using GenAI  

---

## 🌍 Problem Statement  
Retail investors today are overwhelmed by **misinformation, fake hype, and unverified financial tips** circulating on social media and messaging platforms.  

- Many fall prey to **pump & dump scams** or rumors.  
- There is a lack of **accessible, AI-powered tools** that can analyze risks in real time.  
- Investors often lack **financial literacy** around diversification, risk, and scams.  

This results in **financial losses, reduced trust, and hesitation in capital market participation**.  

---

## 💡 Solution: ClearTrade AI  
ClearTrade AI is a **Generative AI-powered investment protection tool** that helps retail investors:  

- Analyze their **risk appetite & portfolio**.  
- Detect **misinformation, pump & dump signals, and scammy assets** using **NLP + GenAI**.  
- Provide **explainable risk analysis** and **safe alternatives** (ETFs, index funds, diversified mutual funds).  
- Offer an **AI-powered chatbot** for interactive, personalized, and easy-to-understand investment guidance.  
- Educate users about **why certain content may be misleading**, building awareness alongside financial safety.  

👉 In short: **Your GenAI Guardian against financial misinformation and risky investments.**  

---

## 🚀 Key Features  
- **Investor Onboarding & Risk Profiling** → Personalized advisory based on profile.  
- **Portfolio Dashboard** → Snapshot of holdings, risk meter, and AI alerts.  
- **Market Sentiment Overview** → AI-powered real-time mood of the market.  
- **News & Social Media Feed Analysis** → Detects misinformation, hype, or pump & dump activity.  
- **Investment Risk Analyzer** → AI risk scores for stocks/funds with safer alternatives.  
- **AI Advisor Bot (Chat)** → GenAI-powered financial guidance in plain language.  
- **Reports & Compliance (General)** → Weekly summaries, diversification checks, and transparent reports.  

---

## 🛠️ Technology Stack  
- **Frontend:** React (dashboard + chatbot interface)  
- **Backend:** Flask (Python)  
- **Database:** SQLite (development) / PostgreSQL (production-ready)  
- **AI / ML Models:**  
  - **Google Gemini API (Generative AI)** → Used for explanations, chatbot, and misinformation analysis  
  - **OpenAI GPT models** (backup for chat + reasoning)  
  - Custom Sentiment Analysis & Risk Scoring Models  
- **Data Sources:**  
  - Alpha Vantage / Polygon.io → Market & stock data  
  - NewsAPI → News sentiment + headlines  
  - Social feeds (Twitter/X, Reddit, Telegram) → Misinformation & hype detection  
- **Security:** CORS, encryption, anonymized data handling  

---

## 📊 Impact & Alignment  
- **Investor Protection:** Detects misinformation + scams in real time.  
- **Digital Awareness:** Educates users on why content is misleading, not just fact-checks.  
- **Trust Building:** Makes investing safer for first-time and small-scale investors.  
- **Hackathon Relevance:** Demonstrates how **GenAI (Gemini + LLMs)** can fight misinformation in a high-impact domain.  

---
##📖 Project Brief
- **ClearTrade AI is a GenAI-powered prototype that combines investment safety + misinformation detection.
- **Unlike traditional portfolio trackers, it not only monitors performance but also:
- **Flags suspicious news/social hype.
- **Explains why something may be risky or misleading (via Gemini).
- **Provides safe, SEBI-friendly alternatives.
- **Offers personalized AI chat for simple and actionable guidance.

👉 With ClearTrade AI, retail investors can make informed, safe, and transparent decisions while learning how to spot misinformation themselves. 

## ⚙️ Setup Instructions  

1. **Clone the repository**  
```bash
git clone https://github.com/your-repo/clear-trade-ai.git
cd clear-trade-ai

2.Create virtual environment & install dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

3. Run the server
python src/main.py


 
