# Weather Alert Agent — Viva / Interview Q&A Bank

> **30 questions** across 6 categories with complete model answers.
> Each answer is 4–6 sentences — concise enough for viva, detailed enough to show depth.

---

## Category 1: Conceptual (5 Questions)

### Q1. What is n8n and why did you choose it over other automation tools?

n8n is an open-source, self-hosted workflow automation platform that allows users to connect APIs and services through a visual node-based editor. I chose n8n over proprietary alternatives like Zapier or Make for three reasons. First, it is self-hosted, which means complete data privacy — weather data and API keys never leave my server. Second, it has a built-in Code node that lets me write custom JavaScript for parsing AI responses, which Zapier does not offer in its free tier. Third, n8n has native support for AI Agent nodes through its LangChain integration, making it ideal for this project's AI classification requirement. The open-source nature also means there are no per-execution costs, which matters when the workflow runs 48 times per day.

### Q2. What is an AI Agent in the context of this project?

An AI Agent is a system component that receives input data, reasons about it using a language model, and produces a structured decision as output. In this project, the AI Agent is an n8n node connected to OpenAI's GPT-4o-mini model that receives weather data as JSON and classifies it into one of three severity levels — INFO, WARNING, or CRITICAL. Unlike a simple API call, the AI Agent node supports conversational context, system prompts, and tool use, though in this project I use it primarily for single-turn classification. The agent's system prompt encodes the severity rules, making the classification logic updatable without changing any workflow structure — I just edit the prompt text.

### Q3. Why automate weather alerts instead of relying on existing weather apps?

Existing weather apps require users to actively open the app and interpret conditions themselves, which introduces dangerous latency during severe weather events. My system is proactive rather than reactive — it monitors conditions every 30 minutes and pushes alerts to users' devices without any action required on their part. Additionally, the AI classification layer adds contextual intelligence: it can recognise that a combination of high humidity, moderate wind, and a "thunderstorm" description together represent a greater hazard than any single parameter alone. The multi-channel delivery (Gmail, Telegram, Slack) ensures redundancy — if someone misses an email, they still get a Telegram push. Finally, the Airtable audit log provides historical data that no consumer weather app offers.

### Q4. What is the difference between rule-based classification and AI-based classification?

Rule-based classification uses hardcoded if-else conditions — for example, "if wind > 20 m/s, then CRITICAL". This approach is rigid and cannot handle contextual combinations well. AI-based classification, as used in this project, passes all weather parameters to a language model that evaluates them holistically. The AI can understand that "thunderstorm with heavy rain" combined with 15 m/s wind is more dangerous than 15 m/s wind on a clear day, even though the wind speed alone does not exceed the CRITICAL threshold. The AI also generates natural-language advisory messages, which static rules cannot produce. However, I still encode threshold guidelines in the system prompt to ensure the AI's decisions are grounded in specific criteria rather than being purely subjective.

### Q5. What does "zero manual intervention" mean in this project?

Zero manual intervention means that once the workflow is activated in n8n, the entire pipeline — from data collection through AI analysis to alert delivery and logging — runs autonomously without any human input. The Schedule Trigger fires every 30 minutes automatically. The HTTP Request fetches weather data, the AI classifies severity, the Switch node routes to the correct channels, notifications are sent, and the record is logged to Airtable — all in approximately 2.3 seconds. No one needs to click a button, check a dashboard, or approve an alert. The only human interaction required is the initial one-time setup: configuring API keys, importing the workflow, and activating it.

---

## Category 2: Technical Architecture (8 Questions)

### Q6. How does the Switch node work in your workflow?

The Switch node evaluates the `severity` field from the parsed AI response using strict case-sensitive string equality conditions. It has three output branches: Output 0 fires when severity equals "CRITICAL", Output 1 fires for "WARNING", and Output 2 fires for "INFO". Each branch connects to different downstream nodes — CRITICAL connects to Gmail, Telegram, Slack, and Airtable simultaneously; WARNING connects to Gmail, Telegram, and Airtable; INFO connects only to Airtable. A fallback output is configured to route to the INFO branch if no condition matches, preventing pipeline failures from unexpected severity values. The Switch node is the core routing intelligence of the system — it determines which channels fire without any code.

### Q7. What does the Code node do and why is it necessary?

