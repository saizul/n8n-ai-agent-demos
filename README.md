# n8n AI Agent Demos (7 live agents, free models)

Seven working AI agents built with self-hosted n8n. Each one has a public demo you can try, a case study and the importable workflow JSON in `agents/<name>/`.

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

| Agent | Live demo | Case study |
|---|---|---|
| [AI Content Factory](#ai-content-factory) | https://n8n.saizul.com/form/demo-content-factory | https://saizul.com/project/?id=ai-content-factory |
| [Lead-to-Close Sales Agent](#lead-to-close-sales-agent) | https://n8n.saizul.com/form/demo-sales-agent | https://saizul.com/project/?id=ai-sales-agent |
| [AI Support Chat (RAG)](#ai-support-chat-rag) | https://n8n.saizul.com/webhook/b00bc70d-b1ba-5ccd-8a59-8f6bf688c7ca/chat | https://saizul.com/project/?id=ai-support-chat-rag |
| [Voice Appointment Agent](#voice-appointment-agent) | https://n8n.saizul.com/form/demo-voice-agent | https://saizul.com/project/?id=ai-voice-appointment-agent |
| [Invoice Processing Agent](#invoice-processing-agent) | https://n8n.saizul.com/form/demo-invoice-agent | https://saizul.com/project/?id=ai-invoice-processing-agent |
| [Competitor Research Agent](#competitor-research-agent) | https://n8n.saizul.com/form/demo-research-agent | https://saizul.com/project/?id=ai-competitor-research-agent |
| [Self-Healing DevOps Agent](#self-healing-devops-agent) | https://n8n.saizul.com/form/demo-devops-agent | https://saizul.com/project/?id=ai-self-healing-devops-agent |

## AI Content Factory

A team of AI agents researches any topic on the live web, writes a blog post with Facebook and LinkedIn posts, fact-checks the draft against the research, adds SEO metadata and stops for your approval. Request changes and the writer agent revises.

**Live demo:** https://n8n.saizul.com/form/demo-content-factory · **Case study:** https://saizul.com/project/?id=ai-content-factory

**Problem.** Content teams lose most of their time on research and rewrites, and AI drafts without a fact-check step publish made-up numbers.

```mermaid
flowchart LR
  S0["Topic<br/><small>form</small>"]
  S1["Research agent<br/><small>gpt-oss + web search</small>"]
  S2["Writer agent<br/><small>blog + social</small>"]
  S3["Fact-check + SEO<br/><small>flags unsupported claims</small>"]
  S4["Human approval<br/><small>approve or revise</small>"]
  S5["Publish<br/><small>WordPress, FB, LinkedIn</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 1 · AI Content Factory | One workflow with four AI steps (Groq gpt-oss with browser search for research, OpenRouter free fallback), a human approval form page and a revision loop. |

Files: `agents/content-factory/main-ai-content-factory.json`

## Lead-to-Close Sales Agent

Every enquiry is scored, answered within seconds in the customer's language and offered real free call slots. The booking writes a CRM record, alerts the owner and starts a three-step follow-up sequence that stops when the lead replies.

**Live demo:** https://n8n.saizul.com/form/demo-sales-agent · **Case study:** https://saizul.com/project/?id=ai-sales-agent

**Problem.** Leads that wait more than a few minutes for a reply go cold. Small teams cannot answer every enquiry instantly, day and night.

```mermaid
flowchart LR
  S0["Enquiry<br/><small>form · Lead Ads · WhatsApp</small>"]
  S1["Scoring + reply agent<br/><small>free LLM</small>"]
  S2["Free slots<br/><small>calendar</small>"]
  S3["Booking<br/><small>customer picks</small>"]
  S4["CRM + alert<br/><small>owner notified</small>"]
  S5["Follow-ups<br/><small>day 1 / 3 / 7</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 2 · Lead-to-Close Sales Agent | Form trigger, one AI scoring and reply step (Groq gpt-oss, OpenRouter free fallback), a slot-picking form page and the CRM record. |

Files: `agents/sales-agent/main-lead-to-close-sales-agent.json`

## AI Support Chat (RAG)

A support agent for a fictional Bangladeshi online shop that answers only from the approved knowledge base and cites the article, looks up order status, replies in the customer's language and creates a handoff ticket when it is unsure or the customer is upset.

**Live demo:** https://n8n.saizul.com/webhook/b00bc70d-b1ba-5ccd-8a59-8f6bf688c7ca/chat · **Case study:** https://saizul.com/project/?id=ai-support-chat-rag

**Problem.** Generic chatbots invent policies and prices. Customers need correct answers at night, and a clean handoff to a person when the bot should not answer.

```mermaid
flowchart LR
  S0["Customer chat<br/><small>web · WhatsApp · Messenger</small>"]
  S1["Support agent<br/><small>Groq gpt-oss + fallback</small>"]
  S2["search_knowledge_base<br/><small>tool</small>"]
  S3["check_order<br/><small>tool</small>"]
  S4["create_handoff_ticket<br/><small>tool</small>"]
  S5["Reply + citation<br/><small>Bangla or English</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 3 · Omnichannel Support Agent | Hosted n8n chat, AI agent node with Groq gpt-oss-120b (OpenRouter free model as fallback), conversation memory and three tools. |

Files: `agents/support-chat-rag/main-ai-support-chat-rag.json`

## Voice Appointment Agent

Upload a voice note in Bangla or English (or type the request). Groq Whisper transcribes it, an AI receptionist for a fictional dental clinic understands the intent, date and time, checks the calendar, books the closest free slot and writes the spoken reply, WhatsApp confirmation, reminder and CRM summary.

**Live demo:** https://n8n.saizul.com/form/demo-voice-agent · **Case study:** https://saizul.com/project/?id=ai-voice-appointment-agent

**Problem.** Clinics and service businesses miss calls after hours and during busy times, and every missed call is a lost booking.

```mermaid
flowchart LR
  S0["Voice note<br/><small>Bangla or English</small>"]
  S1["Whisper<br/><small>Groq whisper-large-v3-turbo</small>"]
  S2["Understanding agent<br/><small>intent, date, time</small>"]
  S3["Calendar<br/><small>closest free slot</small>"]
  S4["Reply agent<br/><small>spoken reply + WhatsApp</small>"]
  S5["CRM summary<br/><small>call log</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 4 · Voice Appointment Agent | Form with file upload, Groq Whisper speech-to-text, two free LLM steps and a simulated clinic calendar. |

Files: `agents/voice-appointment-agent/main-voice-appointment-agent.json`

## Invoice Processing Agent

Upload a photo or screenshot of an invoice or receipt. A free vision model extracts vendor, numbers, line items and totals, validation rules check line maths, totals, duplicates and the approval limit, and an approver agent posts it or sends it to the exceptions queue with the exact reason.

**Live demo:** https://n8n.saizul.com/form/demo-invoice-agent · **Case study:** https://saizul.com/project/?id=ai-invoice-processing-agent

**Problem.** Finance teams retype invoices and catch errors late. Most invoices are routine; only real exceptions should need a person.

```mermaid
flowchart LR
  S0["Invoice photo<br/><small>or built-in sample</small>"]
  S1["Vision extraction<br/><small>Nemotron VL (free)</small>"]
  S2["Validation rules<br/><small>maths · duplicates · limit</small>"]
  S3["Approver agent<br/><small>free LLM</small>"]
  S4["Approved<br/><small>to accounts sheet</small>"]
  S5["Exception<br/><small>to a human with reason</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 5 · Document & Invoice Agent | Form with image upload, OpenRouter free vision model (Gemma fallback), deterministic validation and an approver step. |

Files: `agents/invoice-processing-agent/main-invoice-processing-agent.json`

## Competitor Research Agent

Name your business and up to four competitors. A scout sub-workflow runs once per competitor with live web search, then an analyst agent compares them and writes a one-page decision brief with opportunities, threats and three actions for this week.

**Live demo:** https://n8n.saizul.com/form/demo-research-agent · **Case study:** https://saizul.com/project/?id=ai-competitor-research-agent

**Problem.** Owners rarely have time to watch competitors, so price changes and new offers are noticed weeks late.

```mermaid
flowchart LR
  S0["Business + competitors<br/><small>form</small>"]
  S1["Scout sub-workflow ×4<br/><small>gpt-oss + browser search</small>"]
  S2["Analyst agent<br/><small>comparison</small>"]
  S3["Decision brief<br/><small>actions + alert</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
```

| Workflow | What it does |
|---|---|
| DEMO 6 · Research Agent (main) | Form, input validation and rate limit, Execute Workflow once per competitor, analyst step and brief. |
| DEMO 6a · Scout sub-workflow | One competitor per run: Groq gpt-oss with browser search (alternating models to respect free limits), OpenRouter free fallback. |

Files: `agents/competitor-research-agent/sub-1-scout-agent-sub-workflow-one-competitor-web-search.json`, `agents/competitor-research-agent/main-competitor-research-agent.json`

## Self-Healing DevOps Agent

Enter up to five public websites. The agent checks them live, triage and diagnose agents read the signals and logs (or a simulated outage), propose one safe, reversible action from an allow-list, wait for your approval and write the incident report.

**Live demo:** https://n8n.saizul.com/form/demo-devops-agent · **Case study:** https://saizul.com/project/?id=ai-self-healing-devops-agent

**Problem.** Small teams learn about outages from customers, and late-night fixes are risky without a runbook.

```mermaid
flowchart LR
  S0["Uptime checks<br/><small>live HTTP</small>"]
  S1["Triage + diagnose<br/><small>free LLM</small>"]
  S2["Fix proposal<br/><small>allow-listed action</small>"]
  S3["Your approval<br/><small>form page</small>"]
  S4["Sandbox action<br/><small>simulated</small>"]
  S5["Incident report<br/><small>AI post-mortem</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
```

| Workflow | What it does |
|---|---|
| DEMO 7 · Self-Healing DevOps Agent | Form, SSRF-safe URL validation, live HTTP checks, two free LLM steps, approval page and an allow-listed sandbox action. |

Files: `agents/self-healing-devops-agent/main-self-healing-devops-agent.json`

## Run them on your own n8n

1. Create **Groq** and **OpenRouter** credentials (free keys). Only free models are used: Groq `openai/gpt-oss-120b` / `gpt-oss-20b` / `whisper-large-v3-turbo` and OpenRouter `:free` Nemotron models as the fallback.
2. Import a JSON file from `agents/<name>/` (for the research agent import the scout sub-workflow first, then point the main workflow's *Execute Workflow* node at it).
3. Select your credentials on the AI / HTTP nodes (files contain placeholders, never keys), then activate.

Every public entry point is rate-limited per hour and per day and validates input. All demo data is fake.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. https://saizul.com/ai-agent/ · https://saizul.com/contact/

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
