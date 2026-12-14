<div align="center">

# 📊 ACPL Efficiency Recorder

**A Next.js app for warehouse / fulfilment-centre teams to record task times, track efficiency and generate detailed productivity reports.**

<br/>

<img src="https://img.shields.io/badge/Next.js-1e293b?style=for-the-badge&logo=nextdotjs&logoColor=38bdf8" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-1e293b?style=for-the-badge&logo=typescript&logoColor=38bdf8" alt="TypeScript" />
<img src="https://img.shields.io/badge/Google%20Sheets-1e293b?style=for-the-badge&logo=googlesheets&logoColor=38bdf8" alt="Google Sheets" />
<img src="https://img.shields.io/badge/Firebase-1e293b?style=for-the-badge&logo=firebase&logoColor=38bdf8" alt="Firebase" />

</div>

---

## ✨ Features

### Core
- Task submission with start / end times and active-task tracking with estimated completion
- Real-time Google Sheets integration with automatic Firebase backup
- Multi-employee task management; tasks read dynamically from sheet headers, with auto-created columns
- Mobile-responsive design with offline support and a network-status indicator

### Efficiency tracking
- Per-task and overall daily efficiency against a configured schedule
- Break-time handling (lunch and tea breaks deducted), gender-based schedules, overlapping-task detection and first-task in-time detection

### Reporting & configuration
- Consolidated multi-employee report with config vs actual comparison and colour-coded performance
- Multi-format export (PDF, Excel) and task-wise grouping matching the Google Sheet
- Centralised configuration dashboard for task durations

---

## 🚀 Quick start

```bash
# 1. Configure environment
cp .env.example .env.local
# Required: GOOGLE_PROJECT_ID, GOOGLE_PRIVATE_KEY_ID, GOOGLE_PRIVATE_KEY,
#           GOOGLE_CLIENT_EMAIL, GOOGLE_SHEET_ID, NEXT_PUBLIC_FIREBASE_*

# 2. Install and run
npm install
npm run dev
```

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase&theme=dark" alt="Stack" />
</p>
---

<div align="center">

<sub>Built by <b>Bhikan Deshmukh</b> — AI agents · e-commerce automation · dashboards · apps</sub>

<br/><br/>

<a href="mailto:thebhikandeshmukh@gmail.com"><img src="https://img.shields.io/badge/Email-1e293b?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
<a href="https://www.linkedin.com/in/bhikanbeshmukh/"><img src="https://img.shields.io/badge/LinkedIn-1e293b?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
<a href="https://t.me/bhikan_deshmukh"><img src="https://img.shields.io/badge/Telegram-1e293b?style=for-the-badge&logo=telegram&logoColor=38bdf8" alt="Telegram" /></a>
<a href="https://github.com/bhikandeshmukh"><img src="https://img.shields.io/badge/GitHub-1e293b?style=for-the-badge&logo=github&logoColor=38bdf8" alt="GitHub" /></a>

</div>
