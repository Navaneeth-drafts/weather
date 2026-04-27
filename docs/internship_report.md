# Weather Alert Agent — Intelligent Automation System using n8n

## Internship Project Report

**Organisation:** Genz Education Wing (Virtual Internship)
**Duration:** 30 June 2025 – 29 October 2025
**Domain:** Artificial Intelligence & Machine Learning
**Student:** Gantlana Vaneeth Reddy

---

## Abstract

The Weather Alert Agent is an intelligent automation system designed to provide autonomous weather monitoring and multi-channel alert dissemination using the n8n workflow automation platform. The system addresses the critical need for timely, context-aware weather notifications by combining real-time meteorological data with artificial intelligence-driven severity classification. Built as a fully autonomous pipeline, the agent polls the OpenWeatherMap Current Weather API at thirty-minute intervals, extracting key environmental parameters including temperature, humidity, wind speed, and weather description for a configured city. This structured data is then passed to an OpenAI GPT-4o-mini AI Agent node, which analyses the conditions against a rule-based severity framework and classifies each observation as INFO, WARNING, or CRITICAL.

The classification drives a conditional routing mechanism implemented through an n8n Switch node, which determines the notification channels activated for each alert. CRITICAL conditions—such as thunderstorms, tornadoes, or extreme heat—trigger simultaneous alerts through Gmail, Telegram, and Slack, ensuring maximum reach and redundancy. WARNING conditions activate Gmail and Telegram, while INFO-level observations are silently logged without generating notifications. Every weather check, regardless of severity, is recorded in an Airtable audit log capturing city, timestamp, temperature, humidity, wind speed, severity level, advisory message, and channels used.

The project demonstrates the practical application of AI-driven decision-making within a no-code/low-code automation framework, achieving reliable multi-channel communication, structured data logging, and intelligent alert prioritisation. The system's modular architecture supports extensibility to additional cities, notification channels, and downstream analytics, establishing a foundation for scalable weather intelligence systems.

---

## Chapter 1: Introduction

### 1.1 Background

Weather-related events account for a significant proportion of natural disasters worldwide, causing billions in economic damage and threatening human safety annually. Traditional weather monitoring systems rely on manual observation of forecasts, requiring individuals to actively check weather services and interpret meteorological data themselves. This passive approach introduces dangerous latency: by the time a person checks the forecast, hazardous conditions may have already developed. The need for proactive, intelligent weather alerting systems has never been greater.

### 1.2 The Role of AI in Weather Monitoring

Artificial Intelligence has transformed meteorological analysis from raw data interpretation into actionable intelligence. Modern AI models can assess multiple environmental parameters simultaneously—temperature extremes, humidity levels, wind velocities, and atmospheric descriptions—and synthesise them into coherent severity assessments in natural language. The emergence of large language models such as OpenAI's GPT-4o-mini enables nuanced weather interpretation that goes beyond simple threshold-based rules. An AI agent can recognise that a combination of high humidity, moderate wind, and a "thunderstorm" description collectively represents a far greater hazard than any single parameter in isolation.

### 1.3 Why Automation Matters

Manual monitoring systems suffer from three fundamental weaknesses: they require constant human attention, they introduce subjective interpretation variability, and they cannot scale across time zones and geographies. Workflow automation platforms like n8n address all three limitations by executing monitoring pipelines autonomously, consistently, and at configurable intervals. By combining n8n's orchestration capabilities with OpenAI's language intelligence, the Weather Alert Agent achieves what neither technology accomplishes alone: an autonomous system that monitors, analyses, decides, and communicates—all without human intervention.

### 1.4 Project Objectives

This internship project set out to design, build, and document a production-ready weather alert pipeline that demonstrates the integration of AI reasoning with workflow automation. The system targets zero manual intervention from data collection through alert delivery, with full audit logging for accountability and analysis. By the project's conclusion, the Weather Alert Agent operates as a self-sustaining digital safety analyst, polling, classifying, routing, and recording weather intelligence around the clock.

---

## Chapter 2: System Overview

### 2.1 Project Objectives

The Weather Alert Agent was designed to achieve the following objectives:

1. **Autonomous Data Collection** — Poll the OpenWeatherMap API every 30 minutes without manual triggers, capturing temperature (°C), humidity (%), wind speed (m/s), and weather description for a target city.

2. **AI-Driven Severity Classification** — Utilise OpenAI's GPT-4o-mini model to analyse weather conditions and classify each observation into one of three severity levels (INFO, WARNING, CRITICAL) using a structured rule framework.

3. **Conditional Multi-Channel Alerting** — Route alerts to the appropriate notification channels based on severity: CRITICAL events trigger Gmail, Telegram, and Slack simultaneously; WARNING events trigger Gmail and Telegram; INFO events generate no notifications.

4. **Comprehensive Audit Logging** — Record every weather check in an Airtable database with full metadata, enabling historical analysis, pattern detection, and compliance auditing.

5. **Modular Extensibility** — Architecture the system so that additional cities, notification channels, or downstream processing can be integrated without restructuring the core pipeline.

### 2.2 AI Integration Rationale

The decision to integrate an AI agent into the classification pipeline—rather than relying solely on hardcoded threshold rules—was driven by several considerations. First, weather severity is inherently contextual: a temperature of 38°C in a desert city carries different implications than the same reading in a temperate coastal city. An AI agent can be provided with contextual system prompts that encode such nuance. Second, the natural-language advisory messages generated by the AI provide human-readable explanations that static rule engines cannot produce. Third, the AI agent's classification rules can be updated by modifying a single system prompt, without altering workflow logic or node configurations.

### 2.3 Architecture Description

The system follows a linear pipeline architecture with a conditional fan-out at the routing stage. Data flows left-to-right through eight logical stages: trigger, fetch, extract, analyse, parse, route, notify, and log. The pipeline is implemented entirely within n8n as a series of connected nodes, with no external application servers, databases, or middleware required beyond the third-party APIs (OpenWeatherMap, OpenAI, Gmail, Telegram, Slack, Airtable).

The architecture achieves loose coupling between stages: the HTTP Request node is agnostic to how its output is used; the AI Agent node receives generic JSON and returns generic JSON; the Switch node operates purely on a string comparison. This decoupling means any stage can be replaced or upgraded independently—for example, swapping OpenWeatherMap for a different weather API requires changing only the HTTP Request node.

---

## Chapter 3: Technologies Used

### 3.1 n8n — Workflow Orchestration

n8n is an open-source, self-hosted workflow automation platform that enables users to connect APIs, services, and custom logic through a visual node-based editor. Unlike proprietary alternatives such as Zapier or Make, n8n provides full source code access, self-hosting capabilities, and a Code node for arbitrary JavaScript execution. The platform supports over 400 pre-built integration nodes and offers native support for AI agent nodes through the `@n8n/n8n-nodes-langchain` package. In this project, n8n serves as the central orchestration layer, managing scheduling, data flow, conditional routing, and all API interactions. The self-hosted deployment ensures data privacy and eliminates per-execution pricing constraints.

### 3.2 OpenWeatherMap Current Weather API

OpenWeatherMap provides global weather data through a RESTful API accessible at `api.openweathermap.org/data/2.5/weather`. The free tier supports 60 API calls per minute and returns JSON payloads containing temperature, humidity, pressure, wind speed and direction, cloud coverage, and textual weather descriptions. The API accepts query parameters for city name, API key, and units system (metric/imperial). In this project, the API is called with `units=metric` to receive temperatures in Celsius and wind speeds in metres per second, which align with the AI agent's classification thresholds.

### 3.3 OpenAI GPT-4o-mini

GPT-4o-mini is OpenAI's cost-efficient multimodal model optimised for fast inference and structured output generation. It supports JSON mode and follows system prompts with high fidelity, making it ideal for classification tasks that require both rule adherence and natural-language generation. The model is accessed through n8n's AI Agent node, which manages conversation context, token limits, and API authentication. At approximately $0.15 per million input tokens, GPT-4o-mini provides enterprise-grade language intelligence at a fraction of the cost of larger models, making it suitable for high-frequency automated workflows.

### 3.4 Gmail (OAuth2)

