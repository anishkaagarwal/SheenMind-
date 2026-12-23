# Student mental health platform

*Automatically synced with your [v0.app](https://v0.app) deployments*

[![CI](https://github.com/anishkaagarwal/SheenMind-/actions/workflows/ci.yml/badge.svg)](https://github.com/anishkaagarwal/SheenMind-/actions/workflows/ci.yml)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/anishkanpl-gmailcoms-projects/v0-student-mental-health-platform)
[![Built with v0](https://img.shields.io/badge/Built%20with-v0.app-black?style=for-the-badge)](https://v0.app/chat/projects/VZFDTjnjfd0)

## Overview

This repository will stay in sync with your deployed chats on [v0.app](https://v0.app).
Any changes you make to your deployed app will be automatically pushed to this repository from [v0.app](https://v0.app).

> **Disclaimer:** SheenMind is a student project and is not a substitute for professional care. It does not diagnose or treat any condition. If you are in crisis or thinking about harming yourself, contact a helpline or emergency services right away — see [Crisis helplines](#crisis-helplines).

## Features & tech stack

**Features**

- **Self-assessments** — PHQ-9 (depression), GAD-7 (anxiety), Perceived Stress Scale and WHO-5 Well-Being Index, scored in the browser, with helpline numbers shown on high-severity results.
- **Booking** — browse counselors, filter them, and request an appointment slot.
- **Peer support** — find a student mentor and open a chat with them.
- **Chatbot** — SheenConnect, a rule-based companion that answers common questions and surfaces crisis helplines on keywords such as "crisis" or "emergency".
- **Also included** — a dashboard with mood tracking and journaling, and a resources page with a breathing exercise and career guidance.

This is a front-end prototype: counselors, mentors and past scores are sample data, the chatbot uses scripted replies rather than an AI model, and nothing is saved to a server.

**Tech stack**

- [Next.js 14](https://nextjs.org/) (App Router) with React 18 and TypeScript
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [shadcn/ui](https://ui.shadcn.com/) components built on Radix UI, with Lucide icons
- Recharts for the dashboard charts
- pnpm, deployed on Vercel

## Crisis helplines

If you or someone you know needs urgent help:

- **Emergency services (India):** call 112
- **[Tele-MANAS](https://telemanas.mohfw.gov.in/)** — Government of India mental health helpline, free and 24/7: call 14416
- **[iCall](https://icallhelpline.org/)** — counselling helpline run by TISS: call 9152987821
- **Outside India:** find a local helpline at [findahelpline.com](https://findahelpline.com/)

## Run locally

**Prerequisites**
- Node.js 18.17 or later (Next.js 14 requires it; Node 20 LTS recommended)
- pnpm (`npm install -g pnpm`, or `corepack enable`)

**Steps**

```bash
git clone https://github.com/anishkaagarwal/SheenMind-.git
cd SheenMind-
pnpm install
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000). No environment variables are required.

Other scripts: `pnpm build` (production build), `pnpm start` (serve the build), `pnpm lint`.

## Deployment

Your project is live at:

**[https://vercel.com/anishkanpl-gmailcoms-projects/v0-student-mental-health-platform](https://vercel.com/anishkanpl-gmailcoms-projects/v0-student-mental-health-platform)**

## Build your app

Continue building your app on:

**[https://v0.app/chat/projects/VZFDTjnjfd0](https://v0.app/chat/projects/VZFDTjnjfd0)**

## How It Works

1. Create and modify your project using [v0.app](https://v0.app)
2. Deploy your chats from the v0 interface
3. Changes are automatically pushed to this repository
4. Vercel deploys the latest version from this repository
