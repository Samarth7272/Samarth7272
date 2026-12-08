<a href="https://www.samarthshukla.cv/">
  <img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/hero.svg" alt="Samarth Shukla, Backend and Full-Stack Developer. Visit samarthshukla.cv" width="100%"/>
</a>

<p align="center">
  <a href="https://www.samarthshukla.cv/"><img src="https://img.shields.io/badge/Portfolio-samarthshukla.cv-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b1020"/></a>
  <a href="https://github.com/Samarth7272/Samarth7272/blob/main/resume.pdf"><img src="https://img.shields.io/badge/Resume-View_PDF-818cf8?style=for-the-badge&labelColor=0b1020"/></a>
  <a href="https://www.linkedin.com/in/samarth-shukla-b72003293"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=0b1020"/></a>
  <a href="mailto:samarthworldwide@gmail.com"><img src="https://img.shields.io/badge/Email-Hire_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1020"/></a>
</p>

> [!IMPORTANT]
> **Open to Software Engineer, Backend and Full-Stack roles.** Final-year B.Tech CSE (2027) · Now: Software Developer Intern at Ricoz Innovation · Available for full-time roles.

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/whoami.svg" width="100%" alt="Samarth Shukla whoami card"/>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/impact.svg" width="100%" alt="3 internships, 6 products shipped, 100+ chatbot tests, 3 certifications"/>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 🎯 Why Hire Me

<table>
<tr>
<td width="33%" valign="top">

#### ⚙️ Backend Focused
REST APIs, JWT, OAuth 2.0 and role-based access.

