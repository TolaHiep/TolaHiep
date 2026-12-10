<h1 align="center">
  Hi <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f44b/512.gif" alt="👋" width="35" style="vertical-align:-4px;">, I'm Nguyen Manh Hiep
</h1>

<p align="center">
  <a href="https://nguyenmanhhiep.info"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=800&color=22D3EE&center=true&vCenter=true&width=680&lines=Full-stack+AI+Engineer;LLM+%26+AI+agents+in+real+products;From+idea+to+server%2C+end+to+end;Top+3+overall+%C2%B7+Vietnam+AI+Innovation+Challenge+2026" alt="Full-stack AI Engineer"></a>
</p>

<p align="center"><i>I build production web products for businesses — mostly workflow automation and bringing LLMs and AI agents into daily operations.</i></p>

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

<table border="0" cellpadding="0" cellspacing="16" align="center" width="100%">
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="./assets/lanyard.svg" width="340" alt="Nguyen Manh Hiep: developer ID badge">
    </td>
    <td width="62%" valign="top">
      <h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1fa90/512.gif" alt="🪐" width="28" style="vertical-align:-4px;"> About</h2>
      <p>The night sky behind <a href="https://nguyenmanhhiep.info">my portfolio</a> is built from real data: ESA's Gaia mission and the HYG star catalog. I love astronomy, probably because I like how huge systems run precisely and steadily by their own laws.</p>
      <p>I build software the same way. I take a product from initial idea to production: gathering requirements, designing the architecture, writing both frontend and backend, deploying to servers, and adding LLMs and AI agents where they make a workflow simpler.</p>
      <p>To me, a good system is one that stays stable with real users: clear APIs, consistent data, solid fallbacks when something breaks, and automated tests I can trust on every release.</p>
      <ul>
        <li>💻 Full-stack web · Backend/API · OCR &amp; automation · AI/LLM &amp; agents</li>
        <li>🎓 B.Sc. in Computer Science, Hanoi University of Science and Technology (HUST), 2021 – 2026</li>
        <li>📍 Hoang Mai, Hanoi</li>
      </ul>
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f3c6/512.gif" alt="🏆" width="28" style="vertical-align:-4px;"> Achievements</h2>

<p align="center">
  <img src="https://raw.githubusercontent.com/TolaHiep/portfolio/main/assets/screenshots/senai/third-prize.jpg" width="32%" alt="Third Prize">
  <img src="https://raw.githubusercontent.com/TolaHiep/portfolio/main/assets/screenshots/senai/ai-stars.jpg" width="32%" alt="Vietnam AI Stars Award">
  <img src="https://raw.githubusercontent.com/TolaHiep/portfolio/main/assets/screenshots/senai/all-awards.jpg" width="32%" alt="AI Singapore Award">
</p>

<p align="center"><b>Top 3 overall – Vietnam AI Innovation Challenge 2026</b><br><sub>Third Prize · Vietnam AI Stars Award · AI Singapore Award</sub></p>

Vietnam AI Innovation Challenge 2026 was the first AI-native hackathon in Vietnam, run on real problems from real companies. More than 300 teams entered; ours finished top 3 overall and took two separate awards, from Vietnam AI Stars and AI Singapore.

