# 🥇 Gold & Silver Price Monitor

AI-powered automation that tracks live 
Gold & Silver prices in Indian Rupees (₹)

## 🚀 What It Does
- Fetches live Gold & Silver prices in ₹
- Tracks price change % automatically
- Detects unusual price spikes
- AI explains WHY prices moved (Groq Llama)
- Saves everything to Google Sheets

## 🛠️ Tools Used (All Free!)
- n8n (workflow automation)
- GoldAPI.io (live metal prices)
- Groq AI - Llama 3 (AI explanations)
- Open Exchange Rates (USD/INR rate)
- Google Sheets (data storage)

## ⚙️ Setup
1. Import workflow.json into n8n
2. Add your API keys:
   - YOUR_GOLDAPI_KEY → goldapi.io
   - YOUR_GROQ_KEY → console.groq.com
3. Connect Google Sheets
4. Activate workflow!

## 📊 Sample Output
| Date | Gold_INR | Silver_INR | AI_Explanation |
|------|----------|------------|----------------|
| 27/04/2026 | ₹1,43,168 | ₹2,31,265 | Gold stable today... |
