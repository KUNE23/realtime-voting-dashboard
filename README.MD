# KPKMI E-Voting Realtime Dashboard

Realtime vote counting dashboard for the Informatics Student President Election 2025/2026.

This website displays live voting results collected from Google Forms and processed through Google Apps Script, then visualized using a Vue.js frontend.

---

## Background

This system was built to provide transparency and realtime vote monitoring during the election process of the Informatics Student Association.

Votes submitted via Google Form are automatically recorded in Google Sheets and processed into realtime statistics.

---

## Features

- Realtime vote count display
- Automatic chart updates
- Integration with Google Forms & Google Sheets
- Lightweight and fast performance
- Responsive layout
- Public transparency of voting results

---

## Technology Stack

Frontend:
- Vue.js (Vite)
- Chart.js / Vue-ChartJS

Backend & Data Processing:
- Google Apps Script
- Google Sheets

Hosting:
- Vercel

---

## System Workflow

1. Voters submit their vote through Google Form.
2. Responses are stored in Google Sheets.
3. Google Apps Script processes and counts the votes.
4. The Vue.js frontend fetches the processed data.
5. Charts update automatically to reflect realtime results.

---

## API Output Example
