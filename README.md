<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=Tejas%20Rai&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Python%20Backend%20Engineer%20%7C%20Automation%20%7C%20Full-Stack&descAlignY=58&descColor=a78bfa&animation=fadeIn" width="100%"/>

</div>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-tejasrai09-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tejasrai09/)
[![Email](https://img.shields.io/badge/Email-tejasrai191@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tejasrai191@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=tejasrai09&style=for-the-badge&color=7c3aed&label=PROFILE+VIEWS)](https://github.com/tejasrai09)

</div>

---

## ⚡ Who Am I

```python
class TejasRai:
    def __init__(self):
        self.role        = "Python Backend Engineer"
        self.location    = "India 🇮🇳"
        self.education   = "M.Tech, IIT Guwahati"
        self.experience  = "2+ years building production systems"
        self.philosophy  = "Automate everything. Ship fast. Break nothing."

    def what_i_do(self):
        return [
            "Turn 24-hour manual processes into 5-minute pipelines",
            "Build internal tools that 500+ people actually use",
            "Design systems that save teams hours every single week",
            "Ship full-stack products end-to-end, independently",
        ]

    def currently(self):
        return {
            "building"  : "3-month DSA + System Design interview prep",
            "learning"  : "AWS Solutions Architecture + Docker",
            "posting"   : "#DeveloperDetox journey on LinkedIn",
            "goal"      : "Senior Backend Engineer @ a top-tier company",
        }
```

---

## 🏆 Impact by the Numbers

<div align="center">

| 🕐 Time Saved | 👥 Users Served | ⚙️ Systems Built | 🏢 Business Units |
|:---:|:---:|:---:|:---:|
| **21+ hrs → 5 min** | **600+ employees** | **12 production apps** | **5 departments** |
| Per quarter, brokerage pipeline | Travel management system | Across 2 companies | Collaborated across |

</div>

---

## 🚀 Production Projects

> These are not tutorial projects. Every one of these was built for a real business, used by real teams, solving real problems.

<details>
<summary><b>🔶 Reckoner Automation Tool (RAT)</b> — Mutual Fund data processing</summary>

**Problem:** Financial analysts manually copied data from Kotak AMC reports into estimation workbooks every month — across 40+ fund categories, 100+ schemes, multiple financial metrics.

**Built:** A full-stack Flask app with an Excel automation engine that extracts returns (1Y/3Y/5Y/10Y), Sharpe Ratio, Alpha, Beta, Standard Deviation, YTM, Duration, and rating allocations — then auto-populates the internal workbook.

**Stack:** `Python` `Flask` `Pandas` `openpyxl` `Bootstrap`

**Impact:** Eliminated hours of monthly manual data entry. Single upload → instant download.

</details>

<details>
<summary><b>🔶 Critical Parameter Monitoring System (CPMS)</b> — Industrial IoT Dashboard</summary>

**Problem:** Power and sugar plants tracked critical operational parameters manually across disconnected systems. No central visibility. No real-time alerts.

**Built:** Real-time monitoring dashboard with OPC polling integration, Socket.IO broadcasting, threshold-based alerting (Normal / Critical / No Data), historical trend graphs, and bulk tag management.

**Stack:** `React` `TypeScript` `Node.js` `Express` `MySQL` `Socket.IO` `OPC Polling`

**Impact:** Centralized live monitoring across multiple plant environments. Operators get instant critical alerts instead of discovering problems hours later.

</details>

<details>
<summary><b>🔶 ATLAS — Enterprise Travel Management System</b></summary>

**Problem:** Corporate travel approvals at a 600+ employee company ran entirely on emails and Excel sheets. No tracking, no audit trail, no visibility.

**Built:** Full-stack travel platform with multi-role workflows (employee → manager → POC → vendor), multi-city itineraries, real-time chat, PDF export, automated email notifications, and **Gemini AI integration** for travel policy assistance.

**Stack:** `React` `TypeScript` `Node.js` `Express` `MongoDB` `TailwindCSS` `Gemini AI` `Nodemailer`

**Impact:** Replaced fragmented email chains with a structured, auditable digital workflow for the entire organization.

</details>

<details>
<summary><b>🔶 CRM Data Processing Automation</b></summary>

**Problem:** Daily CRM data had to be manually compiled from 3 systems — Shilpi, Meon, and Redoos. 2.5 hours every single day. High error rate.

**Built:** Automated ETL pipeline with upload interface, data cleaning, validation, merging logic, and standardized CSV export.

**Stack:** `Python` `Flask` `Pandas` `MySQL`

**Impact:** Daily prep time reduced from **2.5 hours → under 5 minutes**. That's ~50 hours saved per month.

</details>

<details>
<summary><b>🔶 MF Processing & Reconciliation Engine</b></summary>

**Problem:** Uploaded mutual fund scheme files had inconsistent naming and missing trail commission values. Simple lookups fail because "Kotak Bluechip" and "Kotak Blue Chip Fund - Direct" are the same scheme to humans but different strings to code.

**Built:** Fuzzy matching engine that normalizes scheme names, replaces known abbreviations, matches against MySQL records, fills missing trail values, and generates month-on-month brokerage comparison reports.

**Stack:** `Python` `Flask` `Pandas` `MySQL` `FuzzyWuzzy`

**Impact:** Automated data enrichment for financial records that couldn't be solved with simple string matching.

</details>

<details>
<summary><b>🔶 NISM Compliance Portal</b></summary>

**Problem:** NISM certification compliance was tracked in spreadsheets. Upcoming expiries were missed. No audit trail. HR had no real-time visibility.

**Built:** Full compliance portal — OTP-based auth, certificate upload, multi-level approval workflows, Excel bulk import, and analytics dashboard (compliance rate, expiring soon, department-wise breakdown).

**Stack:** `React` `TypeScript` `Node.js` `Express` `MySQL` `Nodemailer`

**Impact:** Replaced spreadsheet chaos with an auditable system. Compliance teams can now see exactly who is at risk, weeks in advance.

</details>

<details>
<summary><b>🔶 Claim Reimbursement System (ClaimEase)</b></summary>

Built end-to-end reimbursement workflow: claim submission → manager → HR → accounts. Includes OTP auth, document uploads, draft saving, PDF generation, email notifications, and admin override capabilities. **Stack:** `Node.js` `Express` `MongoDB` `JWT` `Puppeteer` `Nodemailer`
</details>

<details>
<summary><b>🔶 GannaApp — Sugar Mill Operations Platform</b></summary>

Domain-specific platform for sugar mill planning: cane intake calculations, dispatch planning, maturity analysis, forecasting, simulations. Multi-tenant architecture with organisation-level data separation. **Stack:** `TypeScript` `React` `Express` `MySQL` `Vite`
</details>

<details>
<summary><b>🔶 Adventz NewsFeed — Business Intelligence Aggregator</b></summary>

Internal news aggregation platform filtering articles from Moneycontrol, ET, Business Standard using a curated keyword library — sugar, fertilizers, finance, infrastructure, Adventz group companies. Delivered decision-relevant news to leadership in a newspaper-style dashboard. **Stack:** `Node.js` `Express` `EJS` `RSS Parser` `Cheerio`
</details>

<details>
<summary><b>🔶 Brokerage Data Processing Tool</b></summary>

Web-based automation for quarterly mutual fund brokerage processing. Automatic scheme matching, validation, comparison across months. **Reduced quarterly processing from 21+ hours to minutes.** **Stack:** `Python` `Flask` `Pandas` `openpyxl` `MySQL`
</details>

---

## 🛠️ Tech Stack

<div align="center">

**Backend & Automation**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-FF6B35?style=for-the-badge&logo=fastapi&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**Databases**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

**Data & Automation**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![OpenPyXL](https://img.shields.io/badge/openpyxl-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=tejasrai09&show_icons=true&theme=midnight-purple&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=a78bfa&text_color=ffffff"/>

<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tejasrai09&layout=compact&langs_count=8&theme=midnight-purple&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=ffffff"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=tejasrai09&theme=midnight-purple&hide_border=true&background=0d1117&ring=a78bfa&fire=a78bfa&currStreakLabel=a78bfa)](https://git.io/streak-stats)

</div>

---

## 🎯 Currently: 3-Month Developer Detox

> *"AI has become the cheat code. And cheat codes kill the fun."*

I'm running a public **#DeveloperDetox** challenge — 3 months of building everything from scratch, no shortcuts.

- 📌 **150+ LeetCode problems** — DSA from first principles  
- 📌 **System Design** — URL shorteners to distributed systems  
- 📌 **AWS** — hands-on, not just theory  
- 📌 **Weekly LinkedIn updates** — honest progress, not just wins  

Follow the journey → [linkedin.com/in/tejasrai09](https://www.linkedin.com/in/tejasrai09/)

---

## 🤝 Let's Connect

I'm actively looking for **senior backend / full-stack roles** — ideally remote with international teams.

If you're building something interesting in fintech, developer tools, or automation — let's talk.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tejasrai09/)
[![Email](https://img.shields.io/badge/Send_a_Mail-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tejasrai191@gmail.com)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=100&section=footer" width="100%"/>

*"Build things that matter. Ship things that work. Keep learning."*

</div>