My part in the competing product: the whole frontend, most of the backend behind it, the real-time meeting room, the translation pipeline, CI/CD and deployment.

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f3af/512.gif" alt="🎯" width="28" style="vertical-align:-4px;"> Selected work</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://smartsale.top"><img src="./assets/smartsale.jpg" width="100%" alt="SmartSale"></a>
      <h3>SmartSale <sub>· 2026</sub></h3>
      <p>Sales software for small Vietnamese shops that puts Zalo chat, orders, calls and livestream selling in one place, with AI that suggests replies and reviews calls.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Small shops juggle five or six tools for chats, orders and calls, so customer info is scattered, replies are slow and orders get duplicated.</p><p><b>Solution.</b> Seven Node.js modules on one PostgreSQL database, sharing one sign-in and one UI. A multi-provider AI gateway suggests replies, scores calls and runs the shop's Facebook Page.</p><p><b>Result.</b> Staff work from one screen and one customer profile. Each shop runs in its own Docker stack on its own subdomain, and CI tests every module before each deploy.</p><p><sub>Node.js · Express · PostgreSQL + pgvector · Redis · Socket.IO · Docker Compose · zca-js · AI gateway (Gemini, OpenAI, Groq…) · RAG · AI agent (tool calling) · Meta Graph API · SIP over WebRTC</sub></p></details>
      <p><a href="https://smartsale.top"><b>Live site →</b></a> &nbsp; <a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://app.senai.online"><img src="./assets/senai.jpg" width="100%" alt="SenAI"></a>
      <h3>SenAI <sub>· 2026</sub></h3>
      <p>Real-time multilingual meeting interpreter (Vietnamese and English by default) that runs on-premise for organisations that must keep data in-house, or on commercial APIs.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Bilingual meetings wait on an interpreter, minutes are written by hand, and many organisations cannot send meeting content to the cloud.</p><p><b>Solution.</b> A LiveKit and Next.js meeting room with its own recognition and translation pipeline per microphone. A fast draft appears at once, then an LLM refines it against a glossary. Runs on-premise.</p><p><b>Result.</b> With the team, from an empty repo to app.senai.online in three weeks. A translation appears about 220ms after the speaker finishes a sentence.</p><p><sub>Next.js 16 · React 19 · TypeScript · FastAPI · PostgreSQL + pgvector · LiveKit · vLLM · Soniox · ElevenLabs · Docker · Nginx</sub></p></details>
      <p><a href="https://app.senai.online"><b>Live site →</b></a> &nbsp; <a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/TolaHiep/asc-farm"><img src="./assets/asc-farm.jpg" width="100%" alt="ASC Farm"></a>
      <h3>ASC Farm <sub>· 2026</sub></h3>
      <p>Farm production management for two groups who work in very different conditions: a web app for managers and a PWA for field workers.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Field work was assigned and confirmed on paper and by text in places with weak signal, so managers could not verify it.</p><p><b>Solution.</b> A Frappe backend generates tasks step by step and assigns them to team leads. Workers use a PWA to photograph finished work with GPS, even offline.</p><p><b>Result.</b> Every finished task carries a photo with GPS and a watermark. Data syncs when signal returns, with nothing lost or duplicated.</p><p><sub>React 18 · Vite · TypeScript · Tailwind v4 · Leaflet + Esri · Frappe v15 · MariaDB · Redis · Docker Compose</sub></p></details>
      <p><a href="https://github.com/TolaHiep/asc-farm"><b>Source →</b></a> &nbsp; <a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://nguyenmanhhiep.info/#work"><img src="./assets/ely-finance.jpg" width="100%" alt="Ely Finance"></a>
      <h3>Ely Finance <sub>· 2026</sub></h3>
      <p>A personal finance assistant on Telegram for people who are not good with money: it gets to know you through an interview, builds a plan for you, logs spending from bank receipts on its own and checks in every evening about the day.</p>
      <details><summary>View details</summary><p><b>Problem.</b> People new to money management drop expense apps because of manual entry, and generic advice does not fit their situation.</p><p><b>Solution.</b> A Telegram bot in plain Python that runs on Gemini or Claude through function calling. It reads bank receipts and notifications, interviews the user to build a personal plan, and does all money math in code.</p><p><b>Result.</b> Runs 24/7 on an AWS Lightsail server shared with SenAI and SmartSale. Spending is logged automatically without duplicates, and the model never does arithmetic itself.</p><p><sub>Python 3.12 (stdlib) · SQLite · Telegram Bot API · Gemini (Vertex AI) · Claude on Amazon Bedrock · Function calling · Google Search grounding · Embeddings · IMAP · iOS Shortcuts · PWA · AWS Lightsail + systemd · Tailscale</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nguyenmanhhiep.info/#work"><img src="./assets/smartform.jpg" width="100%" alt="Smart Form"></a>
      <h3>Smart Form <sub>· 2026</sub></h3>
      <p>My HUST graduation project: a phone app that turns a paper form into a fillable one, fills it from your personal profile and exports Word or PDF. Forms come from a photo, a built-in template library, or AI drafting from a description.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Government forms make people copy the same personal details by hand, form after form.</p><p><b>Solution.</b> A React Native (Expo) app photographs a paper form, Gemini rebuilds it as a fillable form on a FastAPI server, and the app fills it from an encrypted profile and exports Word or PDF.</p><p><b>Result.</b> Gemini 3.1 Flash-Lite handles a form in about 10 seconds, with F1 0.894 and no dangerous errors on a 392-field evaluation set.</p><p><sub>React Native · Expo SDK 58 · Expo Router · Python · FastAPI · MongoDB · Gemini (Vertex AI) · Structured output · Mistral OCR · python-docx · LibreOffice · pypdfium2 · openpyxl · Fernet + scrypt</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Notarex <sub>· 2026</sub></h3>
      <p>Digitises the notary office workflow: from a photo of a document to a filled Word form, with a human review step in between.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Staff typed dozens of fields from document photos into Word forms by hand, and every office uses its own set of forms.</p><p><b>Solution.</b> Admins upload a Word template and declare each field. AI OCR extracts the data with prompts built from that setup, staff review it, then export Word.</p><p><b>Result.</b> A new document type needs only configuration, no developer. The queue retries stuck jobs so no case gets stranded.</p><p><sub>Next.js 14 · TypeScript · FastAPI · SQLAlchemy async · PostgreSQL 16 · Celery · Redis · MinIO · OnlyOffice · Docker</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Automated ad spend statements <sub>· 2026</sub></h3>
      <p>Fills daily Meta ad spend into the accountants' statement files, reconciles it and pushes it to the POS, for a group of e-commerce brands (Nutricos).</p>
      <details><summary>View details</summary><p><b>Problem.</b> Every day, accounting copied the spend of hundreds of Meta campaigns into statement files by hand, then reconciled it and keyed it into the POS.</p><p><b>Solution.</b> A Windows app and a Google Sheets control panel pull spend from Meta, read each campaign name and fill the right tab and row. Uncertain rows are highlighted yellow with a reason.</p><p><b>Result.</b> Accounting presses Fill and reviews the yellow rows, saving about 3 hours of manual entry a day.</p><p><sub>Node.js · Google Apps Script · Google Sheets API · Meta Marketing API · Pancake POS API · Google OAuth · C# WinForms</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Pancake Translator <sub>· 2026</sub></h3>
      <p>A Chrome extension that lets sales staff on Pancake translate foreign customers' text and voice messages into Vietnamese, translate their replies back, and send each translation to a Telegram team for checking (Nutricos).</p>
      <details><summary>View details</summary><p><b>Problem.</b> Sales staff could not read customers' Khmer texts and voice notes. The old version misheard audio and kept AI keys on each staff machine.</p><p><b>Solution.</b> A Chrome extension adds a Translate button under every message. A Cloudflare Worker holds the AI keys, calls the models and sends translations to a Telegram team for checking.</p><p><b>Result.</b> Sales see a translation right under each message without leaving Pancake. Revoking one code stops that person immediately.</p><p><sub>JavaScript · Chrome Extension MV3 · Cloudflare Workers · Cloudflare D1 · Gemini (Vertex AI) · ElevenLabs · Telegram Bot API · GitHub Actions</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>LexiPet <sub>· 2026</sub></h3>
      <p>A desktop vocabulary app: a pet wanders across your screen, now and then asks you a word that is due for review, then gets out of the way.</p>
      <details><summary>View details</summary><p><b>Problem.</b> Working people rarely open a flashcard app, yet review works best right before you forget.</p><p><b>Solution.</b> A Tauri and Svelte app with a pet on the screen that asks the words due for review, scheduled by FSRS. Data lives in SQLite, so learning works offline.</p><p><b>Result.</b> Review happens right on the work screen, with no app to open and no network needed. The Windows installer is packaged.</p><p><sub>Tauri 2 · Svelte 5 · TypeScript · SQLite · ts-fsrs · Supabase Edge Functions · Gemini API · Vitest</sub></p></details>
      <p><a href="https://nguyenmanhhiep.info/#work">Read the technical detail →</a></p>
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f6e0_fe0f/512.gif" alt="🛠️" width="28" style="vertical-align:-4px;"> What I work with</h2>

