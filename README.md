# Muhammad Usama
### AI Systems Engineer & Full-Stack Automation Architect

Engineering production AI pipelines, macOS native applications, full-stack web platforms, and automated business operations.

---

## Core Focus Areas

- **AI & Speech Pipelines:** On-device speech recognition, CoreML diarization, multi-pass LLM document extraction, and Model Context Protocol (MCP) servers.
- **Full-Stack & Cloud Architecture:** Next.js 16 (App Router), TypeScript, PHP / Laravel, Supabase, PostgreSQL, Prisma, and serverless edge deployments.
- **macOS Desktop Engineering:** Swift 6, SwiftUI, ScreenCaptureKit, Apple SpeechAnalyzer, Python desktop daemons (rumps, PyObjC).
- **Automation & Integrations:** Browser extensions (Chrome MV3), CRM workflows (GoHighLevel), automated scheduling systems, and high-volume data scraping pipelines.

---

## Featured AI & Automation Systems

### 1. SK Note Taker
- **Architecture:** Local-first macOS desktop application + TypeScript MCP server + Supabase cloud sync + LAN web review client
- **Technologies:** Swift 6, SwiftUI, ScreenCaptureKit, Apple SpeechAnalyzer, FluidAudio CoreML, Node.js, Supabase, Codex CLI
- **What was built:**
  - Botless, coexistence-safe mic and system audio capture.
  - On-device speech transcription and real-time FluidAudio speaker diarization (Speaker 1..N separation).
  - Automatic meeting detection across Zoom, Microsoft Teams, Google Meet, Slack, and Discord.
  - Ephemeral Codex CLI integration for intelligent action item extraction and meeting summarization.
  - Model Context Protocol (MCP) server enabling AI assistants to query meeting history, transcripts, and action items.

### 2. Whisp (System-Wide Voice-to-Prompt & Dictation)
- **Architecture:** System-wide macOS daemon + Whisper inference engine + LLM style formatter + accessibility paste injector
- **Technologies:** Python 3.12, Whisper (Groq cloud API + bundled offline whisper.cpp), Rumps, PyObjC, Accessibility APIs
- **What was built:**
  - Global hotkey listener allowing instant voice dictation across any desktop application.
  - Dual-engine transcription: local offline inference with bundled `whisper-cli` and ultra-low-latency Groq cloud API.
  - AI post-processing layer that cleans transcripts, removes verbal fillers, and formats text into structured AI prompts.
  - Direct keyboard event simulation and clipboard injection at the active cursor position.

### 3. GMaps Lead Scraper & Prospect Qualifier
- **Architecture:** Chrome MV3 extension + DOM harvesting pipeline + prospect qualification engine + CSV export
- **Technologies:** JavaScript (Vanilla ES Modules), Chrome Extension MV3, IndexedDB, Node.js Test Runner
- **What was built:**
  - High-throughput Google Maps lead extraction engine with tile-based coordinate coverage.
  - Multi-factor prospect scoring engine evaluating reviews, contact data completeness, website status, and metadata.
  - Automated review intelligence parser and structured data export pipeline.

### 4. ClaudePilot (Codex & Claude Usage Monitor)
- **Architecture:** macOS menu bar application + LaunchAgent background monitor
- **Technologies:** Python 3.12, Rumps, macOS LaunchAgent
- **What was built:**
  - Real-time tracking of API token consumption, cost rollups, and rate limits for Claude and Codex.

---

## Enterprise & Legal Document Automation

### 1. Estate Planning Form Application & Document Engine
- **Architecture:** PHP MVC platform + Dompdf & PHPWord renderers + MySQL relational schema + HIPAA audit engine
- **Technologies:** PHP 8, MySQL, Dompdf, PHPWord, Bootstrap/Tailwind, Apache/Nginx
- **What was built:**
  - 11-section structured legal questionnaire with real-time saving and senior-friendly inline editing.
  - Automated generation of complex legal documents (Wills, Revocable Living Trusts, Powers of Attorney, Healthcare Directives) in PDF and DOCX formats.
  - Dynamic conditional clause rendering based on marital status, minor children, special needs beneficiaries, and successor trustees.
  - Spouse account linking, secure multi-tenant document vault, role-based access control, and cryptographic audit logs.

