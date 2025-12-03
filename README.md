# 📊 AutoGen SheetInsight
**Powered by AutoGen + OpenAI**

🌐 **[View Live Application](https://ai-ag-sheet-insight.vercel.app)**

> **Transform raw Google Sheets data into actionable intelligence. Connect your metrics, funnels, or revenue data and get AI-powered insights, trend analysis, and experiment recommendations—in seconds.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![AutoGen](https://img.shields.io/badge/AutoGen-Multi--Agent-purple.svg)](https://microsoft.github.io/autogen/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

AutoGen SheetInsight is an intelligent data analysis platform that uses a **multi-agent AutoGen workflow** to:

1. **Extract Your Data** — Connect any Google Sheet and fetch your metrics, funnels, or revenue data
2. **Analyze Patterns** — Identify trends, anomalies, and statistical insights automatically
3. **Generate Insights** — Get plain-English explanations of what's happening in your data
4. **Suggest Experiments** — Receive actionable A/B test ideas and growth experiments based on your data

All in a single, beautiful interface with real-time streaming and no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Multi-Agent Analysis**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, data-driven insights
- **4 Specialized Agents** — DataExtractor, Stats, Insight, and Experiment agents working together
- **Live Streaming** — Watch agents analyze your data in real-time with progress indicators
- **Custom Prompts** — Focus the analysis on what matters most to you

### 📊 **Rich Data Visualizations**
- **Metrics Dashboard** — Key KPIs at a glance with trend indicators
- **Animated Charts** — Interactive trend and anomaly visualizations (Recharts + Framer Motion)
- **Anomaly Detection** — Automated spike/drop detection with severity ratings
- **Growth Rate Calculations** — Automatic period-over-period comparisons

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions, no page reloads
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Micro-Animations** — Framer Motion for delightful interactions

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🎯 **Multi-Agent Analysis** | 4 specialized AI agents collaborating on your data |
| 📈 **Trend Detection** | Automatic identification of growth patterns and regressions |
| 🔍 **Anomaly Detection** | AI-powered spike, drop, and outlier identification |
| 🧪 **Experiment Suggestions** | Data-driven A/B test and growth experiment ideas |
| 📄 **Export Options** | PDF reports, JSON data, CSV downloads |
| 📋 **Copy to Clipboard** | Quick sharing of analysis results |
| 🎬 **Live Streaming** | Real-time agent progress with SSE |
| 🗂️ **Multiple Sheets** | Combine data from multiple Google Sheets |
| ✍️ **Custom Prompts** | Focus analysis on specific metrics or questions |
| 📜 **Analysis History** | View and compare past analyses |
| ⚡ **Rate Limiting** | Redis-based request throttling |
| 📅 **Scheduled Analysis** | Automate recurring data analysis |
| 💾 **Persistent Storage** | Supabase for jobs, Redis for caching |
| 🎉 **Demo Mode** | Try it instantly with sample SaaS metrics data |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 15** | React 19 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Framer Motion** | Smooth animations |
| **Recharts** | Data visualizations |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **AutoGen** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent analysis |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **Google Sheets API** | Data extraction |
| **OpenAI API** | GPT-4.1-mini for analysis |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│           Google Sheet ID + Range + Custom Focus            │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  AUTOGEN WORKFLOW                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │    Data      │  │    Stats     │  │   Insight    │      │
│  │  Extractor   │──│    Agent     │──│    Agent     │      │
│  │  (Sheets)    │  │  (OpenAI)    │  │  (OpenAI)    │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│                                             │               │
│                                    ┌────────▼────────┐      │
│                                    │   Experiment    │      │
│                                    │     Agent       │      │
│                                    │   (OpenAI)      │      │
│                                    └────────┬────────┘      │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Executive Summary (markdown)                             │
│  • Top-Level Metrics (4-8 KPIs)                             │
│  • Trends (2-4 with growth rates)                           │
│  • Anomalies (1-3 with severity)                            │
│  • Experiment Ideas (3-5 actionable tests)                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Your Sheet ID** — Find it in your Google Sheets URL
2. **Specify the Range** — e.g., `Sheet1!A1:F100`
3. **Add Custom Focus (Optional)** — "Focus on churn rate" or "Analyze MRR growth"
4. **Choose Analysis Mode** — Standard, Advanced (multi-agent), or Multi-Sheet
5. **Run Analysis** — Watch the agents work their magic
6. **Explore Results** — Metrics, trends, anomalies, and experiments

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Executive Summary** | AI-generated narrative of key findings |
| **Top-Level Metrics** | Key KPIs extracted from your data (MRR, conversion rates, etc.) |
| **Trends** | Growth patterns and regressions with percentage changes |
| **Anomalies** | Unusual spikes or drops with severity ratings |
| **Experiments** | Actionable A/B tests and growth ideas with hypotheses |

### Analysis Modes

| Mode | Description |
|------|-------------|
| **Standard** | Single sheet analysis with streaming |
| **Advanced** | Full multi-agent orchestration with detailed outputs |
| **Multi-Sheet** | Combine data from multiple sheets (append, join, aggregate) |

### Pro Tips

- **Use specific ranges** — Smaller ranges analyze faster
- **Include headers** — First row should be column names
- **Custom prompts are powerful** — "Focus on week-over-week growth in column C"
- **Try demo mode first** — See sample SaaS metrics without connecting a sheet
- **Export results** — Download PDF reports for stakeholders

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes
- 🖥️ **System** — Follows OS preference

### Analysis Options
- **Custom Prompts** — Focus on specific metrics or questions
- **Merge Modes** — Append, join, or aggregate multiple sheets
- **Streaming Toggle** — Real-time updates or batch results

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Analysis Time | ~10-20 seconds |
| Frontend Bundle | ~131 kB (playground) |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |
| Rate Limit | 10 requests/minute |

---

## 🛡️ Security

- ✅ No sheet data stored permanently (ephemeral processing)
- ✅ API rate limiting (Redis token bucket)
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Service account for Sheets API (no user credentials)

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — AutoGen multi-agent workflows, OpenAI GPT-4.1
- ⚛️ **Modern React** — Next.js 15, React 19, Server Components
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, monitoring
- 📊 **Data Engineering** — Google Sheets API, data processing pipelines
- 🔐 **Security** — Rate limiting, input validation, secrets management

---

## 🙏 Acknowledgments

- **[AutoGen](https://microsoft.github.io/autogen/)** — Multi-agent AI framework
- **[OpenAI](https://openai.com/)** — GPT-4.1 API
- **[Google Cloud](https://cloud.google.com/)** — Sheets API
- **[Supabase](https://supabase.com/)** — Database & auth
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components
- **[Recharts](https://recharts.org/)** — Data visualizations
- **[Framer Motion](https://www.framer.com/motion/)** — Animations

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://ai-ag-sheet-insight.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