The Code node executes JavaScript to parse the AI Agent's raw text output into a structured JSON object. It is necessary because the AI model sometimes returns its JSON response wrapped in markdown code blocks, explanatory text, or whitespace. The Code node uses a regex pattern — `/\{[\s\S]*\}/` — to extract the JSON object from any surrounding text, then parses it with `JSON.parse()`. It also validates that the severity field contains one of the three expected values (INFO, WARNING, CRITICAL) and throws a descriptive error if the response is malformed. Additionally, it carries forward the weather parameters from the Set node by referencing `$('Extract Weather Params').first().json`, ensuring all data is available for downstream notification and logging nodes.

### Q8. How is the AI Agent node connected to OpenAI?

The AI Agent node has two types of connections. Its main input receives the weather data prompt from the Set node, and its `ai_languageModel` input port connects to an OpenAI Chat Model sub-node. The sub-node is configured with the model name `gpt-4o-mini`, a temperature of 0.1 for consistent outputs, and an OpenAI API credential that stores the API key. The system prompt is defined within the AI Agent node's parameters, not the sub-node. When the workflow executes, the AI Agent node constructs a conversation with the system prompt and the user message (containing the weather JSON), sends it to OpenAI via the sub-node, and receives the classification response. This two-node architecture is how n8n implements LangChain-based AI agents.

### Q9. Why did you use a Set node instead of processing the raw API response directly?

The Set node serves as a data normalisation layer between the raw API response and the rest of the pipeline. The OpenWeatherMap API returns a deeply nested JSON structure — temperature is at `main.temp`, wind is at `wind.speed`, and the description is inside `weather[0].description`. If I passed this raw structure to the AI Agent and notification nodes, every downstream node would need to understand the OpenWeatherMap schema. By extracting and flattening six key fields into a clean object, I create a contract that the rest of the pipeline depends on. This also means I can swap OpenWeatherMap for a different weather API in the future — I only need to update the Set node's mappings, and every downstream node continues working unchanged.

### Q10. How does the workflow handle errors or API failures?

The system handles errors at multiple levels. The HTTP Request node has n8n's built-in retry mechanism configured for 2 retries with 1-second backoff, handling transient API timeouts. If the OpenWeatherMap API returns a non-2xx status code, the node throws an error and the execution stops — this appears in n8n's execution log with the full error details. The Code node includes explicit error handling: if the AI response doesn't contain valid JSON (regex returns no match), it throws a descriptive error with the raw output for debugging. If the severity field is not one of the three expected values, a validation error is thrown. n8n also supports configuring an error workflow at the settings level, which could send a notification if the main workflow fails.

### Q11. Why do you have duplicate Gmail and Telegram nodes for CRITICAL and WARNING?

This is a deliberate architectural decision driven by how n8n's Switch node operates. Each output branch of the Switch node is an independent execution path. If I used a single Gmail node, I would need to connect it to both the CRITICAL and WARNING branches, which n8n supports — but the node would receive the same data format from both paths, and I want the email subject and styling to differ by severity (red header for CRITICAL, orange for WARNING). Having separate nodes allows me to customise the email template, subject line, and emoji indicators per severity level. The trade-off is visual duplication on the canvas, but the benefit is full control over per-severity formatting without adding conditional logic inside the notification nodes.

### Q12. What data does the Airtable node log for each execution?

The Airtable node creates a record in the "WeatherAlerts" table with nine fields. City stores the monitored city name. Timestamp records when the check occurred in ISO 8601 format. Temperature, Humidity, and Wind Speed store the numeric weather parameters. Description stores the textual weather condition from OpenWeatherMap. Severity stores the AI classification (INFO, WARNING, or CRITICAL). Alert Message stores the human-readable advisory generated by the AI. Channels stores a dynamically generated string indicating which notification channels were activated — this is computed using a ternary expression based on severity. Every execution creates a record regardless of severity, providing a complete audit trail for historical analysis.

### Q13. What is the execution time and cost per workflow run?

