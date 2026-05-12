# 🌐 TelecomGPT – AI Telecom Customer Support Automation (n8n)

![Architecture Diagram](diagram.png)

> ⭐ A production-grade AI telecom support system built with **n8n + OpenAI + Supabase** featuring multi-channel messaging, automated ticketing, outage detection, and SLA monitoring.

---

## 🚀 Why this project stands out

This is not a basic automation workflow. It simulates a **real telecom-grade customer support infrastructure**, including:

* 🧠 AI-based issue classification (OpenAI)
* 💬 WhatsApp + Telegram omnichannel support
* 🎫 Auto ticket creation system (like Zendesk-lite)
* 📡 Real-time outage detection engine
* ⏰ SLA breach monitoring system
* 🔁 Memory-based conversation handling
* ⚠️ Enterprise-level error resilience

---

## 🧠 System Architecture

```
WhatsApp / Telegram
        ↓
Message Ingestion Layer
        ↓
OpenAI Classification Engine
        ↓
Routing System (Issue Type)
        ↓
Specialized Handlers
        ↓
Outage Detection (parallel)
        ↓
Supabase Storage Layer
        ↓
Ticketing System
        ↓
Escalation Engine
        ↓
AI Response Delivery
        ↓
SLA Monitoring (Cron)
```

---

## 📥 Ingestion Layer

Supports:

* WhatsApp Cloud API webhook
* Telegram Bot webhook

### Features:

* Extracts phone/user ID, message, timestamp
* Filters non-text messages
* Handles webhook verification

---

## 🧠 AI Intelligence Layer (OpenAI)

Each message is processed by AI to:

### Outputs:

* Issue Type:

  * billing
  * technical
  * sales
  * angry_customer
  * general

* Sentiment detection

* Confidence score

* Priority assignment

* Auto-generated support response

* Ticket decision logic

---

## 🔀 Routing Engine

| Issue Type     | Handler              |
| -------------- | -------------------- |
| technical      | Tech Support Handler |
| billing        | Billing Handler      |
| angry_customer | Emergency Escalation |
| sales          | Sales Flow           |
| general        | Default Support      |

---

## 🔧 Specialized Handlers

### ⚙️ Technical Support

* Auto troubleshooting steps
* SLA: 2–4 hours
* Outage detection enabled

### 💰 Billing

* Billing portal linking
* SLA: 24 hours

### 😡 Angry Customers

* Immediate escalation
* SLA: 1 hour
* Human alert triggered

### 💬 Sales / General

* No ticket unless necessary
* SLA: 48 hours

---

## 📡 Outage Detection System

Detects network issues in real time:

### Logic:

* Tracks last 30 minutes
* Counts technical issues
* Threshold: 5+ incidents

### If triggered:

* 🚨 Telegram alert sent to NOC team
* Suggests immediate investigation
* Prepares bulk customer notification

---

## 💾 Database Layer (Supabase)

### Tables

#### customers

* phone
* name
* channel
* last_seen

#### conversations

* full message history
* AI response
* sentiment
* issue type
* priority

#### tickets

* status
* category
* SLA tracking
* assignment
* resolution status

---

## 🎫 Ticketing System

Automatically creates tickets when:

* technical issues
* billing issues
* angry customers

### Priority Mapping:

* 🔴 urgent → angry customer / outage
* 🟠 high → technical
* 🟡 medium → billing
* 🟢 low → general/sales

---

## 📣 Escalation System

Triggers instant alerts when:

* angry customer detected
* SLA risk detected
* outage detected

### Sends to Telegram:

* Customer info
* Issue summary
* Priority level
* SLA deadline

---

## 📤 Response System

Replies are automatically sent via:

* WhatsApp API
* Telegram Bot API

### AI Response Rules:

* 2–3 sentences max
* Empathetic tone
* Action-oriented
* Context-aware (memory enabled)

---

## 🔁 Conversation Memory

Stores last 5 messages per user:

* Improves context awareness
* Enables smarter responses
* Maintains conversation continuity

---

## ⏰ SLA Monitoring (Cron Job)

Runs every hour:

### Checks:

* Open tickets
* SLA deadlines
* Overdue cases

### If breached:

* Telegram alert sent
* Includes severity + overdue time

---

## 🛡️ Error Handling System

### 1. OpenAI Failure

* Fallback response
* Logs error
* Continues workflow

### 2. Database Failure

* Still sends reply
* Prevents data loss blocking

### 3. Messaging Failure

* Captures retry data
* Logs delivery failure

---

## 🧪 Tech Stack

* ⚡ n8n (automation engine)
* 🧠 OpenAI GPT (AI brain)
* 🗄️ Supabase (database)
* 💬 WhatsApp Cloud API
* ✈️ Telegram Bot API
* ⏰ Cron scheduler

---

## 🏆 What makes this GitHub-worthy

This project demonstrates:

* Real-world SaaS architecture thinking
* AI + automation integration
* Production-grade workflow design
* Telecom industry simulation
* Scalable support system design

---

## 🚀 Future Improvements

* Voice AI support (Vapi integration)
* CRM integration (HubSpot/Salesforce)
* Multi-language AI responses
* Auto-resolution engine
* Analytics dashboard

---

## 📌 Author

Built as a **portfolio-grade AI automation system** for telecom-grade support operations using n8n + AI.

---

## ⭐ If you like this project

Give it a star and share it — it helps a lot 🚀

---
