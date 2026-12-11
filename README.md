# 🌱 carbone — Carbon Footprint Companion for India

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue)
![AI Powered](https://img.shields.io/badge/AI-UnoRouter-blueviolet)
![Security](https://img.shields.io/badge/Security-Hardened-brightgreen)
![Accessibility](https://img.shields.io/badge/WCAG-AA_Compliant-brightgreen)
![Local First](https://img.shields.io/badge/Architecture-Local--First-success)

### Track • Understand • Reduce

An India-first carbon footprint awareness platform that helps individuals understand, track, and reduce their environmental impact through personalized insights, local benchmarks, actionable recommendations, and an AI-powered sustainability advisor.

**Built for CircuitFeed Build Series 001 — Powered by UnoRouter.**

</div>

---

## 🏆 Hackathon Submission

| Detail | Information |
|---|---|
| Hackathon | CircuitFeed Build Series 001 |
| Powered By | UnoRouter |
| Project | carbone — Carbon Footprint Companion for India |
| Category | Sustainability / Climate Tech / AI |
| AI Integration | Gemini 2.5 Flash via UnoRouter |
| Submission Type | Existing project enhanced with UnoRouter integration |

### About This Submission

carbone is an India-first sustainability platform designed to make carbon footprint awareness practical and accessible.

For CircuitFeed Build Series 001, carbone integrates **UnoRouter** to power its AI sustainability advisor, EcoBot. This allows users to interact with an AI assistant for personalized sustainability guidance, India-specific recommendations, and practical ways to reduce their environmental impact.

The project combines a functional sustainability platform with AI-assisted guidance to turn environmental awareness into everyday action.

**Hackathon:** [CircuitFeed Build Series 001](https://www.circuitfeed.tech/hackathon/build-with-unorouter)

---

## 🎯 Problem Statement

Understanding personal carbon emissions is often difficult. Generic calculators may provide a number, but people still need help understanding where their emissions come from and what they can realistically do to reduce them.

This is especially relevant in India, where transportation, electricity consumption, food habits, and purchasing behavior vary considerably.

### How carbone Addresses the Problem

| Challenge | carbone Solution |
|---|---|
| Understand Carbon Footprint | Emission breakdowns, benchmarks, trends, and analytics |
| Track Carbon Footprint | Activity logging across transport, energy, food, and shopping |
| Reduce Carbon Footprint | Personalized recommendations and reduction actions |
| Personalized Insights | AI-powered EcoBot sustainability advisor |
| Carbon Awareness | India-specific sustainability education and benchmarks |

---

## ✨ Features

### 📊 Dashboard

Gain a complete understanding of your environmental impact.

- Total carbon footprint overview
- Emission category breakdown
- Visual analytics and charts
- National benchmark comparison
- Quick sustainability insights

### 📝 Activity Tracker

Track daily activities that contribute to emissions.

Categories include:

- 🚗 Transport
- ⚡ Home Energy
- 🍽️ Food
- 🛍️ Shopping

### 📈 Insights

Understand long-term behavior and trends.

- 6-month emissions trend
- Eco-score calculation
- Peak emission day analysis
- Historical performance tracking

### 🎯 Actions

Turn awareness into measurable improvements.

- 30+ sustainability recommendations
- Difficulty-based filtering
- Commitment tracking
- Practical reduction strategies

### 🤖 EcoBot — AI Sustainability Advisor

EcoBot is an AI-powered sustainability companion using **Gemini 2.5 Flash through UnoRouter**.

Users can interact with EcoBot to receive:

- Personalized sustainability guidance
- India-specific recommendations
- Low-carbon alternatives
- Practical emission reduction suggestions
- Context-aware sustainability assistance

The UnoRouter integration connects the application to its AI model, making conversational sustainability guidance part of the overall carbon-tracking experience.

---

## 🔌 UnoRouter Integration

UnoRouter powers the AI functionality behind EcoBot.

Instead of treating AI as a separate chatbot, carbone incorporates AI assistance into a platform focused on a specific real-world problem: reducing individual carbon footprints.

### Integration Overview

| Component | Role |
|---|---|
| carbone | Sustainability platform and user interface |
| EcoBot | AI sustainability advisor |
| UnoRouter | AI API routing and model access |
| Gemini 2.5 Flash | Language model powering AI responses |

### Request Flow

```mermaid
flowchart TD
    A[User interacts with EcoBot] --> B[Application AI request]
    B --> C[UnoRouter API]
    C --> D[Gemini 2.5 Flash]
    D --> E[AI-generated sustainability guidance]
    E --> F[EcoBot displays response]
```

### Why UnoRouter?

- Integrates AI capabilities into a real-world application.
- Provides access to the language model powering EcoBot.
- Makes personalized sustainability assistance possible.
- Connects conversational AI with practical environmental actions.

The integration is focused on making AI useful within the product rather than adding AI simply for demonstration.

---

## 🏗️ Architecture

```mermaid
flowchart LR

    subgraph Client
        A[Dashboard]
        B[(Local Storage)]
        C[Server Function]

        A --> B
        A --> C
    end

    subgraph Server
        D[Zod Validation]
        E[Rate Limiter]
        F[PII Scrubber]
        G[Secure Fetch Wrapper]

        D --> E
        E --> F
        F --> G
    end

    subgraph AI
        H[UnoRouter API]
        I[Gemini 2.5 Flash]
        H --> I
    end

    C --> D
    G --> H
    I --> G
```

### Architecture Highlights

- Local-first design
- Privacy-focused storage
- Server-side AI access
- Input validation and sanitization
- PII protection before AI processing
- Abuse prevention through rate limiting

---

## 🏆 Evaluation Criteria Mapping

CircuitFeed Build Series 001 evaluates projects on UnoRouter integration, usefulness, originality, and execution.

### 1. UnoRouter Integration — 30%

carbone integrates UnoRouter into its AI sustainability advisor.

- UnoRouter API integration
- Gemini 2.5 Flash model access
- AI-powered EcoBot functionality
- Practical AI application within a real-world product

### 2. Usefulness — 30%

carbone addresses a real environmental awareness problem.

Users can:

- Understand their carbon footprint.
- Track everyday emission-producing activities.
- Compare their impact against benchmarks.
- Discover practical ways to reduce emissions.
- Receive personalized sustainability guidance.

### 3. Originality — 20%

carbone combines carbon tracking, India-specific sustainability insights, and conversational AI in one platform.

Rather than functioning as a simple carbon calculator, it connects tracking, analysis, recommendations, and AI assistance into a single experience.

### 4. Execution — 20%

The project focuses on a usable and structured application.

Its implementation includes:

- Modular application architecture
- Local-first activity tracking
- Dedicated dashboard and insights
- AI-powered sustainability assistance
- Input validation and security measures
- Accessibility considerations
- Automated testing

---

## 🔐 Security

Security is implemented using a defense-in-depth approach.

### API Key Protection

The UnoRouter API key should remain server-side and must never be exposed to the client.

- Server-only access
- Environment variable management
- Secret Manager compatible deployment

### Input Validation

Requests pass through:

- Zod schema validation
- Type-safe parsing
- Request sanitization

### PII Protection

Sensitive information is removed before AI processing.

Protected identifiers:

- Aadhaar numbers
- PAN numbers
- Email addresses
- Phone numbers

### Rate Limiting

Per-IP protection:

```text
20 requests per minute
```

Helps prevent:

- Abuse
- Prompt flooding
- Resource exhaustion

### XSS Protection

User-generated content is sanitized before rendering.

### Resource Protection

Secure fetch wrapper includes:

- 10-second timeout
- 2 MB response limit
- Request cancellation support

### Security Threat Matrix

| Threat | Mitigation |
|---|---|
| API Key Exposure | Server-side secret management |
| Prompt Abuse | Request rate limiting |
| PII Leakage | Automatic PII scrubbing |
| XSS | Input sanitization |
| Invalid Requests | Zod validation |
| Resource Exhaustion | Timeout and payload limits |

---

## ⚡ Efficiency

### Local-First Architecture

Most user data remains on-device.

Stored locally:

- Activities
- Goals
- Dashboard state
- Progress tracking

Benefits:

- Instant loading
- Reduced network usage
- Offline resilience
- Better privacy

### Performance Optimization

React optimizations include:

- useMemo
- useCallback
- Efficient state management

### Lightweight Frontend

- Tailwind CSS v4
- SVG assets
- Minimal dependencies
- Optimized bundle size

### Network Efficiency

Only AI interactions require server communication.

Tracking and analytics calculations execute locally.

---

## 🧪 Testing

Multiple layers of automated testing ensure reliability.

### Unit Testing

Verifies:

- Carbon calculations
- Emission factors
- Edge cases
- Boundary conditions

### Property-Based Testing

Uses fast-check to validate:

- Mathematical invariants
- Non-negative emissions
- Consistency guarantees

### Accessibility Testing

Automated accessibility validation using:

- vitest-axe

### Security Testing

Verifies:

- Sanitization behavior
- Validation logic
- Rate limiting functionality

### Test Coverage Areas

| Area | Status |
|---|---|
| Carbon Calculations | ✅ |
| Edge Cases | ✅ |
| Property-Based Tests | ✅ |
| Accessibility Tests | ✅ |
| Security Validation | ✅ |

---

## ♿ Accessibility

Target Standard:

**WCAG 2.1 AA**

### Accessibility Features

#### Semantic HTML

Uses proper landmarks:

```html
<main>
<nav>
<section>
<aside>
```

#### Screen Reader Support

- Descriptive ARIA labels
- Accessible chart descriptions
- Landmark navigation

#### Keyboard Navigation

- Fully keyboard accessible
- Visible focus indicators
- Logical tab order

#### Reduced Motion Support

Respects:

```css
prefers-reduced-motion
```

#### Accessibility Validation

Tested using:

- vitest-axe
- Manual keyboard navigation checks

---

## 🇮🇳 India-First Design

Unlike generic carbon footprint calculators, carbone is designed specifically for Indian users.

### Localized Benchmarks

Includes:

- Indian electricity emission factors
- Indian lifestyle assumptions
- Average Indian carbon footprint benchmarks

### Localized Recommendations

EcoBot provides:

- India-specific sustainability alternatives
- Local transportation suggestions
- Practical low-carbon lifestyle improvements

---

## 🧰 Technology Stack

| Category | Technology |
|---|---|
| Frontend | React 19 |
| Language | TypeScript |
| Router | TanStack Start |
| Styling | Tailwind CSS v4 |
| Charts | Recharts |
| Testing | Vitest |
| Accessibility Testing | vitest-axe |
| Property Testing | fast-check |
| AI Routing | UnoRouter |
| AI Model | Gemini 2.5 Flash |
| Deployment | Google Cloud Run |

---

## 📂 Project Structure

```text
src/
├── components/
├── routes/
├── hooks/
├── lib/
│   ├── ecobot.functions.ts
│   ├── rate-limit.ts
│   ├── pii-scrub.ts
│   └── input-sanitizer.ts
├── utils/
│   └── carbonCalc.ts
├── types/
└── __tests__/
```

---

## 🚀 Local Setup

### Prerequisites

- Node.js 22+

### Install Dependencies

```bash
npm install
```

### Configure Environment

Create a `.env` file:

```bash
cp .env.example .env
```

Add your UnoRouter API key:

```env
UNOROUTER_API_KEY=your_unorouter_api_key_here
```

### Start Development Server

```bash
npm run dev
```

Application will run at:

```text
http://localhost:5173
```

### Run Tests

```bash
npm run test
```

### Run Linter

```bash
npm run lint
```

---

## ☁️ Deployment to Google Cloud Run

### Enable Required Services

```bash
gcloud services enable artifactregistry.googleapis.com run.googleapis.com
```

### Deploy

```bash
gcloud run deploy carbone \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars=NODE_ENV=production \
  --update-secrets=UNOROUTER_API_KEY=UNOROUTER_API_KEY:latest
```

### Secret Management

Store your UnoRouter API key securely in Google Secret Manager under:

```text
UNOROUTER_API_KEY
```

before deploying.

---

## 🌍 Impact

carbone transforms carbon awareness into meaningful action.

Users can:

- Measure their environmental impact.
- Understand major emission sources.
- Track sustainable habits.
- Receive personalized AI guidance.
- Make informed low-carbon decisions.

By combining accessibility, privacy, AI-powered recommendations, and India-specific sustainability insights, carbone helps individuals build more environmentally conscious lifestyles.

---

## 🔮 Future Scope

Potential improvements include:

- More detailed regional emission benchmarks across India.
- Additional sustainability datasets.
- Expanded personalized reduction plans.
- More advanced historical analytics.
- Further AI-assisted sustainability features.

---

## 📜 License

Licensed under the MIT License.

---

<div align="center">

### 🌱 Built for India. Designed for Sustainability.

**A CircuitFeed Build Series 001 submission, powered by UnoRouter.**

Helping individuals understand, track, and reduce their carbon footprint through simple actions and personalized insights.

</div>