The average execution time is approximately 2.3 seconds per workflow run, with the AI Agent node accounting for roughly 1.8 seconds (about 78% of total execution time). The remaining 0.5 seconds is distributed across the HTTP Request, data processing, and notification nodes. At 48 executions per day (every 30 minutes), the monthly OpenAI cost is under $0.10 using GPT-4o-mini, which charges approximately $0.15 per million input tokens. The OpenWeatherMap free tier supports 60 calls per minute, so 48 calls per day is well within limits. Telegram, Slack webhooks, and Airtable free tier have no per-message costs. The total monthly operating cost is dominated by the OpenAI charges and is negligible for a single-city deployment.

---

## Category 3: AI & Prompt Engineering (5 Questions)

### Q14. How did you design the severity classification prompt?

The prompt was iteratively refined over approximately 15 test runs during Phase 2 of development. I started with a simple instruction — "classify this weather as safe or dangerous" — which produced inconsistent, verbose responses. I then introduced the three-tier severity framework (INFO, WARNING, CRITICAL) with explicit threshold values derived from meteorological safety guidelines. Key design decisions include: specifying exact threshold numbers (e.g., "humidity > 85%", "wind > 20 m/s") to ground the AI's reasoning, mandating a strict JSON-only response format to enable programmatic parsing, limiting the advisory message to 30 words to prevent verbose outputs, and using the phrase "Respond ONLY with valid JSON in this exact format, no extra text" to suppress explanatory preamble. Setting the model temperature to 0.1 further reduced output variability.

### Q15. What if the AI returns malformed or non-JSON output?

The Code node is specifically designed to handle this scenario. The regex pattern `/\{[\s\S]*\}/` extracts any JSON object from the response, even if the AI wraps it in markdown code blocks (```json ... ```), prefixes it with explanatory text, or adds trailing commentary. If no JSON object is found at all, the Code node throws a descriptive error: "AI response did not contain valid JSON. Raw output: ..." which appears in n8n's execution log for debugging. Additionally, the node validates that the extracted severity field is one of the three expected values. If an unexpected value appears, it throws another specific error. These layers of defensive parsing ensure that only validated, structured data reaches the Switch node and downstream notifications.

### Q16. How do you prevent alert fatigue in this system?

Alert fatigue is prevented through the three-tier severity design. The majority of weather checks — sunny days, moderate conditions — are classified as INFO, which generates zero notifications and only a silent Airtable log entry. Users receive Telegram and email notifications only for WARNING and CRITICAL events, which by definition represent genuinely noteworthy conditions. The AI's threshold rules are calibrated to real hazard levels (e.g., wind > 10 m/s for WARNING is the threshold at which the UK Met Office issues weather advisories). The 30-minute polling interval also helps — it is frequent enough to catch developing conditions but not so frequent that it generates redundant alerts for sustained bad weather. Future enhancements could include deduplication logic that suppresses repeated alerts for the same ongoing condition.

### Q17. Why did you choose GPT-4o-mini instead of GPT-4 or GPT-3.5?

GPT-4o-mini was chosen as the optimal balance between capability, cost, and speed for this specific use case. GPT-3.5-turbo is cheaper but less reliable at following strict JSON output format instructions — during testing, it occasionally added explanatory text before the JSON. GPT-4 provides superior reasoning but costs approximately 20x more per token, which is unjustifiable for a classification task that runs 48 times daily. GPT-4o-mini follows system prompts with high fidelity, reliably produces JSON-only output, and costs approximately $0.15 per million input tokens — making the monthly cost under $0.10 for this workflow. Its inference speed of approximately 1.8 seconds per call is also fast enough for the 30-minute polling interval, where latency is not a critical factor.

### Q18. Can the AI classify severity differently for different cities?

Currently, the system uses a single system prompt with universal thresholds, so the AI applies the same rules regardless of city. However, the architecture supports per-city customisation. One approach would be to store city-specific prompt overrides in an Airtable "Cities" table — for example, a desert city might have a higher CRITICAL temperature threshold (48°C instead of 42°C). The Set node could fetch the city-specific prompt, and the AI Agent node could receive it as a dynamic system message. Alternatively, the system prompt itself could instruct the AI to consider the city's climate zone when classifying — for example, "Consider that London has a temperate maritime climate." This would leverage the AI's world knowledge without requiring explicit threshold tables.

---

## Category 4: API & Integration (5 Questions)

### Q19. Which OpenWeatherMap endpoint did you use and what does it return?

