# Weather Alert Agent — Slide-by-Slide Presenter Script

> **Duration:** ~15 minutes | **Audience:** Internship evaluation panel
> **Tip:** Speak at a measured pace. Make eye contact with the panel between points. Use your hand or a laser pointer for the "WHAT TO POINT TO" cues.

---

## SLIDE 1: Title Slide

**WHAT TO SAY:**

"Good morning/afternoon, respected panel members. My name is Vaneeth Reddy, and today I will be presenting my internship project titled *Weather Alert Agent — an Intelligent Automation System using n8n*. This project was completed during my virtual internship at Genz Education Wing, spanning from June to October 2025, under the domain of Artificial Intelligence and Machine Learning. The core objective was to build a fully autonomous weather monitoring pipeline that uses AI to classify weather severity and deliver multi-channel alerts — all without any manual intervention. Let me walk you through how the system works."

**WHAT TO POINT TO:**
- Project title
- Organisation name and internship duration
- Domain badge (AI & ML)

**TRANSITION:** "Let me begin with a quick overview of what we will cover in this presentation."

---

## SLIDE 2: Table of Contents

**WHAT TO SAY:**

"Here is our agenda for today. We will start with a brief internship overview, then move into the project introduction where I explain the problem being solved. Next, I will cover the technology stack — the seven tools and services that power this system. We will then dive into the system architecture and the detailed eight-step n8n workflow. I will explain the AI severity classification logic, show the actual workflow canvas and alert output screens, walk through the four development phases, and conclude with what was achieved and where this project can go next. So let us get started."

**WHAT TO POINT TO:**
- Each chapter heading as you mention it (use a sweeping gesture down the list)
- Highlight "System Architecture" and "AI Severity Classification" as key sections

**TRANSITION:** "First, a quick overview of the internship itself."

---

## SLIDE 3: Internship Overview

**WHAT TO SAY:**

"This internship was a virtual programme organised by Genz Education Wing, running for four months from June 30th to October 29th, 2025. The domain was Artificial Intelligence and Machine Learning, and the primary deliverable was an autonomous weather monitoring and alert system. The key challenge given to me was this: *Can we build a system that monitors weather conditions continuously, uses AI to understand severity, and notifies the right people through the right channels — all automatically, with zero human intervention?* That challenge became the Weather Alert Agent. The project was executed in four structured phases, from API setup through final testing and hardening."

**WHAT TO POINT TO:**
- Organisation name
- Duration timeline
- Domain label
- Primary deliverable description

**TRANSITION:** "Now let me introduce the specific problem this project addresses."

---

## SLIDE 4: Project Introduction

**WHAT TO SAY:**

"Traditional weather monitoring relies on people manually checking forecasts — which is unreliable and introduces dangerous delays. By the time someone checks the weather, a thunderstorm may have already developed. This project solves that by building a fully autonomous pipeline. The Weather Alert Agent polls real-time weather data every thirty minutes, feeds it to an AI model that classifies conditions as INFO, WARNING, or CRITICAL, and then routes alerts to the appropriate channels — Gmail for emails, Telegram for mobile push notifications, and Slack for team-wide visibility. Every single check is logged to Airtable, creating a complete audit trail. The result is a digital safety analyst that works around the clock without any human involvement."

**WHAT TO POINT TO:**
- Problem statement (manual monitoring limitations)
- Solution diagram or bullet points
- Three severity levels: INFO, WARNING, CRITICAL
- Channel routing summary

**TRANSITION:** "Let me now show you the exact technologies that power this system."

---

## SLIDE 5: Technology Stack

**WHAT TO SAY:**

"The system is built on seven core technologies. At the centre is n8n, an open-source workflow automation platform — it is the backbone that orchestrates the entire pipeline. OpenWeatherMap provides real-time weather data through a REST API. OpenAI's GPT-4o-mini model serves as the AI brain that analyses conditions and classifies severity. For notifications, we use Gmail with OAuth2 authentication for email alerts, Telegram Bot API for instant mobile push notifications, and Slack Incoming Webhooks for team channel alerts. Finally, Airtable acts as our cloud database for audit logging — every check is recorded with full metadata. What makes this stack powerful is that n8n connects all these services without writing a traditional backend application."

**WHAT TO POINT TO:**
- Each technology logo or name as you mention it
- n8n in the centre (emphasise it as the orchestrator)
- The three notification channels grouped together
- Airtable as the logging layer