<p align="center"><i>From idea to server, end to end</i></p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,svelte,tauri,nodejs,python,fastapi&perline=8" alt="Application"><br>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,supabase,redis,docker,nginx,githubactions,linux&perline=8" alt="Data and delivery">
</p>

<p align="center"><b>AI & LLM:</b> Claude / Claude Code · ChatGPT · Gemini · Prompt design · Context engineering · Structured output · AI workflows · RAG (pgvector) · vLLM self-hosting · AI agents (function calling) · Speech APIs (Soniox, ElevenLabs)</p>
<p align="center"><sub>Tauri 2 (desktop) · REST APIs · WebSocket · pgvector · MariaDB · MinIO · CI/CD (GitHub Actions) · Testing (pytest / UAT) · VPS + systemd + TLS</sub></p>

<img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%">

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f4ca/512.gif" alt="📊" width="28" style="vertical-align:-4px;"> GitHub analytics</h2>

<p align="center">
  <img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=TolaHiep&theme=tokyonight" alt="Profile details">
  <img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=TolaHiep&theme=tokyonight" alt="Most commit language">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=TolaHiep&theme=tokyonight&hide_border=true&background=0D1117&ring=7042F8&fire=22D3EE&currStreakLabel=22D3EE&sideLabels=B49BFF&dates=9D97C7" alt="GitHub streak">
