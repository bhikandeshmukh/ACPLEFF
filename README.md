<p align="center"><img src="assets/header.svg" width="100%" alt="ACPL Efficiency Recorder — A Next.js app for warehouse / fulfilment-centre teams to record task times, track efficiency and generate detailed productivity reports." /></p>

<div align="center">

**A Next.js app for warehouse / fulfilment-centre teams to record task times, track efficiency and generate detailed productivity reports.**

<br/>

<img src="https://img.shields.io/badge/Next.js-ea580c?style=for-the-badge&logo=nextdotjs&logoColor=fff7ed" alt="Next.js" />
<img src="https://img.shields.io/badge/TypeScript-ea580c?style=for-the-badge&logo=typescript&logoColor=fff7ed" alt="TypeScript" />
<img src="https://img.shields.io/badge/Google%20Sheets-ea580c?style=for-the-badge&logo=googlesheets&logoColor=fff7ed" alt="Google Sheets" />
<img src="https://img.shields.io/badge/Firebase-ea580c?style=for-the-badge&logo=firebase&logoColor=fff7ed" alt="Firebase" />

</div>

<img src="assets/divider.svg" width="100%" alt="" />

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

<img src="assets/divider.svg" width="100%" alt="" />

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

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase&theme=light" alt="Stack" />
</p>

<p align="center"><img src="assets/footer.svg" width="100%" alt="" /></p>