**TRANSITION:** "Now let us see how these technologies are connected in the system architecture."

---

## SLIDE 6: System Architecture

**WHAT TO SAY:**

"This diagram shows the end-to-end architecture of the Weather Alert Agent. The flow is strictly left-to-right. It starts with a Schedule Trigger that fires every thirty minutes. The trigger activates an HTTP request to the OpenWeatherMap API, which returns raw weather JSON. A Set node extracts the five key parameters — city name, temperature, humidity, wind speed, and weather description. This structured data is then passed to the AI Agent node, where GPT-4o-mini analyses the conditions and returns a severity classification. A Code node parses the AI response, and a Switch node routes the execution based on severity. CRITICAL alerts fire all three channels plus logging; WARNING fires Gmail and Telegram plus logging; INFO goes straight to Airtable for silent logging. This conditional fan-out is the core intelligence of the routing layer."

**WHAT TO POINT TO:**
- The left-to-right flow direction
- Schedule Trigger as the entry point
- The AI Agent node in the middle
- The Switch node's three branches
- The Airtable node receiving from all three branches

**TRANSITION:** "Let me now walk through each of these eight workflow steps in detail."

---

## SLIDE 7: n8n Workflow — 8 Steps

**WHAT TO SAY:**

"Here are the eight logical steps in execution order. Step one — the Schedule Trigger fires every thirty minutes, twenty-four-seven. Step two — an HTTP GET request hits the OpenWeatherMap API with the city name and API key. Step three — the Set node flattens the response into six clean fields: city, temp, humidity, wind, description, and timestamp. Step four — these are serialised to JSON and sent to the AI Agent node running GPT-4o-mini. Step five — a Code node uses regex to extract the JSON object from the AI response and validates the severity field. Step six — the Switch node evaluates the severity string and routes to the correct output branch. Step seven — the notification nodes fire: Gmail sends an HTML email, Telegram sends a Markdown message, and Slack receives a webhook POST. Step eight — Airtable logs the complete record. Every execution, regardless of severity, is recorded."

**WHAT TO POINT TO:**
- Step numbers 1 through 8
- Emphasise Step 4 (AI) and Step 6 (Switch) as the decision-making steps
- Step 8 — highlight that it receives from ALL branches

**TRANSITION:** "Let me explain the AI classification logic in more detail."

---

## SLIDE 8: AI Severity Classification Logic

**WHAT TO SAY:**

"The AI Agent uses a carefully engineered system prompt to classify weather severity. There are three levels. INFO means normal conditions — clear skies, moderate temperatures, no hazards. The system silently logs these without sending any notifications. WARNING is triggered when the AI detects significant rain, humidity above eighty-five percent, wind speed above ten metres per second, or temperature extremes below five degrees or above thirty-eight degrees Celsius. This activates Gmail and Telegram. CRITICAL is reserved for dangerous conditions — thunderstorms, tornadoes, blizzards, wind above twenty metres per second, or extreme heat above forty-two degrees. This fires all three channels simultaneously. The prompt instructs the model to respond with *only* valid JSON — a severity string and a human-readable advisory message under thirty words. The temperature parameter is set to 0.1 to ensure highly consistent, deterministic classifications across runs."

**WHAT TO POINT TO:**
- The three severity levels with their colour coding
- Specific threshold values for each level
- The JSON response format example
- The channel routing table (which channels fire for which severity)

**TRANSITION:** "Now let me show you the actual n8n workflow canvas."

---

## SLIDE 9: Figure 8.1 — Workflow Canvas

**WHAT TO SAY:**

"This is the actual n8n workflow canvas as it appears in the editor. On the far left, you can see the Schedule Trigger node with a clock icon. It connects to the HTTP Request node, shown in purple, which fetches data from OpenWeatherMap. Next is the Set node in blue that extracts our parameters. The orange node in the centre is the AI Weather Analyst — this is the GPT-4o-mini agent, and you can see the OpenAI Chat Model sub-node connected below it. The green Code node parses the AI response, feeding into the yellow Switch node labelled *Route by Severity*. From here, you can clearly see the three branches fanning out: the top branch has Gmail, Telegram, and Slack nodes for CRITICAL; the middle branch has Gmail and Telegram for WARNING; and the bottom branch connects directly to Airtable for INFO. All three branches converge on the Airtable log node on the far right. The entire pipeline executes in approximately 2.3 seconds per run."