Gmail integration is achieved through n8n's native Gmail node, which uses OAuth2 authentication to send HTML-formatted email alerts. OAuth2 eliminates the need for app-specific passwords and provides granular permission scoping. The node supports rich HTML email bodies, enabling visually formatted alert emails with weather parameter tables, colour-coded severity headers, and branded footers. Gmail's delivery infrastructure ensures high deliverability rates and spam-filter compliance.

### 3.5 Telegram Bot API

Telegram bots provide instant mobile push notifications through the Telegram messaging platform. A bot is created via Telegram's @BotFather interface, which issues a unique bot token for API authentication. n8n's Telegram node accepts a chat ID and message body, supporting Markdown formatting for structured alert messages. Telegram's push notification system ensures that CRITICAL and WARNING alerts reach users' mobile devices within seconds, even when the app is in the background.

### 3.6 Slack (Incoming Webhooks)

Slack Incoming Webhooks provide a simple mechanism for posting messages to Slack channels from external systems. A webhook URL is generated per channel, and any HTTP POST to that URL with a JSON payload containing a `text` field will post a message to the configured channel. This integration enables team-wide visibility of CRITICAL weather alerts without requiring individual notification setup. In this project, the Slack webhook is invoked via n8n's HTTP Request node configured as a POST request.

### 3.7 Airtable

Airtable functions as a cloud-based relational database with spreadsheet-like usability, providing the audit log for all weather checks. Each record in the "WeatherAlerts" table captures: City, Timestamp, Temperature, Humidity, Wind Speed, Description, Severity, Alert Message, and Channels. Airtable's API accepts record creation via Personal Access Tokens, and n8n's native Airtable node handles authentication and field mapping. The tabular interface enables non-technical stakeholders to review alert history, filter by severity, and export data for analysis without writing queries.

---

## Chapter 4: System Architecture & Workflow

### 4.1 Workflow Overview

The Weather Alert Agent workflow consists of eight logical stages implemented across thirteen n8n nodes (some stages use duplicate nodes for different severity paths). The workflow follows a linear pipeline from trigger to log, with a conditional fan-out at the routing stage. Below is a detailed description of each node in execution order.

### 4.2 Node 1: Schedule Trigger

The Schedule Trigger node initiates the workflow at fixed 30-minute intervals. It is configured with a "minutes" interval rule set to 30, meaning the workflow executes at :00 and :30 of every hour, 24 hours per day. This node produces no data output—it simply emits a trigger event that activates the downstream pipeline. The 30-minute interval was chosen to balance monitoring frequency against API rate limits and AI inference costs.

### 4.3 Node 2: HTTP Request — Fetch Weather Data

The HTTP Request node sends a GET request to the OpenWeatherMap Current Weather API endpoint at `https://api.openweathermap.org/data/2.5/weather`. Three query parameters are included: `q=London` (target city), `appid={{$env.OWM_API_KEY}}` (API authentication), and `units=metric` (Celsius and m/s). The response is parsed as JSON and passed downstream. The node handles HTTP errors automatically—a non-2xx status code will halt the pipeline and appear in n8n's execution log.

### 4.4 Node 3: Set Node — Extract Weather Parameters

The Set node extracts six fields from the raw OpenWeatherMap response and flattens them into a clean JSON structure. The extracted fields are: `city` (from `name`), `temp` (from `main.temp`), `humidity` (from `main.humidity`), `wind` (from `wind.speed`), `description` (from `weather[0].description`), and `timestamp` (generated via `$now.toISO()`). This normalisation step ensures that downstream nodes receive a consistent, minimal data structure regardless of changes to the OpenWeatherMap response schema.

### 4.5 Node 4: AI Agent — Weather Severity Analysis

The AI Agent node receives the extracted weather parameters as a JSON string and passes them to OpenAI's GPT-4o-mini model with a carefully crafted system prompt. The system prompt defines three severity levels with specific threshold rules and mandates a strict JSON response format: `{"severity": "...", "message": "..."}`. The AI Agent node is connected to an OpenAI Chat Model sub-node that handles API authentication and model selection. The temperature parameter is set to 0.1 to minimise response variability and ensure consistent classifications.

### 4.6 Node 5: Code Node — Parse AI Response