See [CultureBridge](https://github.com/Samarth7272/culturebridge)

</td>
<td width="33%" valign="top">

#### 🤝 Team Ready
3 software internships, with code reviews, API docs and integration testing.

</td>
<td width="33%" valign="top">

#### 🧠 Applied AI
Explainable vision models and voice-driven AI features.

See [DermaScans](https://github.com/Samarth7272/derma_scans)

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 💼 Experience

| When | Role | Impact |
|---|---|---|
| **Nov 2026 – Now** | Software Developer Intern<br/>**Ricoz Innovation** | Backend features from planning to deployment in a remote sprint team: code reviews, debugging, API docs, integration testing |
| **Aug – Nov 2026** | Software Engineer Intern<br/>**LV8 Tech** | Analyzed REST + OAuth 2.0 integrations (NxtWash, QuickBooks Online): token lifecycle and gaps. Designed a multi-tenant mock API on Next.js, TypeScript, PostgreSQL |
| **Jun – Jul 2026** | Python Developer Intern<br/>**Codec Technologies** | Flask/FastAPI chatbot tested on 100+ interactions; sentiment analyzer with Hugging Face and visual reports |

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🌍 CultureBridge
**One API. Web and mobile. Three user roles.**<br/>
Workshop platform with quizzes, progress tracking and certificates.

`Next.js` `Express` `MongoDB` `React Native`

**[▶ Live Demo](https://culturebridge-one.vercel.app/)** · [Code](https://github.com/Samarth7272/culturebridge)

</td>
<td width="50%" valign="top">

### 🔬 DermaScans
**AI that shows what it looked at.**<br/>
Skin image classifier with Grad-CAM heatmaps and rejection of uncertain inputs.

`PyTorch` `FastAPI` `OpenCV`

[Code](https://github.com/Samarth7272/derma_scans)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎙️ Voice Onboarding
**Speak naturally, get structured answers.**<br/>
Fit quiz for Jackie Jeans, powered by Groq AI.

`Next.js` `TypeScript` `Groq AI`

**[▶ Live Demo](https://jackie-jeans-quiz-nine.vercel.app/)** · [Code](https://github.com/Samarth7272/jackie-jeans-quiz)

</td>
<td width="50%" valign="top">

### 📈 Trading Bot
**Signed, validated, logged.**<br/>
Python CLI for Binance Futures Testnet orders.

`Python` `REST API` `HMAC-SHA256`

[Code](https://github.com/Samarth7272/trading-bot-testnet)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 AI Chatbot
**Tested with 100+ interactions.**<br/>
Chatbot backend with SQLite storage.

`Flask` `FastAPI` `SQLite`

[Code](https://github.com/Samarth7272/AI-Powered-Chatbot)

</td>
<td width="50%" valign="top">

### 💬 Sentiment Analyzer
**Text in, visual reports out.**<br/>
Sentiment analysis with Hugging Face models.

`Flask` `MongoDB` `Transformers`

[Code](https://github.com/Samarth7272/AI-Sentimental-Analyzer)

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 🧩 System Design

<details open>
<summary><b>CultureBridge architecture</b></summary>

```mermaid
flowchart LR
    W[Next.js Web] --> API[Express REST API]
    M[React Native App] --> API
    API --> AUTH[JWT and Google Sign-In]
    API --> DB[(MongoDB)]
```

</details>

<details>
<summary><b>DermaScans inference pipeline</b></summary>

```mermaid
flowchart LR
    I[Image] --> F[FastAPI] --> P[Preprocess] --> M[PyTorch Model] --> C{Confident?}
    C -- No --> R[Reject]
    C -- Yes --> G[Result and Grad-CAM]
    G --> L[(JSONL Log)]
```

</details>

<details>
<summary><b>LV8 Tech multi-tenant mock API</b></summary>

```mermaid
flowchart LR
    T1[Tenant A] --> API[Next.js + TypeScript REST API]
    T2[Tenant B] --> API
    API --> OA[OAuth 2.0 token lifecycle]
    API --> PG[(PostgreSQL)]
```

</details>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 🛠️ Tech Stack

<p align="center">
  <a href="https://www.samarthshukla.cv/"><img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/stack.svg" width="100%" alt="Skills: languages, frontend, backend, databases, AI/ML, tools"/></a>
</p>

## 🎓 Education

**B.Tech, Computer Science & Engineering** (2023 – 2027)<br/>
Dr. K. N. Modi Institute of Engineering and Technology, Ghaziabad

## 🏅 Certifications

<p align="center">
  <a href="https://www.udemy.com/certificate/UC-90a11a3a-66b8-43f2-80cc-f875c43921c4/"><img src="https://img.shields.io/badge/Udemy-Complete_SQL_Course_2026-A435F0?style=flat-square&logo=udemy&logoColor=white"/></a>
  <a href="https://www.udemy.com/certificate/UC-09063c47-45ff-40f3-a2d1-dc1b06babcaa/"><img src="https://img.shields.io/badge/Udemy-AI_Engineer_Professional-A435F0?style=flat-square&logo=udemy&logoColor=white"/></a>
  <a href="https://www.udemy.com/certificate/UC-bf2034fb-32c0-4b26-b4c1-e374a7775833/"><img src="https://img.shields.io/badge/Udemy-Docker_Kubernetes_MasterClass-A435F0?style=flat-square&logo=udemy&logoColor=white"/></a>
</p>

<img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/main/assets/divider.svg" width="100%"/>

## 📊 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats-sigma-five.vercel.app/api?username=Samarth7272&show_icons=true&theme=tokyonight&include_all_commits=true&hide=stars&hide_border=true"/>
  <img height="165" src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=Samarth7272&layout=compact&theme=tokyonight&hide_border=true"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Samarth7272/Samarth7272/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" width="100%"/>
</p>

---

<h3 align="center">Looking for a backend-minded engineer who ships? Let's talk.</h3>

<p align="center">
  <a href="https://www.samarthshukla.cv/"><img src="https://img.shields.io/badge/Explore_My_Full_Portfolio-22d3ee?style=for-the-badge"/></a>
</p>

<p align="center">जय श्री राम 🚩</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,100:a78bfa&height=110&section=footer" width="100%"/>
</p>