**WHAT TO POINT TO:**
- Each node from left to right as you describe it
- The AI Agent + OpenAI sub-node connection
- The three branches from the Switch node
- The convergence on Airtable
- The green active status indicator

**TRANSITION:** "And here is what the actual alert outputs look like."

---

## SLIDE 10: Figure 8.2 — Alert Output Screens

**WHAT TO SAY:**

"This slide shows the real notification outputs from a CRITICAL alert test. On the left, you can see the Telegram message — it uses Markdown formatting with emoji indicators, showing the severity in bold, the city name, timestamp, advisory message, and all four weather parameters. The message arrives as an instant push notification on the user's phone. On the right is the Gmail alert — it uses a dark-themed HTML layout with a red gradient header indicating CRITICAL severity, followed by the advisory message in white text and a clean parameter table showing temperature, humidity, wind speed, and condition. At the bottom is a branded footer crediting the Weather Alert Agent. These formatted outputs ensure that alert recipients can quickly assess the situation and take appropriate action."

**WHAT TO POINT TO:**
- Telegram message format: emoji, bold text, parameter list
- Gmail email: red header, advisory text, parameter table, footer
- The severity badge on both outputs
- The consistent data between both channels

**TRANSITION:** "Let me now walk through the four development phases."

---

## SLIDE 11: Development Phases

**WHAT TO SAY:**

"The project was executed in four structured phases over twelve weeks. Phase one, weeks one and two, focused on environment setup — deploying n8n via Docker, creating API accounts across all seven services, and configuring credentials in n8n's encrypted credential store. Phase two, weeks three through five, was core pipeline development — building and testing each node individually, then connecting them into the full pipeline. The AI Agent prompt went through multiple iterations to achieve consistent JSON-only output. Phase three, weeks six through eight, covered routing and notification integration — configuring the Switch node, setting up Gmail OAuth2, creating the Telegram bot, and designing the HTML email template with inline CSS. Phase four, weeks nine through twelve, was logging, testing, and hardening — connecting Airtable, running end-to-end tests for all three severity paths, and validating error handling for edge cases like API timeouts and malformed AI responses."

**WHAT TO POINT TO:**
- Phase timeline (weeks associated with each phase)
- Phase 2 — highlight AI prompt iteration
- Phase 3 — highlight OAuth2 and HTML email
- Phase 4 — highlight the testing methodology

**TRANSITION:** "Let me now conclude with what was achieved and where this can go next."

---

## SLIDE 12: Conclusion & Future Scope

**WHAT TO SAY:**

"In conclusion, the Weather Alert Agent successfully demonstrates the integration of AI with workflow automation to create a fully autonomous safety system. The system operates without any manual intervention — it polls, analyses, classifies, routes, notifies, and logs — continuously, around the clock. The per-execution cost is approximately $0.002, making it economically viable for twenty-four-seven operation. Looking ahead, I have identified five potential enhancements. First, multi-city support by reading city lists from Airtable. Second, historical trend analysis using vector memory to detect rapid weather changes. Third, a user-facing configuration dashboard built with n8n's webhook nodes. Fourth, predictive alerting using the OpenWeatherMap forecast API for twelve to twenty-four hour advance warnings. And fifth, an escalation workflow with acknowledgement tracking via Telegram inline buttons and Twilio phone call fallback. Thank you for your time — I am happy to take any questions."

**WHAT TO POINT TO:**
- Key achievement metrics (zero intervention, $0.002/execution)
- Each of the five future enhancements
- End with a "Thank You" or "Questions?" gesture

**TRANSITION:** *(End of presentation — open for Q&A)*

---

## 🎤 General Presentation Tips

1. **Pace yourself** — Aim for ~75 seconds per slide. Don't rush through architecture slides.
2. **Use pauses** — After stating a key metric (like "$0.002 per execution"), pause for 1–2 seconds to let it register.
3. **Eye contact** — Look at the panel, not the screen. Glance at slides only to point at specific elements.
4. **Technical confidence** — If asked to elaborate, don't say "I think..." — say "The system does..." or "I implemented..."
5. **Backup knowledge** — Be ready to open the n8n canvas live and show the workflow if the panel asks for a demo.
