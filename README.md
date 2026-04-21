# Intellithon-Project- (AI virtual agent)
# PhysioAgent 🏥

An AI-powered virtual receptionist for physiotherapy clinics, built using **N8N**, **Lovable.dev**, and **OpenAI**.

## Overview

PhysioAgent replaces the manual front-desk scheduling process with an intelligent chat agent. Patients visit the clinic's website, chat with **Agent Maya**, and get their appointments booked instantly — no phone calls, no waiting, no manual entry.

The agent greets patients, checks if they are new or returning, fetches their records from Google Sheets, verifies doctor availability on Google Calendar, books the slot, logs the appointment, and sends a confirmation email — all autonomously in a single conversation.

## Tech Stack

- **Frontend** — Lovable.dev (React chat UI)
- **Automation** — N8N (workflow engine via webhook)
- **AI** — OpenAI GPT (intent detection + conversation)
- **Database** — Google Sheets (doctor + patient records)
- **Calendar** — Google Calendar (slot booking)
- **Notifications** — Gmail (confirmation emails)