### 2. TrustUs Legal Platform
- **Architecture:** Laravel core engine + Next.js client portal + Fathom call audio extraction + document parity test suite
- **Technologies:** Laravel, Next.js, TypeScript, Tailwind CSS, PostgreSQL, Python Parity Engine
- **What was built:**
  - End-to-end intake and legal document automation platform for estate planning practices.
  - Audio transcription and LLM extraction pipeline converting recorded client consultation calls into structured case files.
  - Interactive seekable HLS audio player with multi-clip evidence attribution per intake field.
  - Comprehensive document parity engine verifying conditional legal clause rendering against golden templates.

### 3. Oregon Wills and Trust Planning (OWATP Platform)
- **Architecture:** Laravel scheduling API + Next.js responsive frontend + GoHighLevel two-way synchronization
- **Technologies:** Laravel, Next.js, Tailwind CSS, Supabase, GoHighLevel API
- **What was built:**
  - Multi-calendar appointment booking and consultation scheduling engine.
  - Automated two-way synchronization with GoHighLevel CRM pipelines, custom fields, and email/SMS confirmation sequences.

### 4. scale.law Automation Engine
- **Architecture:** Next.js 16 landing engine + Gemini AI content generator + Supabase database + GoHighLevel delivery workflows
- **Technologies:** Next.js 16, TypeScript, Tailwind CSS, Supabase, Gemini AI, GoHighLevel API
- **What was built:**
  - White-label marketing automation and delivery engine built for law firm marketing agencies.

---

## Data Platforms & Productivity Products

### 1. Multi-Calendar Booking Platform
- **Architecture:** Full-stack Next.js web application + Prisma ORM + PostgreSQL + Google Calendar OAuth integration
- **Technologies:** Next.js 16, React 19, TypeScript, PostgreSQL, Prisma 6, NextAuth v5, Google Calendar API
- **What was built:**
  - Self-hosted Calendly alternative supporting unlimited calendars, custom time slots, buffers, and blackout windows.
  - High-precision availability calculation engine preventing double-booking across local reservations and Google Calendar events.

### 2. AI Finance & Expense Management Dashboard
- **Architecture:** Next.js progressive web app + Supabase real-time database + Gemini AI analytics assistant
- **Technologies:** Next.js, React, Tailwind CSS, Framer Motion, Supabase PostgreSQL, Google Gemini AI SDK
- **What was built:**
  - Real-time expense, income, and savings tracking with multi-device cloud synchronization.
  - Conversational AI assistant analyzing spending habits and suggesting budget optimizations.

### 3. Atlas Job Intelligence Pipeline & Live Dashboard
- **Architecture:** Hourly scraping engine + Supabase PostgreSQL transaction pooler + Next.js live dashboard + auto-apply runner
- **Technologies:** Python, Next.js, Supabase Postgres, Vercel Serverless, Tailwind CSS
- **What was built:**
  - Automated job scraper and filtering pipeline collecting and categorizing remote opportunities.
  - Fast search and filtering dashboard with live database updates.
  - Event-driven auto-apply planner matching job descriptions with specialized resume profiles.

---

## Technical Stack & Competencies

| Category | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, Swift, Python, PHP, SQL, HTML/CSS |
| **Frontend Frameworks** | Next.js (App Router), React 19, Tailwind CSS v4, Framer Motion |
| **Backend & APIs** | Node.js, Express, Laravel, REST, GraphQL, Server-Sent Events (SSE), WebSockets |
| **Desktop & Native** | Swift 6 / SwiftUI, ScreenCaptureKit, Apple SpeechAnalyzer, CoreML, PyObjC |
| **Databases & Stores** | PostgreSQL, Supabase, MySQL, Prisma ORM, IndexedDB |
| **AI & LLMs** | Model Context Protocol (MCP), Whisper, Google Gemini, OpenAI Codex, Claude API |
| **DevOps & Tooling** | Git, GitHub CLI, GitHub Actions, Vercel, Docker, macOS LaunchAgents |

---

## Connect

- **GitHub:** [https://github.com/Usama309](https://github.com/Usama309)
- **Email:** email.musama@gmail.com
- **Phone:** +1 315 553 5700