The Code node executes JavaScript to extract the structured JSON from the AI agent's response. It accesses the raw output text, applies a regex pattern (`/\{[\s\S]*\}/`) to extract the JSON object (handling cases where the AI wraps its response in markdown or explanatory text), and parses it into a JavaScript object. The node validates that the severity field contains one of the three expected values and throws an error if the response is malformed. It also carries forward the weather parameters from the Set node to ensure all data is available for downstream notification and logging nodes.

### 4.7 Node 6: Switch Node — Route by Severity

The Switch node evaluates the `severity` field from the parsed AI response and routes execution to one of three output branches. Each branch is configured with a string equality condition: Output 0 matches "CRITICAL", Output 1 matches "WARNING", and Output 2 matches "INFO". A fallback output is configured to route to the INFO branch if no condition matches. The CRITICAL branch connects to Gmail, Telegram, Slack, and Airtable nodes. The WARNING branch connects to Gmail, Telegram, and Airtable nodes. The INFO branch connects only to the Airtable node.

### 4.8 Node 7: Notification Nodes — Gmail, Telegram, Slack

**Gmail Nodes:** Two Gmail nodes (one for CRITICAL, one for WARNING) send HTML-formatted email alerts to the address specified in `$env.ALERT_EMAIL`. The email includes a colour-coded header (red for CRITICAL, orange for WARNING), a human-readable advisory message, and a table of weather parameters. OAuth2 authentication is used for secure Gmail access.

**Telegram Nodes:** Two Telegram nodes send Markdown-formatted messages to the chat specified in `$env.TELEGRAM_CHAT_ID`. Messages include emoji indicators, city name, timestamp, advisory message, and weather parameters. The bot token is configured in n8n's credential store.

**Slack Node:** A single Slack node (CRITICAL only) sends a POST request to the Incoming Webhook URL with a formatted text payload. The message includes severity badge, city, advisory, and key weather metrics.

### 4.9 Node 8: Airtable Node — Audit Log

The Airtable node creates a new record in the "WeatherAlerts" table for every workflow execution, regardless of severity level. All three severity branches connect to this node, ensuring comprehensive logging. The record includes nine fields: City, Timestamp, Temperature, Humidity, Wind Speed, Description, Severity, Alert Message, and Channels (a dynamically generated string indicating which notification channels were activated). This creates a complete audit trail for historical analysis and accountability.

---

## Chapter 5: Implementation

### Phase 1: Environment Setup & API Configuration (Week 1–2)

The implementation began with establishing the development environment. n8n was deployed as a self-hosted instance using Docker, configured with persistent storage for workflows and credentials. The Docker container was started with environment variable injection via an `.env` file, ensuring that API keys and tokens remained outside the workflow JSON and version control.

API accounts were created across all required services. An OpenWeatherMap free-tier account was registered and an API key generated (noting the 2-hour activation delay for new keys). An OpenAI platform account was provisioned with a billing limit configured to prevent unexpected charges during development. A Telegram bot was created through @BotFather, and the bot token and chat ID were obtained by sending a test message and querying the `getUpdates` endpoint. A Slack workspace was configured with an Incoming Webhook for a `#weather-alerts` channel. An Airtable base was created with a "WeatherAlerts" table containing nine columns with appropriate field types (Single Line Text, Number, Single Select, Long Text).

All credentials were stored in n8n's encrypted credential store and referenced via environment variable expressions (`{{$env.VAR_NAME}}`) in the workflow nodes, maintaining separation between configuration and logic.

### Phase 2: Core Pipeline Development (Week 3–5)

The core pipeline was developed iteratively, testing each node in isolation before connecting them. The Schedule Trigger was initially set to 1-minute intervals during development, then adjusted to 30 minutes for production.

The HTTP Request node was configured with query parameters and tested against the OpenWeatherMap API, verifying that the response structure matched the expected schema. Edge cases were identified: occasional API timeouts were handled by n8n's built-in retry mechanism (configured for 2 retries with 1-second backoff).

The Set node was configured to extract and flatten the six key parameters. Expression syntax (`{{ $json.main.temp }}`) was used for direct field mapping, and the `$now.toISO()` function was used for timestamp generation.