I used the Current Weather Data endpoint at `https://api.openweathermap.org/data/2.5/weather`. It accepts query parameters for city name (`q=London`), API key (`appid`), and units system (`units=metric`). The response is a JSON object containing: `main.temp` (temperature in Celsius), `main.humidity` (percentage), `wind.speed` (metres per second), `weather[0].description` (textual description like "clear sky" or "thunderstorm with heavy rain"), and `name` (city name as confirmed by the API). The free tier supports 60 API calls per minute, which far exceeds the 2 calls per hour required by this workflow. The API also returns pressure, visibility, cloud coverage, and sunrise/sunset times, though these are not used in the current implementation.

### Q20. How is the Telegram bot configured in n8n?

Telegram integration involves three components. First, a bot is created by messaging @BotFather on Telegram with the `/newbot` command, which returns a unique bot token. Second, the chat ID is obtained by sending a message to the bot and then calling `https://api.telegram.org/bot<TOKEN>/getUpdates`, which returns a JSON response containing the chat ID. Third, in n8n, a Telegram API credential is created in Settings → Credentials, where the bot token is stored. The Telegram node in the workflow references this credential and is configured with the chat ID from the environment variable `$env.TELEGRAM_CHAT_ID`. The message body uses Markdown parse mode, enabling bold text (`*bold*`), italic text (`_italic_`), and structured formatting with emoji.

### Q21. How does Gmail OAuth2 authentication work in n8n?

Gmail OAuth2 requires a Google Cloud Console project with the Gmail API enabled. In the Google Cloud Console, I created OAuth2 credentials (Client ID and Client Secret) with the redirect URI pointing to n8n's OAuth callback URL. In n8n, I created a Gmail OAuth2 credential, pasting the Client ID and Secret, then clicked "Connect" which opened Google's consent screen in the browser. After authorising the application, Google issued an access token and refresh token, which n8n stores encrypted. The refresh token allows n8n to automatically obtain new access tokens when they expire, so the connection persists indefinitely. This is more secure than using app-specific passwords because OAuth2 provides granular permission scoping — the credential only has permission to send emails, not read or delete them.

### Q22. Why did you use an HTTP Request node for Slack instead of n8n's native Slack node?

I used an HTTP Request node configured as a POST request to the Slack Incoming Webhook URL because it is simpler and does not require OAuth2 token management. Slack's Incoming Webhooks are intentionally designed for one-way message posting — you generate a webhook URL for a specific channel, and any HTTP POST with a JSON body containing a `text` field posts a message. This requires zero authentication beyond the webhook URL itself. n8n's native Slack node, by contrast, requires a full Slack app with OAuth2 scopes, bot token management, and workspace installation — which is powerful but overkill for simply posting alert messages to a single channel. The HTTP Request approach reduced setup time from approximately 30 minutes to under 5 minutes.

### Q23. How do environment variables work in n8n?

n8n supports environment variables through the `$env` object, which is accessible in any node expression. Variables are passed to n8n at startup — either through the system environment (using `export` commands or Docker `--env-file`), through a `.env` file when running locally, or through n8n's Settings UI in newer versions. In the workflow, expressions like `={{$env.OWM_API_KEY}}` are resolved at execution time, pulling the current value of the variable. This approach separates configuration from logic — the workflow JSON contains no secrets and can be safely shared or version-controlled. If an environment variable is not set, the expression resolves to `undefined`, which causes the HTTP Request or notification node to fail with a descriptive error.

---

## Category 5: Implementation & Testing (4 Questions)

### Q24. How did you test CRITICAL alerts without waiting for actual thunderstorms?

I used manual data injection through the Set node. During testing, I temporarily modified the Set node to output hardcoded values that would trigger CRITICAL classification — for example, temperature of 45°C, wind speed of 25 m/s, and description of "thunderstorm with heavy rain". I then clicked "Execute Workflow" in the n8n editor, which ran the full pipeline with this test data. I verified that all three notification channels (Gmail, Telegram, Slack) fired correctly and that the Airtable record showed severity "CRITICAL" with channels "Gmail, Telegram, Slack". I repeated this process for WARNING data (3°C, 90% humidity, 12 m/s wind) and INFO data (22°C, clear sky, 4 m/s wind). After testing, I reverted the Set node to use dynamic expressions from the API response.

### Q25. What happens if the OpenWeatherMap API is down or returns an error?

