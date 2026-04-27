# 🌩️ Weather Alert Agent

**Intelligent Automation System using n8n**

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-orange?style=for-the-badge)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-OAuth2-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-Webhook-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![Airtable](https://img.shields.io/badge/Airtable-Audit_Log-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)

---

## 📋 Description

The **Weather Alert Agent** is a fully autonomous weather monitoring and multi-channel alert system built on **n8n workflow automation**. It polls the OpenWeatherMap API every 30 minutes, feeds real-time weather data to an **OpenAI GPT-4o-mini AI Agent** for severity classification, and routes alerts through **Gmail**, **Telegram**, and **Slack** based on severity level. Every check is logged to **Airtable** for audit and analysis.

### Key Features

- ⏰ **Automated Polling** — Schedule Trigger checks weather every 30 minutes
- 🤖 **AI-Powered Analysis** — GPT-4o-mini classifies severity (INFO / WARNING / CRITICAL)
- 📧 **Multi-Channel Alerts** — Gmail, Telegram, and Slack notifications
- 🔀 **Smart Routing** — Switch node routes alerts based on severity level
- 📊 **Audit Logging** — Every check logged to Airtable with full metadata
- 🔧 **Zero-Code Logic** — Entire pipeline runs as an n8n workflow

---

## 🏗️ Workflow Architecture

```
┌──────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   Schedule   │───▶│  HTTP Request    │───▶│  Set Node          │
│   Trigger    │    │  (OWM API)       │    │  (Extract Params)  │
│  (30 min)    │    │                  │    │                    │
└──────────────┘    └──────────────────┘    └─────────┬──────────┘
                                                      │
                                                      ▼
┌──────────────┐    ┌──────────────────┐    ┌────────────────────┐
│  Switch      │◀───│  Code Node       │◀───│  AI Agent          │
│  (Route by   │    │  (Parse AI       │    │  (GPT-4o-mini)     │
│   Severity)  │    │   Response)      │    │                    │
└──────┬───────┘    └──────────────────┘    └────────────────────┘
       │
       ├── CRITICAL ──▶ Gmail + Telegram + Slack + Airtable
       │
       ├── WARNING  ──▶ Gmail + Telegram + Airtable
       │
       └── INFO     ──▶ Airtable (silent log only)
```

---

## 📦 Prerequisites

| Requirement | Details |
|---|---|
| **n8n** | Self-hosted (Docker or npm). v1.30+ recommended |
| **Node.js** | v18+ (if running n8n via npm) |
| **OpenWeatherMap** | Free account → API key |
| **OpenAI** | API key with GPT-4o-mini access |
| **Gmail** | Google account with OAuth2 configured in n8n |
| **Telegram** | Bot created via @BotFather |
| **Slack** | Workspace with Incoming Webhooks enabled |
| **Airtable** | Free account with a base and "WeatherAlerts" table |

---

## 🚀 Step-by-Step Setup

### 1. Install n8n

**Option A — Docker (Recommended):**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  --env-file .env \
  docker.n8n.io/n8nio/n8n
```

**Option B — npm:**
```bash
npm install -g n8n
n8n start
```

Then open **http://localhost:5678** in your browser.

### 2. Configure Environment Variables

```bash
cp .env.example .env
# Edit .env with your actual API keys and credentials
```

If using Docker, pass the env file with `--env-file .env`.
If using npm, export each variable or use a tool like `dotenv`.

### 3. Set Up Airtable

Create a table named **`WeatherAlerts`** with these columns:

| Column Name | Field Type |
|---|---|
| City | Single line text |
| Timestamp | Single line text |
| Temperature | Number |
| Humidity | Number |
| Wind Speed | Number |
| Description | Single line text |
| Severity | Single select (INFO, WARNING, CRITICAL) |
| Alert Message | Long text |
| Channels | Single line text |

### 4. Import the Workflow

1. Open n8n at `http://localhost:5678`
2. Click **"Add workflow"** → **"Import from File"**
3. Select `workflow/weather_alert_agent.json`
4. The full workflow canvas will appear with all nodes connected

### 5. Configure Credentials in n8n

In the n8n UI, go to **Settings → Credentials** and create:

| Credential | Type | Details |
|---|---|---|
| OpenAI API Key | OpenAI | Paste your `OPENAI_API_KEY` |
| Gmail OAuth2 | Gmail | Follow n8n's Google OAuth2 setup flow |
| Telegram Bot API | Telegram | Paste your `TELEGRAM_BOT_TOKEN` |
| Airtable PAT | Airtable | Paste your `AIRTABLE_API_KEY` |

### 6. Activate the Workflow

1. Click the **toggle switch** in the top-right of the workflow editor
2. The workflow is now **active** and will trigger every 30 minutes
3. Click **"Execute Workflow"** to run a manual test immediately

---

## 🧪 Testing Each Severity Level

### Test CRITICAL Alert
Temporarily modify the **Set node** to inject test data:
```json
{
  "city": "TestCity",
  "temp": 45,
  "humidity": 30,
  "wind": 25,
  "description": "thunderstorm with heavy rain",
  "timestamp": "2025-07-15T12:00:00Z"
}
```
Expected: Gmail + Telegram + Slack fire, Airtable logs "CRITICAL".

### Test WARNING Alert
```json
{
  "city": "TestCity",
  "temp": 3,
  "humidity": 90,
  "wind": 12,
  "description": "heavy intensity rain",
  "timestamp": "2025-07-15T12:00:00Z"
}
```
Expected: Gmail + Telegram fire, Airtable logs "WARNING".

### Test INFO Alert
```json
{
  "city": "TestCity",
  "temp": 22,
  "humidity": 55,
  "wind": 4,
  "description": "clear sky",
  "timestamp": "2025-07-15T12:00:00Z"
}
```
Expected: No notifications, Airtable logs "INFO".

---

## 🔧 Troubleshooting

### 1. HTTP Request Node Returns 401 Unauthorized
**Cause:** Invalid or expired OpenWeatherMap API key.
**Fix:**
- Verify your `OWM_API_KEY` is correct in the `.env` file
- New OWM keys take up to 2 hours to activate
- Test the key directly: `curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_KEY&units=metric"`

### 2. AI Agent Returns Unparseable Response
**Cause:** The GPT model occasionally wraps JSON in markdown code blocks.
**Fix:**
- The Code node already handles this with a regex: `raw.match(/\{[\s\S]*\}/)`
- If errors persist, check the n8n execution log for the raw AI output
- Ensure the system prompt ends with "no extra text" instruction
- Lower the temperature to `0.0` in the OpenAI Chat Model node

### 3. Telegram Bot Doesn't Send Messages
**Cause:** Bot hasn't been started or chat ID is wrong.
**Fix:**
- Send `/start` to your bot on Telegram first
- Get your chat ID by visiting: `https://api.telegram.org/bot<TOKEN>/getUpdates`
- Ensure the chat ID is a number (not a string) in your env vars
- For group chats, the chat ID is negative (e.g., `-123456789`)

---

## 📁 Project Structure

```
weather/
├── README.md                              # This file
├── .env.example                           # Environment variable template
├── .gitignore                             # Git ignore rules
├── workflow/
│   └── weather_alert_agent.json           # n8n importable workflow
└── docs/
    └── internship_report.md               # Full internship report
```

---

## 📜 License

This project was developed as part of the **Genz Education Wing Virtual Internship** (June–October 2025) in the domain of Artificial Intelligence & Machine Learning.

---

## 👤 Author

**Gantlana Vaneeth Reddy**
Genz Education Wing — AI/ML Virtual Internship
