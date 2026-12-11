# 🧠 Lumid AI — Mental Health Practice Platform

> A unified practice management platform that helps mental health professionals manage appointments, payments, patients, and online sessions.

<!-- PROJECT SHOWCASE -->
<p align="center">
<img width="1500" height="1000" alt="image" src="https://github.com/user-attachments/assets/c52ffa3f-95e5-454f-9d87-ff6b8c9ed9fd" />
</p>

<p align="center">
  <strong>Product Engineering · Full-Stack Development · System Architecture</strong>
</p>

---

## ✨ About the Project

**Lumid AI** is a mental-health practice management platform built to simplify the operational side of running a psychology practice.

Every practitioner gets a dedicated booking page where clients can explore available sessions, schedule appointments, and complete payments securely. Practitioners manage their entire workflow through a centralized dashboard.

From booking and payment processing to Google Meet integration and automated reminders, Lumid brings essential practice operations into one cohesive platform.

## 👨‍💻 My Contributions

I worked across the product lifecycle, taking ownership of **product engineering, system architecture, backend development, and frontend implementation.**

- 🏗️ **System Architecture:** Designed the application architecture and backend workflows.
- 💻 **Frontend Engineering:** Developed the practitioner dashboard and public booking experience.
- ⚙️ **Backend Engineering:** Implemented booking, scheduling, payment, and reminder workflows.
- 💳 **Payment Integration:** Integrated Razorpay for UPI and card payments with server-side verification.
- 🔗 **Third-Party Integrations:** Worked on Google Calendar, Google Meet, and notification workflows.
- 🔐 **Security:** Implemented database-level access control, secure backend operations, and payment verification.

## 🚀 Key Features

| Feature | Description |
|---|---|
| 📅 Smart Booking | Practitioner-specific booking pages with session availability and scheduling. |
| 💳 Online Payments | Razorpay integration supporting UPI and card payments. |
| ⏳ Slot Reservation | Temporary slot holds during checkout to prevent conflicting bookings. |
| 🎥 Google Meet | Automated meeting links for confirmed appointments. |
| 🔄 Calendar Sync | Google Calendar integration and availability management. |
| 🔔 Automated Reminders | Appointment reminders and follow-up workflows. |
| 👥 Patient Management | Centralized patient records and appointment history. |
| 📊 Earnings Dashboard | Transaction history, payment tracking, and earnings summaries. |
| 📝 Practice Management | Session notes, follow-ups, waitlists, and daily scheduling. |

## 🛠️ Tech Stack

**Frontend**
- React
- TypeScript
- Vite

**Backend & Database**
- Supabase
- PostgreSQL
- Supabase Edge Functions
- PostgreSQL RLS
- pg_cron

**Integrations & Services**
- Razorpay
- Google Calendar API
- Google Meet
- Gmail / Email
- WhatsApp

**Tools & Infrastructure**
- Zod
- Supabase CLI
- Vercel
- Git & GitHub

## 🏛️ Architecture & Engineering

The platform follows a managed backend architecture using Supabase, with server-side Edge Functions handling operations that require secure business logic or external integrations.

```text
                  CLIENT
                    |
            React + TypeScript
                    |
             Supabase Auth
                    |
          ---------------------
          |                   |
       PostgreSQL        Edge Functions
          |                   |
     RLS Policies       Business Logic
                              |
                 -------------------------
                 |           |           |
              Razorpay     Google      Notifications
                           Calendar
                 |           |
            Webhooks      Google Meet
                 |
          Payment Verification
                 |
         Booking Confirmation
                 |
         Automated Workflows
```

### ⚡ Important Engineering Decisions

- **Reliable booking:** Database-level constraints prevent overlapping active appointments.
- **Payment integrity:** Server-side verification and webhook processing ensure payment state consistency.
- **Secure data access:** Row Level Security isolates each practitioner's data.
- **Atomic state transitions:** Booking updates validate the current state before applying changes.
- **Automated background jobs:** Scheduled jobs handle expired bookings, reminders, and follow-ups.
- **Secret management:** Sensitive credentials remain within secure backend environments.

## 🔐 Security & Reliability

- PostgreSQL Row Level Security (RLS).
- Razorpay webhook signature verification.
- Server-side validation using Zod.
- Secure handling of service-role credentials.
- Encrypted private session notes.
- Rate limiting on public endpoints.
- Audit logging for sensitive operations.
- Idempotent webhook event processing.

## 🧪 Testing

The project includes automated tests for core application logic and backend operations.

- Unit testing for money calculations, dates, schemas, and API operations.
- Database migration and pgTAP testing.
- Payment signature verification.
- Database constraints and access-control testing.
- Edge Function validation.

## 🎯 Project Focus

Lumid AI is built around three core engineering goals:

**Reliability** — Making booking and payment workflows predictable and consistent.

**Security** — Protecting sensitive practitioner and patient information through controlled access and secure backend operations.

**Usability** — Bringing complex practice workflows into a simple, intuitive dashboard.

---

<p align="center">
  <strong>Built with ❤️ for better mental health practice management.</strong>
</p>
