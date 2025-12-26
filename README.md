# Social Media Automation & AI Resume Evaluator using Make.com

This project automates **content creation and posting across multiple platforms** — and also includes an **AI-powered Resume Evaluation workflow**. The entire system is built using **Make.com + AI tools + Google Workspace + Social Media APIs**.

This project is created as part of the  
**NxtWave AI Workflows & Automation Capstone Project.**

---

##  Project Features

###  1. Google Sheets → AI Content → Social Media Posting

Whenever a **new row is added in Google Sheets**, the system:

1. Reads the content
2. Summarizes it using AI
3. Personalizes the post for each platform
4. Automatically publishes to:

✔ LinkedIn  
✔ Telegram  
✔ Facebook Pages  

No manual posting is required.

---

###  2. AI Resume Evaluation Automation

A Telegram bot receives a resume link and:

1. Extracts resume content
2. Analyzes it using AI
3. Generates a professional evaluation report
4. Emails the report to the candidate automatically

---

##  How The Main Social Media Automation Works

###  Trigger
A new row is added in **Google Sheets**

---

###  Step 1 — AI Summarization
The content is summarized or rewritten using AI.

---

###  Step 2 — Router Branching
The workflow splits into **3 branches** so each platform receives customized content.

---

##  PLATFORM AUTOMATION DETAILS

###  1. LinkedIn Automation

✔ AI rewrites the message into a **professional LinkedIn-ready post**  
✔ Includes:

• Headline  
• Summary  
• Key Learning / Outcome  

✔ Auto-publishes to LinkedIn

---

###  2. Telegram Bot Posting

✔ AI formats content into a **short & engaging post**  
✔ Delivered directly to a Telegram chat/channel  
✔ Uses a Telegram Bot API

---

###  3. Facebook Page Automation

✔ AI converts the content into a **casual friendly tone**  
✔ Automatically posts to a Facebook Page

---

### 📧 4. Email Automation — Resume Evaluation

This is a **separate workflow**

✔ Receives resume link via Telegram  
✔ Extracts text from Google Docs  
✔ AI evaluates resume  
✔ Sends detailed email report  
✔ Sent automatically using Gmail

---

##  Repository Contents

This repository contains **Make.com Blueprint JSON Files** used to build the workflows.

| File Name | Description |
|----------|-------------|
| `main-agent.json` | Main AI resume agent bot |
| `telegram-watch.json` | Telegram bot listener |
| `document-content.json` | Resume content extractor from Docs |
| `send-email.json` | Gmail automation to send resume report |
| `social-media-automation.json` | Google Sheets → AI → LinkedIn/Telegram/Facebook |

> These can be **imported directly into Make.com**.

---

## 🛠 Tools & Integrations Used

### Platforms
- Make.com
- Google Sheets
- Google Docs
- Gmail
- Telegram Bot
- LinkedIn
- Facebook Pages

### AI
- Gemini / GPT (depending on setup)

---

##  Key Outcomes

✔ Saves time  
✔ Ensures consistent posting  
✔ Uses AI to improve content  
✔ Fully automated resume feedback  
✔ No coding required  
✔ Suitable for real-world use  

---

##  Disclaimer

This project is built **for educational purposes only**  
as part of the **NxtWave AI Automation Program.**

---

##  Author

**G.Namitha**

---