If the API is unreachable (network timeout), the HTTP Request node retries the request up to 2 times with a 1-second backoff interval. If all retries fail, the node throws an error and the workflow execution stops at that point — no downstream nodes execute, so no false alerts are sent. The failed execution appears in n8n's execution history with a red status indicator, showing the HTTP error code or timeout message. If the API returns a non-2xx response (such as 401 for an invalid key or 429 for rate limiting), the node immediately fails without retrying. In both cases, n8n's error workflow feature could be configured to send a notification to the admin, alerting them that the monitoring pipeline has failed and needs attention.

### Q26. How long did each development phase take?

Phase 1 (Environment Setup and API Configuration) took 2 weeks and involved deploying n8n via Docker, creating accounts across seven services, generating API keys, and configuring all credentials in n8n's credential store. Phase 2 (Core Pipeline Development) took 3 weeks and was the most intensive — it included building and testing each node individually, iterating on the AI system prompt approximately 15 times, and connecting the full linear pipeline. Phase 3 (Routing and Notification Integration) took 3 weeks and covered Switch node configuration, Gmail OAuth2 setup, Telegram bot creation, HTML email template design with inline CSS, and Slack webhook testing. Phase 4 (Logging, Testing, and Hardening) took 4 weeks and involved Airtable integration, end-to-end testing for all three severity paths, error handling validation, and performance benchmarking.

### Q27. Did you encounter any significant bugs during development?

Yes, three notable issues. First, the AI Agent initially returned responses wrapped in markdown code blocks (```json ... ```), which caused `JSON.parse()` to fail. I solved this by adding the regex extraction step in the Code node. Second, Gmail OAuth2 required the Google Cloud project's OAuth consent screen to be configured for "External" users, even for personal use — this was not documented clearly and took several hours to diagnose. Third, the Telegram bot would not send messages until I sent a `/start` command to the bot first — the bot cannot initiate conversations with users who have not interacted with it. Each of these issues is now documented in the README troubleshooting section to help future developers avoid the same pitfalls.

---

## Category 6: Future Scope (3 Questions)

### Q28. How would you scale this system to monitor 50 cities?

The current workflow hardcodes "London" as the city parameter. To scale to 50 cities, I would create a "Cities" table in Airtable containing city names and their configuration (notification preferences, threshold overrides). At the start of each workflow execution, an Airtable "List Records" node would fetch all active cities. n8n's SplitInBatches node would then iterate over the list, running the full pipeline (HTTP Request → Set → AI Agent → Code → Switch → Notifications → Log) for each city in sequence. To handle rate limits, I would add a Wait node between batches. For 50 cities at 30-minute intervals, that is 2,400 API calls per day — well within OpenWeatherMap's free tier. The Airtable log would include a City column for filtering.

### Q29. How would you add ML-based weather prediction to this system?

I would integrate OpenWeatherMap's 5-Day/3-Hour Forecast API alongside the current weather endpoint. The forecast data would be passed to the AI Agent with an enhanced prompt that instructs it to analyse trends — for example, "A 12°C temperature drop over the next 6 hours suggests an incoming cold front." The AI would generate two outputs: a current severity classification (as today) and a predictive advisory with an estimated timeframe. For more sophisticated prediction, I would store historical weather data in a vector database (n8n supports Pinecone and Qdrant nodes) and provide the AI with rolling context — enabling it to detect patterns like "the last three times humidity exceeded 90% with falling pressure, a thunderstorm followed within 4 hours." This would transform the system from reactive alerting to predictive warning.

### Q30. What other domains could this architecture be applied to?

The architecture — scheduled polling, AI classification, conditional multi-channel routing, audit logging — is domain-agnostic and could be applied to numerous monitoring scenarios. Stock market monitoring could poll financial APIs and use AI to classify price movements as HOLD, WATCH, or TRADE. Server infrastructure monitoring could poll health check endpoints and classify system status. Air quality monitoring could use the OpenWeatherMap Air Pollution API with the same severity framework. Social media sentiment tracking could poll the Twitter API and use AI to classify brand mentions as Positive, Neutral, or Negative. In each case, only the HTTP Request node, Set node mappings, and AI system prompt would change — the Switch node, notification nodes, and Airtable logging would remain identical.