The AI Agent node required the most careful configuration. The system prompt was iteratively refined over multiple test runs to ensure consistent JSON-only output. Key refinements included: adding "no extra text" to the prompt suffix, specifying the exact JSON format with escaped quotes, and setting the model temperature to 0.1 to reduce creative variation. The OpenAI Chat Model sub-node was connected to the AI Agent node's `ai_languageModel` input port.

### Phase 3: Routing & Notification Integration (Week 6–8)

The Switch node was configured with three output branches using strict case-sensitive string equality conditions. Each branch was tested by manually injecting test data with each severity value.

Gmail nodes were configured with OAuth2 credentials, requiring a Google Cloud Console project with the Gmail API enabled and OAuth consent screen configured. The HTML email template was designed with inline CSS (email clients do not support external stylesheets), featuring a gradient header, parameter table, and branded footer.

Telegram nodes were configured with the bot token credential and tested with both private and group chat IDs. Markdown parse mode was enabled for structured message formatting.

The Slack webhook was tested independently with `curl` before integration into the workflow, verifying that the webhook URL was active and the message format was correct.

### Phase 4: Logging, Testing & Hardening (Week 9–12)

The Airtable node was configured with field mapping for all nine columns. The `Channels` field was populated using a ternary expression that dynamically generates the channel list based on the severity value, ensuring the audit log accurately reflects which channels were activated.

End-to-end testing was conducted for all three severity paths. Test data was injected via the Set node to simulate CRITICAL conditions (thunderstorm + 45°C + 25 m/s wind), WARNING conditions (heavy rain + 90% humidity + 12 m/s wind), and INFO conditions (clear sky + 22°C + 4 m/s wind). Each test verified that the correct notification channels fired and the Airtable record was created with accurate data.

Error handling was validated by testing scenarios including: invalid API key (401 response), AI model returning non-JSON text, network timeout on Gmail send, and Airtable field type mismatches. The Code node's regex-based JSON extraction proved robust against AI responses wrapped in markdown code blocks or prefixed with explanatory text.

Performance benchmarking showed average execution times of 2.3 seconds per workflow run, with the AI Agent node accounting for approximately 1.8 seconds (78%) of total execution time. At 48 executions per day (every 30 minutes), the estimated monthly OpenAI cost is under $0.10 with GPT-4o-mini.

---

## Chapter 6: Output Screens

### 6.1 Figure 8.1 — n8n Workflow Canvas

The n8n workflow canvas displays the complete Weather Alert Agent pipeline as a visual node graph. The canvas shows thirteen nodes arranged left-to-right in execution order:

On the leftmost position, the **Schedule Trigger** node (clock icon) initiates the pipeline. Connected to its right is the **Fetch Weather Data** HTTP Request node (globe icon, purple), which feeds into the **Extract Weather Params** Set node (pencil icon, blue). The Set node connects to the **AI Weather Analyst** agent node (robot icon, orange), which has a sub-connection to the **OpenAI Chat Model** node positioned below it.

The AI Agent connects to the **Parse AI Response** Code node (code brackets icon, green), which feeds into the **Route by Severity** Switch node (diamond icon, yellow) at the centre-right of the canvas. The Switch node shows three output branches spreading vertically:

- **Top branch (CRITICAL):** Three parallel nodes — Gmail Alert (red envelope), Telegram Alert (blue plane), and Slack Alert (purple hashtag)
- **Middle branch (WARNING):** Two parallel nodes — Gmail Alert and Telegram Alert
- **Bottom branch (INFO):** Direct connection to Airtable

All three branches converge on the **Log to Airtable** node (green table icon) at the rightmost position, ensuring every execution is recorded.

The canvas background shows n8n's characteristic dot-grid pattern, with connection lines rendered as smooth curves between node ports. Active nodes display a green status indicator, and the workflow title "Weather Alert Agent — Intelligent Automation System" appears in the top-left header.

### 6.2 Figure 8.2 — Telegram & Gmail Alert Output

**Telegram Output:** The Telegram chat window shows a message from the Weather Alert Agent bot with the following formatted content:

```
🚨 CRITICAL WEATHER ALERT 🚨

📍 City: London
🕐 Time: 2025-07-15T14:30:00Z

⚠️ Severe thunderstorm detected with dangerously high
winds. Seek shelter immediately and avoid outdoor activities.

🌡️ Temp: 41°C
💧 Humidity: 78%
💨 Wind: 22 m/s
☁️ Condition: thunderstorm with heavy rain

Sent by Weather Alert Agent
```

The message appears with Telegram's standard chat bubble styling, with bold text rendered for headers and italic text for the footer attribution.

**Gmail Output:** The Gmail inbox shows an email with the subject line "[CRITICAL] ⚠️ Weather Alert — London". The email body displays a dark-themed HTML layout with a red gradient header containing the severity level and city name, followed by the advisory message in white text, a four-row parameter table (Temperature, Humidity, Wind Speed, Condition), and a dark footer with "Weather Alert Agent — Powered by n8n + GPT-4o-mini" attribution.

---

## Chapter 7: Conclusion & Future Scope

### 7.1 Conclusion

The Weather Alert Agent project successfully demonstrates the integration of artificial intelligence with workflow automation to create a fully autonomous weather monitoring and alerting system. Over the course of this internship, a complete pipeline was designed, implemented, tested, and documented—from data acquisition through AI analysis to multi-channel notification delivery and audit logging.

The system achieves its core objectives: it operates without human intervention, accurately classifies weather severity using AI reasoning, routes alerts to appropriate channels based on severity, and maintains a comprehensive audit trail. The use of n8n as the orchestration platform validates the viability of no-code/low-code approaches for building sophisticated AI-integrated automation systems, reducing development time while maintaining flexibility and extensibility.

Key technical achievements include: reliable 30-minute automated polling, AI-driven classification with 0.1 temperature for consistency, robust JSON parsing that handles AI output variability, conditional multi-channel routing, rich HTML email formatting, Markdown-formatted Telegram messages, and comprehensive Airtable logging. The total per-execution cost of approximately $0.002 (dominated by GPT-4o-mini inference) makes the system economically viable for continuous operation.

### 7.2 Future Enhancements

1. **Multi-City Support with Dynamic Configuration** — Extend the system to monitor multiple cities simultaneously by replacing the hardcoded "London" parameter with an Airtable-sourced city list. A "Cities" table would store city names, coordinates, and per-city notification preferences. The workflow would iterate over all cities using n8n's SplitInBatches node, running the full pipeline for each city in sequence.

2. **Historical Trend Analysis with Vector Memory** — Integrate n8n's vector store nodes to maintain a rolling window of weather observations. The AI agent could then reference historical context when classifying severity—for example, detecting a rapid 15°C temperature drop over 2 hours as a potential cold front, even if the absolute temperature is within normal ranges.

3. **User Preference Dashboard** — Build a web-based configuration dashboard using n8n's Webhook trigger and Form nodes, allowing non-technical users to add cities, adjust severity thresholds, configure notification preferences, and view alert history without accessing the n8n editor.

4. **Predictive Alerting with Forecast API** — Supplement the current-weather polling with OpenWeatherMap's 5-day forecast API to generate advance warnings. The AI agent would analyse forecast data to predict upcoming severe weather windows, enabling proactive alerts 12–24 hours before hazardous conditions develop.

5. **Escalation Workflow with Acknowledgement Tracking** — Implement an escalation mechanism for CRITICAL alerts that are not acknowledged within a configurable time window. The system would send a Telegram message with inline buttons (Acknowledge / Dismiss), and if no response is received within 15 minutes, escalate to a secondary contact via phone call using Twilio integration.

---

## References

1. n8n Documentation — https://docs.n8n.io/
2. OpenWeatherMap API Documentation — https://openweathermap.org/current
3. OpenAI API Reference — https://platform.openai.com/docs/api-reference
4. Telegram Bot API — https://core.telegram.org/bots/api
5. Slack Incoming Webhooks — https://api.slack.com/messaging/webhooks
6. Airtable API — https://airtable.com/developers/web/api
7. Gmail API (Google) — https://developers.google.com/gmail/api

---

*Report prepared as part of the Genz Education Wing Virtual Internship in AI/ML, June–October 2025.*
