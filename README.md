# Appointment Booking Agent — Concept Note

## Overview
An AI agent that handles appointment scheduling via WhatsApp, Telegram, or web. Customers book, reschedule, and cancel appointments through natural conversation. The agent manages calendars, sends reminders, and reduces no-shows.

## Problem
Clinics, salons, consultants, and service providers in East Africa spend hours daily managing appointments manually — phone calls, WhatsApp messages, notebooks. Double bookings happen. Customers forget appointments. Revenue is lost.

## Solution
A configurable booking agent that:
- Lets customers book appointments via natural conversation (WhatsApp/Telegram/web)
- Shows available time slots based on real-time calendar
- Sends automated reminders (24h, 1h before)
- Handles rescheduling and cancellations
- Manages multiple service providers/staff
- Integrates with Google Calendar or works standalone
- Supports mobile money payment for deposits

## Architecture
```
┌─────────────────────────────────────────────┐
│           Appointment Booking Agent           │
├─────────────────────────────────────────────┤
│  Channels        │  Core Engine              │
│  ├─ WhatsApp     │  ├─ LLM Provider (any)    │
│  ├─ Telegram     │  ├─ Calendar Engine        │
│  └─ Web Widget   │  ├─ Reminder Scheduler     │
│                  │  ├─ Conversation Memory    │
│  Config          │  └─ Payment Handler        │
│  ├─ config.yaml  │                           │
│  ├─ services.yaml│  Integrations             │
│  └─ staff.yaml   │  ├─ Google Calendar        │
│                  │  ├─ Mobile Money (MTN/Airtel)│
│                  │  └─ SMS/Email reminders    │
└─────────────────────────────────────────────┘
```

## Tech Stack
- **Runtime:** Node.js
- **LLM:** Any provider (OpenAI, Anthropic, Google, Ollama)
- **Calendar:** Built-in engine + optional Google Calendar sync
- **Channels:** Baileys (WhatsApp), Telegraf (Telegram), Express (Web)
- **Database:** SQLite (appointments, customers, history)
- **Reminders:** node-cron + channel-based notifications
- **Payments:** MTN MoMo API, Airtel Money API (optional)

## Configuration (Developer Flow)
```bash
git clone https://github.com/AiStudioUg/appointment-booking-agent.git
cd appointment-booking-agent
cp .env.example .env
nano config/business.yaml
npm install && npm start
```

### config/business.yaml
```yaml
business:
  name: "Dr. Sarah's Dental Clinic"
  type: "clinic"  # clinic | salon | consultant | custom
  timezone: "Africa/Kampala"
  
working_hours:
  monday:    { open: "08:00", close: "17:00" }
  tuesday:   { open: "08:00", close: "17:00" }
  wednesday: { open: "08:00", close: "17:00" }
  thursday:  { open: "08:00", close: "17:00" }
  friday:    { open: "08:00", close: "17:00" }
  saturday:  { open: "09:00", close: "13:00" }
  sunday:    closed

services:
  - name: "Dental Checkup"
    duration: 30  # minutes
    price: 50000  # UGX
  - name: "Teeth Cleaning"
    duration: 45
    price: 80000
  - name: "Tooth Extraction"
    duration: 60
    price: 150000
  - name: "Consultation"
    duration: 20
    price: 30000

staff:
  - name: "Dr. Sarah"
    services: ["all"]
  - name: "Dr. James"
    services: ["Dental Checkup", "Teeth Cleaning"]

reminders:
  - hours_before: 24
    message: "Reminder: You have a {service} appointment tomorrow at {time} with {staff} at {business}."
  - hours_before: 1
    message: "Your {service} appointment is in 1 hour. See you soon!"

payments:
  require_deposit: true
  deposit_percent: 30
  mobile_money:
    enabled: true
    provider: "mtn"  # mtn | airtel | both
```

## Conversation Flow Example
```
Customer: Hi, I'd like to book a dental checkup
Agent: Welcome to Dr. Sarah's Dental Clinic! 🦷
       I can help you book a dental checkup (30 min, UGX 50,000).
       
       When would you prefer?
       Available this week:
       • Tue Mar 19: 9:00, 10:30, 14:00
       • Wed Mar 20: 8:00, 11:00, 15:30
       • Thu Mar 21: 9:00, 10:00, 14:30

Customer: Tuesday at 10:30
Agent: I have Tuesday March 19 at 10:30 AM with Dr. Sarah.
       
       To confirm, I'll need:
       • Your full name
       • Phone number (for reminders)

Customer: John Mukasa, 0770123456
Agent: ✅ Booking confirmed!
       
       📋 Dental Checkup
       📅 Tue Mar 19, 2026 at 10:30 AM
       👨‍⚕️ Dr. Sarah
       💰 UGX 50,000
       
       You'll receive a reminder 24 hours before.
       To reschedule or cancel, just message me anytime.
```

## Browser Extension
- Embeddable booking widget for websites
- Wizard: enter business details, services, hours
- Generates booking page link shareable on social media
- Dashboard: view/manage all appointments

## File Structure
```
appointment-booking-agent/
├── README.md
├── LICENSE
├── .env.example
├── package.json
├── config/
│   ├── business.yaml.example
│   ├── services.yaml.example
│   └── templates/
│       └── reminders.yaml
├── src/
│   ├── index.js
│   ├── agent/
│   │   ├── core.js
│   │   ├── booking.js        # Booking logic
│   │   ├── calendar.js       # Calendar engine
│   │   ├── reminders.js      # Reminder scheduler
│   │   └── payments.js       # Mobile money
│   ├── channels/
│   │   ├── whatsapp.js
│   │   ├── telegram.js
│   │   └── web.js
│   ├── integrations/
│   │   ├── google-calendar.js
│   │   └── mobile-money.js
│   ├── db/
│   │   └── sqlite.js
│   └── utils/
├── extension/
├── docs/
│   ├── setup.md
│   ├── configuration.md
│   ├── services.md
│   ├── payments.md
│   └── google-calendar.md
└── tests/
```

## Success Metrics
- 80%+ bookings completed without human intervention
- 50% reduction in no-shows (via reminders)
- Setup time < 20 minutes

## Target Users
- Dental/medical clinics
- Hair salons and barbershops
- Fitness trainers and gyms
- Consultants (lawyers, accountants)
- Auto repair shops
- Any appointment-based business
