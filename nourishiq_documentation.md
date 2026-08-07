# 🌿 NourishIQ — Complete Project Documentation

> **AI-Powered Clinical Nutritionist Web App for Indian Diets**
> A full-stack, production-ready application that uses LLMs to analyse blood reports, symptoms, and meals — then provides personalized dietary recommendations rooted in Indian cuisine.

---

## 📸 App UI Preview

![NourishIQ App UI Mockup](C:\Users\sreenidhi\.gemini\antigravity\brain\a348b6f7-e7fc-46ca-9dd0-71dc33148450\app_ui_mockup_1786040344744.jpg)

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack — Every Library & Tool](#2-tech-stack--every-library--tool)
3. [Architecture](#3-architecture)
4. [File-by-File Breakdown](#4-file-by-file-breakdown)
5. [Frontend Deep Dive](#5-frontend-deep-dive)
6. [Backend Deep Dive](#6-backend-deep-dive)
7. [Database Schema](#7-database-schema)
8. [AI Models & Prompting Strategy](#8-ai-models--prompting-strategy)
9. [API Endpoints Reference](#9-api-endpoints-reference)
10. [State Management & Data Flow](#10-state-management--data-flow)
11. [Security & Performance Design](#11-security--performance-design)
12. [Containerization — Docker](#12-containerization--docker)
13. [How to Run the Project](#13-how-to-run-the-project)
14. [Key Design Decisions](#14-key-design-decisions)
15. [Feature Walkthroughs](#15-feature-walkthroughs)

---

## 1. Project Overview

**NourishIQ** is a mobile-first web application that acts as a personal AI clinical nutritionist. It is uniquely designed for the Indian health context — recommending foods like *Palak*, *Rajma*, *Masoor Dal*, *Dates*, and *Pumpkin Seeds* and including prices in Indian Rupees (₹).

### What Problem Does It Solve?
Most nutrition apps are built for Western diets. Indian users struggle to get:
- Recommendations for locally available Indian foods
- Nutritional insights from their standard blood panel results (CBC, B12, Vitamin D, etc.)
- Affordable food suggestions (prices from ₹20–₹100 range)

### Core User Journey
```
Register → Upload Blood Report OR Select Symptoms
        → AI Analysis (Groq LLM)
        → Dashboard (Body Score + Deficiency Rings)
        → Food Recommendations (Indian foods by deficiency)
        → Smart Cart (Add to cart + Cloud Sync)
        → Awareness Cards (Science-backed tips)
        → Chat with AI (Context-aware Q&A)
```

---

## 2. Tech Stack — Every Library & Tool

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **HTML5** | — | App structure and all 6 screens |
| **Vanilla CSS** | — | All styling (2,000+ lines inlined) |
| **Vanilla JavaScript** | ES2020+ | All interactivity and API calls |
| **PDF.js** | 3.11.174 | Renders PDF blood reports to canvas images |
| **Google Fonts** | — | Typography (3 font families) |

### Fonts Used
| Font | Weights | Usage |
|---|---|---|
| **DM Serif Display** | 400 (italic) | Headlines, brand identity |
| **Syne** | 400, 500, 600, 700 | Labels, buttons, navigation |
| **DM Sans** | 300, 400, 500 | Body text, paragraphs |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Node.js** | 18+ | JavaScript runtime |
| **Express.js** | ^4.19.2 | HTTP server & routing |
| **CORS** | ^2.8.5 | Cross-Origin Resource Sharing |
| **dotenv** | ^17.4.2 | Environment variable loading |
| **@supabase/supabase-js** | ^2.104.0 | Supabase database client |

### External Services
| Service | API | Purpose |
|---|---|---|
| **Groq** | REST/OpenAI-compatible | LLM inference (text + vision) |
| **Supabase** | PostgreSQL + REST | User data, sessions, cart persistence |

### AI Models (via Groq)
| Model | Type | Used For |
|---|---|---|
| `llama-3.3-70b-versatile` | Text | Symptom analysis, chat, awareness cards |
| `llama3-70b-8192` | Text | Fallback when primary model fails |
| `meta-llama/llama-4-scout-17b-16e-instruct` | Vision | Blood report image reading, meal photo analysis |

### DevOps
| Tool | Purpose |
|---|---|
| **Docker** | Containerization (node:18-alpine) |
| **Google Cloud Run** | Intended deployment target |

---

## 3. Architecture

![System Architecture](C:\Users\sreenidhi\.gemini\antigravity\brain\a348b6f7-e7fc-46ca-9dd0-71dc33148450\architecture_diagram_1786040333103.jpg)

### High-Level Architecture

```
┌─────────────────────────────────────────────┐
│              USER'S BROWSER                 │
│  ┌─────────────────────────────────────┐   │
│  │      index.html (SPA)               │   │
│  │  - 6 Screens (pages)                │   │
│  │  - 2,274 lines HTML/CSS/JS          │   │
│  │  - PDF.js (CDN)                     │   │
│  │  - localStorage (offline state)     │   │
│  └───────────────┬─────────────────────┘   │
└──────────────────┼──────────────────────────┘
                   │ HTTP/JSON (fetch API)
                   ↓
┌─────────────────────────────────────────────┐
│         EXPRESS.JS SERVER (server.js)       │
│         Port 8080                           │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Middleware:                        │   │
│  │  - cors()                           │   │
│  │  - express.json({ limit: '25mb' }) │   │
│  │  - Content-Security-Policy header  │   │
│  │  - express.static() → index.html   │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Routes:                            │   │
│  │  POST /api/register                 │   │
│  │  POST /api/analyse                  │   │
│  │  POST /api/blood-report             │   │
│  │  POST /api/chat                     │   │
│  │  POST /api/meal-analysis            │   │
│  │  POST /api/awareness                │   │
│  │  POST /api/cart/sync                │   │
│  │  GET  /api/cart/:userId             │   │
│  └────────┬──────────────┬────────────┘   │
│           │              │                 │
└───────────┼──────────────┼─────────────────┘
            │              │
            ↓              ↓
┌──────────────┐   ┌───────────────────────┐
│  GROQ API    │   │   SUPABASE (PostreSQL) │
│              │   │                       │
│  LLaMA 3.3   │   │  Tables:              │
│  70B Text    │   │  - users              │
│              │   │  - sessions           │
│  LLaMA 4     │   │  - cart_items         │
│  Scout Vision│   │  - awareness_cards    │
└──────────────┘   └───────────────────────┘
```

### Data Flow for Symptom Analysis
```
1. User selects symptoms (UI)
2. fetch('/api/analyse', { symptoms, userId })
3. server.js builds LLM prompt with RESPONSE_SCHEMA
4. callGroq() → POST to https://api.groq.com/openai/v1/chat/completions
5. Model returns JSON string
6. Regex extract + JSON.parse()
7. saveSession() → Supabase (non-blocking)
8. Response cached in-memory for 24h
9. return result to frontend
10. populateDashboard(result) → renders UI
```

---

## 4. File-by-File Breakdown

| File | Size | Purpose |
|---|---|---|
| [`index.html`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/index.html) | 97KB / 2,274 lines | Entire frontend — HTML, CSS, JavaScript |
| [`server.js`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/server.js) | 23KB / 545 lines | Express.js backend — all 8 API endpoints |
| [`package.json`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/package.json) | 386B | Node.js project metadata + npm scripts |
| [`supabase_schema.sql`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/supabase_schema.sql) | 5.2KB / 107 lines | Full PostgreSQL schema with RLS policies |
| [`Dockerfile`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/Dockerfile) | 138B / 8 lines | Docker container definition |
| [`.env.example`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/.env.example) | 84B | Template for environment variables |
| [`.dockerignore`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/.dockerignore) | 38B | Docker build exclusions |
| `.gitignore` | 24B | Git exclusions |
| `blueprint.png` | 85KB | Project blueprint image |
| `roadmap.png` | 60KB | Project roadmap image |
| `check_db_local.js` | 550B | Debugging utility to verify DB connection |
| `test_blood_report.pdf` | 2.8KB | Sample PDF for testing blood report feature |
| `package-lock.json` | 37KB | Exact dependency tree (npm lock file) |

---

## 5. Frontend Deep Dive

The entire frontend is a **Single Page Application (SPA)** written in a single `index.html` file — no build step, no framework, no bundler. Everything is in one file for simplicity of deployment.

### Screen Architecture (6 Pages)

The app uses a custom CSS-based page system. Each screen is a `div.page` with `position: absolute` and `left: 100%`. The active page has `left: 0`.

```
div.screen (position: fixed, inset: 0)
├── div.page#s-onboard          (Registration screen)
├── div.page#s-upload-prompt    (Blood report upload prompt)
├── div.page#s-symptom          (Symptom checker + Upload)
├── div.page#s-dashboard        (Analysis results dashboard)
├── div.page#s-food             (Food recommendations)
├── div.page#s-cart             (Shopping cart)
└── div.page#s-awareness        (Science/Tips feed)
```

**Page Transitions** (`goTo(id)` function):
```javascript
function goTo(id) {
  const prev = document.getElementById(current);
  const next = document.getElementById(id);
  prev.classList.remove('active');
  prev.classList.add('prev');    // slides to left: -30%, opacity: 0
  next.classList.remove('prev');
  next.classList.add('active');  // slides to left: 0, opacity: 1
  setTimeout(() => prev.classList.remove('prev'), 400);
}
```
Transition uses CSS: `transition: left .35s cubic-bezier(.4,0,.2,1), opacity .35s ease`

### Design System — CSS Custom Properties

All colors are defined as CSS variables in `:root`:

```css
:root {
  --sage:    #4a7c6f;  /* Primary green — nature/health */
  --sage-lt: #e8f2ee;  /* Sage light background */
  --amber:   #c97d2e;  /* Warmth, streaks, Vitamin D */
  --coral:   #d4614a;  /* Iron, warnings, critical */
  --purple:  #6b5ea8;  /* B12, awareness, featured cards */
  --cream:   #faf8f3;  /* App background */
  --ink:     #1a1a18;  /* Primary text */
  --border:  #e8e6de;  /* Card borders */
}
```

**Border Radius Scale**:
```css
--r-sm: 12px; --r-md: 18px; --r-lg: 24px; --r-xl: 32px;
```

### Nutrient Ring SVG System

Nutrient deficiency levels are shown as animated SVG rings. Each ring is a `<circle>` with `stroke-dasharray` and `stroke-dashoffset`.

The `pctToOffset()` function converts a percentage to a dash offset:
```javascript
function pctToOffset(pct) {
  const v = Math.max(0, Math.min(100, pct || 0));
  return (138.2 * (1 - v / 100)).toFixed(1);
  // 138.2 = circumference of circle with r=22px (2π × 22 ≈ 138.2)
}
```

Rings animate from `138.2` (empty) to target offset over `1.2s` with `cubic-bezier(.4,0,.2,1)`.

### Animation System

**`fadeUp` keyframe** — used on all cards when a page becomes active:
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
/* Each card has staggered animation-delay: .05s, .10s, .15s etc. */
```

**Chat FAB ping animation** — pulsing glow on the floating chat button:
```css
@keyframes fab-ping {
  0%   { box-shadow: 0 0 0 0 rgba(74,124,111,0.4); }
  70%  { box-shadow: 0 0 0 10px rgba(74,124,111,0); }
  100% { box-shadow: 0 0 0 0 rgba(74,124,111,0); }
}
```

### Local State Management

All client-side state is in JavaScript variables + `localStorage`:

```javascript
// In-memory state
let current          = 's-onboard';   // Active page ID
let allFoodsData     = [];            // Foods from last AI result
let cart             = [];            // Cart items (also in localStorage)
let currentUserId    = null;          // UUID from localStorage
let currentSessionId = null;          // Session ID from Supabase
let chatHistory      = [];            // Message history for chat context
let lastDeficiencies = [];            // Deficiency names for chat context

// localStorage keys
const LS_ANALYSIS  = 'nourish_last_analysis';  // Last AI result
const LS_STREAK    = 'nourish_streak';          // Daily streak data
const LS_CART      = 'nourish_cart';            // Cart JSON
const LS_USER      = 'nourish_user';            // User profile
```

**Daily Usage Limit** (rate limiting on the client):
```javascript
function checkDailyLimit() {
  const today = new Date().toISOString().split('T')[0];
  const key = `nourishiq_daily_usage_${today}`;
  let usage = parseInt(localStorage.getItem(key)) || 0;
  if (usage >= 3) { showToast("3 daily analyses used..."); return false; }
  localStorage.setItem(key, usage + 1);
  return true;
}
```

### PDF to Image Conversion (PDF.js)

When a user uploads a PDF blood report, the frontend converts it to a JPEG image using PDF.js, then sends the image to the backend.

```javascript
async function extractBase64ImageFromPDF(dataUrl) {
  const pdfData = atob(dataUrl.split(',')[1]);
  const pdf = await pdfjsLib.getDocument({ data: pdfData }).promise;
  const page = await pdf.getPage(1);
  const viewport = page.getViewport({ scale: 2.0 }); // 2x resolution
  const canvas = document.createElement('canvas');
  canvas.height = viewport.height;
  canvas.width = viewport.width;
  await page.render({ canvasContext: canvas.getContext('2d'), viewport }).promise;
  return canvas.toDataURL('image/jpeg', 0.8); // JPEG at 80% quality
}
```

Why? Because the Groq vision model accepts images, not PDFs. PDF.js renders the first page at 2× resolution for better OCR accuracy.

---

## 6. Backend Deep Dive

[`server.js`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/server.js) is the entire backend — 545 lines of Node.js/Express.

### Server Initialization

```javascript
require('dotenv').config();        // Load .env
const express = require('express');
const cors = require('cors');
const { createClient } = require('@supabase/supabase-js');

const app = express();
const PORT = process.env.PORT || 8080;
const GROQ_KEY = process.env.GROQ_API_KEY;
const GROQ_URL = 'https://api.groq.com/openai/v1/chat/completions';
```

### Middleware Stack (in order)

1. `cors()` — Allows cross-origin requests (needed during development)
2. `express.json({ limit: '25mb' })` — Parses JSON bodies; 25MB limit for base64 images
3. Custom CSP header — Allows inline scripts and external resources
4. `express.static(__dirname)` — Serves `index.html` and all static files

### Groq API Integration

The `callGroq()` function is a thin wrapper over the Groq REST API (which is OpenAI-compatible):

```javascript
async function callGroq({ model, messages, temperature = 0.3 }) {
  const res = await fetch(GROQ_URL, {
    method: 'POST',
    headers: { 
      'Authorization': `Bearer ${GROQ_KEY}`, 
      'Content-Type': 'application/json' 
    },
    body: JSON.stringify({ model, messages, temperature, max_tokens: 2048 })
  });
  if (!res.ok) {
    const err = await res.json().catch(() => ({}));
    throw new Error(err?.error?.message || `Groq HTTP ${res.status}`);
  }
  const data = await res.json();
  return data.choices?.[0]?.message?.content || '';
}
```

**Key parameters**:
- `temperature: 0.2` for structured data (blood reports) — more deterministic
- `temperature: 0.3` for symptom analysis — slight creativity
- `temperature: 0.5` for awareness cards — moderate creativity
- `temperature: 0.7` for chat — conversational tone
- `max_tokens: 2048` — cap on response length

### In-Memory Cache

To avoid redundant API calls for identical symptoms:

```javascript
const responseCache = {};
const CACHE_TTL_MS = 24 * 60 * 60 * 1000; // 24 hours

// Cache check before API call:
const cacheKey = [...symptoms].sort().join('+').toLowerCase();
const cached = responseCache[cacheKey];
if (cached && Date.now() - cached.timestamp < CACHE_TTL_MS) {
  return res.json(cached.data); // Cache hit!
}

// After API call:
responseCache[cacheKey] = { data: result, timestamp: Date.now() };
```

Symptoms are sorted before creating the cache key so `['fatigue', 'hair fall']` and `['hair fall', 'fatigue']` produce the same key.

### Supabase Integration

The server uses the **service role key** (not the anon key) to bypass Row Level Security (RLS) and write on behalf of any user.

```javascript
const supabase = (SB_URL && SB_SVC_KEY)
  ? createClient(SB_URL, SB_SVC_KEY)
  : null;  // Graceful degradation — app works without DB
```

**Graceful fallback**: If Supabase is not configured, all DB operations are skipped. The app still works fully using `localStorage` only.

---

## 7. Database Schema

The Supabase PostgreSQL database has 4 tables:

### `users` table
```sql
CREATE TABLE public.users (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auth_id     UUID UNIQUE,       -- links to Supabase auth.users
  name        TEXT NOT NULL,
  age         INT  CHECK (age > 0 AND age < 150),
  gender      TEXT,
  city        TEXT DEFAULT 'Hyderabad',
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
- `id` is generated client-side (UUID v4) and also stored in `localStorage`
- `auth_id` is for future Supabase Auth integration (currently null)

### `sessions` table
```sql
CREATE TABLE public.sessions (
  id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id      UUID REFERENCES public.users(id) ON DELETE CASCADE,
  symptoms     TEXT[],           -- e.g. ['Always tired', 'Hair fall']
  deficiencies JSONB NOT NULL,   -- full AI result array
  body_score   INT  CHECK (body_score >= 0 AND body_score <= 100),
  tip          JSONB,            -- { title, body }
  source       TEXT DEFAULT 'symptoms',  -- 'symptoms' | 'blood_report'
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
One row per AI analysis. Stores the complete AI output as JSONB.

### `cart_items` table
```sql
CREATE TABLE public.cart_items (
  id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id      UUID REFERENCES public.users(id) ON DELETE CASCADE,
  session_id   UUID REFERENCES public.sessions(id) ON DELETE SET NULL,
  food_name    TEXT NOT NULL,
  emoji        TEXT,
  price        NUMERIC(8,2) NOT NULL,
  qty          INT NOT NULL DEFAULT 1 CHECK (qty > 0),
  deficiency   TEXT,             -- 'Iron', 'Vitamin B12' etc.
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, food_name)   -- one row per item per user
);
```
Cart sync strategy: **delete-all-then-reinsert** (full sync on every change).

### `awareness_cards` table
```sql
CREATE TABLE public.awareness_cards (
  id         UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id    UUID REFERENCES public.users(id) ON DELETE CASCADE,
  session_id UUID REFERENCES public.sessions(id) ON DELETE CASCADE,
  cards      JSONB NOT NULL,     -- array of 3 card objects
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Row Level Security (RLS)

All tables have RLS enabled. Users can only read/write their own data:
```sql
CREATE POLICY "users_own_row" ON public.users
  USING (id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));
```

The server bypasses RLS using the service role key — a standard pattern for server-side Supabase usage.

---

## 8. AI Models & Prompting Strategy

### The Response Schema

The most critical piece of engineering is the **RESPONSE_SCHEMA** — a hardcoded JSON example that tells the LLM exactly what format to output:

```json
{
  "reportType": "Blood Panel",
  "condition": "Iron Deficiency Anemia",
  "deficiencies": [
    {
      "name": "Iron",
      "reason": "...",
      "level": 35,
      "confidence": 88,
      "severity": "Critical",
      "color": "#d4614a",
      "foods": [
        { "name": "Palak (Spinach)", "emoji": "🥬", "benefit": "...", "price": "₹30" }
      ]
    }
  ],
  "warnings": [{ "name": "Tea/Coffee", "reason": "Tannins inhibit iron" }],
  "extractedValues": [{ "marker": "Haemoglobin", "value": "9.2", "unit": "g/dL", ... }],
  "dailyPlan": [{ "meal": "Breakfast", "foods": ["Eggs"], "reason": "..." }],
  "bodyScore": 72,
  "tip": { "title": "...", "body": "..." }
}
```

### SCHEMA_RULES Prompt

After the schema, a `SCHEMA_RULES` string gives strict constraints:
- `level` must be integer 10–90
- `confidence` must be integer 60–99
- Exactly 3 deficiencies per analysis
- Exactly 5 Indian foods per deficiency
- Colors are hardcoded by nutrient type
- "PURE JSON ONLY. No markdown. No code fences."

### JSON Extraction (Regex)

Since LLMs sometimes add preamble text, the server extracts JSON with regex:
```javascript
const match = raw.match(/\{[\s\S]*\}/);   // For objects
const match = raw.match(/\[[\s\S]*\]/);   // For arrays
```

### Fallback Model Strategy

For text endpoints, if the primary model fails, there is an automatic fallback:
```javascript
try {
  raw = await callGroq({ model: 'llama-3.3-70b-versatile', messages });
} catch (e) {
  raw = await callGroq({ model: 'llama3-70b-8192', messages }); // Fallback
}
```

### Vision Model for Blood Reports

The vision endpoint sends a multi-modal message:
```javascript
messages: [{
  role: 'user',
  content: [
    { type: 'text', text: textPrompt },        // Instructions
    { type: 'image_url', image_url: { url: base64DataUrl } }  // Report image
  ]
}]
```

### Blood Report Prompt Engineering

The blood report prompt has multi-condition awareness built in:
```
Step 1 — Detect Report Type:
- Blood/CBC: Iron deficiency focus
- Heart/ECG: Omega-3, low sodium recommendations
- Diabetes/HbA1c: Low glycemic Indian foods (karela, methi)
- Thyroid (TSH/T3/T4): Iodine/selenium focus
- Kidney (Creatinine): Low potassium/phosphorus
- Liver (SGOT/SGPT): Turmeric, amla, beetroot
- Pulmonary: Anti-inflammatory foods
- Unknown: General Indian health tips
```

This single endpoint handles 8+ different medical report types.

---

## 9. API Endpoints Reference

### `POST /api/register`
Registers or updates a user in Supabase.

**Request body:**
```json
{
  "id": "uuid-v4-string",
  "name": "Priya",
  "age": 28,
  "city": "Hyderabad",
  "gender": "Female"
}
```
**Response:** `{ "success": true }`

---

### `POST /api/analyse`
Analyses symptoms and returns 3 nutritional deficiencies.

**Request body:**
```json
{
  "symptoms": ["Always tired", "Hair fall", "Pale skin"],
  "userId": "uuid-v4-string"
}
```
**Response:** Full result object with deficiencies, bodyScore, foods, dailyPlan, tip, warnings.

**Uses**: `llama-3.3-70b-versatile` → fallback `llama3-70b-8192`  
**Cache TTL**: 24 hours (symptoms sorted as cache key)

---

### `POST /api/blood-report`
Analyses a medical report image using vision AI.

**Request body:**
```json
{
  "image": "data:image/jpeg;base64,/9j/...",
  "userId": "uuid-v4-string"
}
```
**Response:** Same schema as `/api/analyse` + `extractedValues` (lab markers).

**Uses**: `meta-llama/llama-4-scout-17b-16e-instruct` (vision model)

---

### `POST /api/chat`
Context-aware chat with deficiency awareness.

**Request body:**
```json
{
  "message": "What Indian foods have high B12?",
  "history": [{ "role": "user", "content": "..." }, { "role": "assistant", "content": "..." }],
  "deficiencies": ["Iron", "Vitamin B12", "Vitamin D"]
}
```
**Response:** `{ "response": "Great question! For B12..." }`

The system prompt includes the user's deficiencies so the AI can personalize every answer.

---

### `POST /api/meal-analysis`
Analyses a meal photo and checks it against the user's deficiencies.

**Request body:**
```json
{
  "image": "data:image/jpeg;base64,/9j/...",
  "deficiencies": ["Iron", "Vitamin B12"]
}
```
**Response:**
```json
{
  "analysis": "This meal appears to be...",
  "nutrients": ["Protein", "Carbohydrates", "Iron"],
  "missing": "Vitamin B12 is not present in this meal",
  "recommendation": "Add eggs or paneer to boost B12 absorption"
}
```

---

### `POST /api/awareness`
Generates 3 science-backed awareness cards.

**Request body:**
```json
{
  "deficiencies": ["Iron", "Vitamin B12"],
  "userId": "uuid",
  "sessionId": "uuid"
}
```
**Response:** Array of 3 card objects with emoji, category, title, body, actionLabel.

**Categories**: `Absorption`, `Timing`, `Food Combo`, `Lifestyle`

---

### `POST /api/cart/sync`
Syncs the full cart to Supabase (delete-then-reinsert).

**Request body:**
```json
{
  "userId": "uuid",
  "sessionId": "uuid",
  "items": [{ "name": "Palak", "emoji": "🥬", "price": "₹30", "qty": 2, "forDeficiency": "Iron" }]
}
```

---

### `GET /api/cart/:userId`
Loads persisted cart from Supabase on login.

**Response:** Array of cart items.

---

## 10. State Management & Data Flow

### Registration Flow
```
handleRegister() →
  generate UUID v4 →
  save to localStorage (LS_USER) →
  POST /api/register (fire-and-forget) →
  updateGreeting() →
  goTo('s-upload-prompt')
```

### Analysis Flow
```
analyseSymptoms() →
  checkDailyLimit() (localStorage rate limit) →
  getSelectedSymptoms() (DOM query) →
  runAnalysis(symptoms) →
    POST /api/analyse →
    result = JSON →
    save to localStorage (LS_ANALYSIS) →
    populateDashboard(result) →
    populateFoodScreen(result) →
    fetchAwareness(deficiencies) →
    goTo('s-dashboard')
```

### Cart Flow
```
addToCart(el, name, price, deficiency, emoji) →
  update cart[] array →
  save to localStorage (LS_CART) →
  syncCartToServer() (fire-and-forget) →
  renderCart() (DOM update)
```

### On App Startup (`window.onload`)
```javascript
window.onload = () => {
  const user = JSON.parse(localStorage.getItem(LS_USER));
  updateStreak();
  renderCart();

  if (user) {
    currentUserId = user.id;
    updateGreeting(user.name, user.email);
    const lastAnalysis = JSON.parse(localStorage.getItem(LS_ANALYSIS));
    if (lastAnalysis) {
      // Restore last analysis from localStorage
      populateDashboard(lastAnalysis);
      populateFoodScreen(lastAnalysis);
      fetchAwareness(lastAnalysis.deficiencies || []);
      goTo('s-dashboard');
    } else {
      goTo('s-symptom'); // First time user
    }
  } else {
    goTo('s-onboard'); // Brand new user
  }
};
```

---

## 11. Security & Performance Design

### Security Measures

| Concern | Approach |
|---|---|
| API Key exposure | GROQ_KEY stored in `.env`, never sent to frontend |
| GROQ key proxied | Frontend never calls Groq directly — goes through Express |
| RLS (Row Level Security) | Supabase tables protected; server uses service role key |
| UUID validation | `isValidUUID()` regex check before any DB write |
| JSON payload limit | `express.json({ limit: '25mb' })` prevents huge uploads |
| Content Security Policy | Custom CSP header set on all responses |

### UUID Validation
```javascript
function isValidUUID(uuid) {
  const regex = /^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
  return regex.test(uuid);
}
```

### Performance Design

| Concern | Approach |
|---|---|
| Groq API cost | 24-hour in-memory cache for identical symptom sets |
| Large image uploads | 25MB JSON limit; JPEG at 80% quality from PDF |
| DB failures | All Supabase writes are non-blocking; app continues on error |
| Font loading | Google Fonts with `display=swap` — no layout shift |
| Animation | CSS `transform` & `opacity` — GPU composited, no layout reflow |
| Page transitions | CSS transition + JS class toggle — no heavy libraries |

---

## 12. Containerization — Docker

The [`Dockerfile`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/Dockerfile) uses a minimal Alpine Linux image:

```dockerfile
FROM node:18-alpine          # Lightweight Alpine base
WORKDIR /app
COPY package*.json ./
RUN npm install --production  # Only production deps (no devDeps)
COPY . .
EXPOSE 8080
CMD ["node", "server.js"]
```

**Key decisions**:
- `node:18-alpine` — minimal image (~100MB vs ~900MB for full Debian)
- `npm install --production` — excludes any dev dependencies
- `EXPOSE 8080` — matches `PORT` env variable

**Build & Run**:
```bash
docker build -t nourishiq .
docker run -p 8080:8080 --env-file .env nourishiq
```

**Designed for Google Cloud Run** — stateless, single port, environment-variable driven.

---

## 13. How to Run the Project

### Prerequisites
- Node.js v18 or higher
- A [Groq API key](https://console.groq.com/) (free tier available)
- (Optional) A [Supabase project](https://supabase.com/) for persistence

### Step 1: Clone and Install
```bash
git clone https://github.com/sreenidhi2545/nourishiq.git
cd nourishiq
npm install
```

### Step 2: Configure Environment
Create a `.env` file in the project root:
```env
PORT=8080
GROQ_API_KEY=gsk_your_groq_api_key_here

# Optional — for database persistence
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGci...
```

> [!NOTE]
> The app works **without** Supabase. All features work using localStorage. Only cloud persistence (cart sync, session history) requires Supabase.

### Step 3: Run
```bash
# Development (auto-reload on file changes)
npm run dev

# Production
npm start
```

Open **http://localhost:8080** in your browser.

### Step 4: Set Up Database (Optional)
In the Supabase dashboard:
1. Go to SQL Editor
2. Paste and run the contents of [`supabase_schema.sql`](file:///c:/Users/sreenidhi/Desktop/1/nourishiq/supabase_schema.sql)
3. Add `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` to your `.env`

---

## 14. Key Design Decisions

### 1. Why Vanilla JS (No React/Vue/Svelte)?
- **No build step** — the entire app is a static HTML file deployable anywhere
- **Instant development** — edit `index.html`, refresh browser
- **Smaller payload** — no framework overhead downloaded by user
- **Simpler deployment** — `express.static()` serves everything

### 2. Why One File (`index.html`)?
- All HTML, CSS, JavaScript in a single file
- Easy to deploy — just one file to serve
- No module system, no imports, no bundling complexity
- Trade-off: 2,274 lines in one file makes it harder to maintain at scale

### 3. Why Express + static() vs a Separate API?
- Express serves BOTH the frontend (as static files) AND the backend API
- Single process, single port, single Docker container
- Avoids CORS complexity in production

### 4. Why Groq (Not OpenAI)?
- **Speed**: Groq uses custom LPU hardware for very fast inference
- **Cost**: Much cheaper than GPT-4-level models
- **Indian context**: LLaMA models can be prompted well for Indian dietary context
- **Vision**: LLaMA 4 Scout supports multi-modal inputs (images)

### 5. Why Supabase (Not Firebase/MongoDB)?
- **PostgreSQL**: Structured schema with proper foreign keys
- **RLS**: Built-in row-level security
- **Service role key**: Easy server-side bypass of RLS
- **Free tier**: Generous free tier for hobbyist projects

### 6. Why localStorage as Primary Source of Truth?
- **Offline-first**: App works without network after first load
- **Speed**: Zero latency for reads (instant restore on refresh)
- **Resilience**: Supabase outages don't affect core UX
- Trade-off: Data tied to one browser/device

---

## 15. Feature Walkthroughs

### Feature 1: User Registration
1. User fills Name, Email, Age, Gender, City
2. `handleRegister()` generates a UUID v4 client-side
3. User object saved to `localStorage` as `nourish_user`
4. `POST /api/register` sent fire-and-forget (non-blocking)
5. User redirected to blood report upload prompt

### Feature 2: Blood Report Analysis
1. User uploads PDF or image
2. If PDF: `extractBase64ImageFromPDF()` renders page 1 via PDF.js to canvas
3. Canvas exported as JPEG base64 data URL
4. `POST /api/blood-report` with base64 image
5. Server sends to LLaMA 4 Scout (vision model) via Groq
6. Multi-step prompt detects report type → extracts markers → generates plan
7. Response parsed, saved to Supabase (`sessions` table) and `localStorage`
8. Dashboard populated with score, rings, daily plan, lab values

### Feature 3: Symptom Checker
1. User taps symptom cards (e.g., "Always tired 😴", "Hair fall 💆")
2. Selected cards highlighted with green border
3. `analyseSymptoms()` collects selected symptom names
4. `checkDailyLimit()` enforces 3 analyses/day limit
5. `POST /api/analyse` → LLaMA 70B → JSON result
6. Same dashboard population as blood report

### Feature 4: Food Recommendations
1. Populated from `result.deficiencies[].foods[]`
2. Filter chips created dynamically per deficiency
3. Each food card has: emoji, name, benefit, price, nutrient tag color
4. Tapping a card calls `addToCart()` with animation

### Feature 5: Smart Cart
1. Cart state: in-memory `cart[]` array + `localStorage`
2. Adding/removing items calls `syncCartToServer()` (fire-and-forget)
3. `renderCart()` rebuilds cart DOM on every change
4. Summary shows subtotal, health points (+8 per item)
5. `placeOrder()` clears cart after "order" animation

### Feature 6: AI Chat
1. Floating chat FAB (💬) with pulsing glow animation
2. Panel slides up from bottom (CSS transform)
3. `sendMessage()` sends message + full chat history + user's deficiencies
4. Backend builds system prompt mentioning deficiencies: `"The user has these deficiencies: Iron, Vitamin B12..."`
5. LLM response appended to chat with animation
6. Enter key also submits message

### Feature 7: Awareness Cards
1. Initially populated with 6 static cards (Iron, B12, Vitamin D, etc.)
2. After AI analysis, `fetchAwareness(deficiencies)` fetches personalized cards
3. `POST /api/awareness` → LLaMA 70B → 3 JSON cards
4. AI cards prepended to static cards
5. Categories: Absorption, Timing, Food Combo, Lifestyle

### Feature 8: Meal Analysis
1. User clicks "Meal Analysis" (camera icon on dashboard)
2. Modal opens with options: Take Photo or Upload
3. User captures/uploads food image
4. `handleMealPhoto()` converts to base64 → `POST /api/meal-analysis`
5. LLaMA 4 Scout analyses what nutrients the meal provides
6. Compares against user's known deficiencies
7. Result shown in modal: nutrients list, missing, recommendation

---

## 📊 Project Statistics

| Metric | Value |
|---|---|
| Total lines of code | ~2,819 (index.html + server.js) |
| Frontend size | 97KB (single file) |
| Backend size | 23KB |
| npm dependencies | 4 production packages |
| API endpoints | 8 |
| Database tables | 4 |
| AI models used | 3 (LLaMA 70B text, LLaMA 3 fallback, LLaMA 4 Scout vision) |
| Screens / pages | 6 |
| Indian food items available | 15+ per deficiency (from AI) |
| CSS variables | 15 (design tokens) |
| Animation types | fadeUp, spin, fab-ping, success-pop, shake |
| Supported report types | 8 (Blood, Heart, Diabetes, Thyroid, Kidney, Liver, Pulmonary, Unknown) |

---

*Documentation generated for NourishIQ v1.0.0 — `https://github.com/sreenidhi2545/nourishiq`*