</p>

<p align="center">
  <img src="https://trophy.ryglcloud.net/?username=TolaHiep&theme=tokyonight&title=-Stars,-Issues,-Reviews,-PullRequest&column=5&no-frame=true&no-bg=true&margin-w=6&cache_seconds=86400" alt="GitHub trophies">
</p>

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f47e/512.gif" alt="👾" width="28" style="vertical-align:-4px;"> Contribution space shooter</h2>

<p align="center">
  <img src="https://raw.githubusercontent.com/TolaHiep/TolaHiep/output/game.gif" alt="A spaceship shooting down my contribution graph">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/TolaHiep/TolaHiep/output/profile-3d-contrib/profile-night-rainbow.svg" alt="My contributions as a 3D city">
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

<h2><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f680/512.gif" alt="🚀" width="28" style="vertical-align:-4px;"> Contact for work?</h2>

I'm looking for Full-stack AI Engineer, Software Engineer or AI Application / AI Agent Engineer roles where I can work on a product from technical design through deployment and operations.

<p align="center">
  <a href="https://nguyenmanhhiep.info"><img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1fa90/512.gif" width="48" alt="Portfolio"></a>&nbsp;
  <a href="https://linkedin.com/in/hiepnm2003"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn"></a>&nbsp;
  <a href="https://github.com/TolaHiep"><img src="https://skillicons.dev/icons?i=github" alt="GitHub"></a>&nbsp;
  <a href="mailto:Hiep.work@outlook.com"><img src="https://img.icons8.com/color/48/microsoft-outlook-2019.png" width="48" alt="Email"></a>
</p>

<p align="center">
  <a href="https://nguyenmanhhiep.info">nguyenmanhhiep.info</a> · <a href="mailto:Hiep.work@outlook.com">Hiep.work@outlook.com</a> · <a href="https://linkedin.com/in/hiepnm2003">linkedin.com/in/hiepnm2003</a><br>
  <a href="https://raw.githubusercontent.com/TolaHiep/portfolio/main/assets/NguyenManhHiep_SE_CV.pdf">CV EN</a> · <a href="https://raw.githubusercontent.com/TolaHiep/portfolio/main/assets/NguyenManhHiep_SE_CV_VI.pdf">CV VI</a>
</p>
