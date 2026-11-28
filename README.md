<div align="center">

<img src="assets/header.svg" alt="Muhammad Hafiz" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1000&color=7AA2FF&center=true&vCenter=true&width=700&lines=I+build+full+stack+apps+with+React+%2B+Flask;I+ship+AI+features%3A+RL%2C+RAG%2C+voice+agents%2C+graph+ML;Everything+below+is+live+and+deployed" alt="typing"/></a>

<br/>

<a href="https://hafiz-portfolio-v2.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-hafiz--portfolio--v2-2563eb?style=for-the-badge&logo=vercel&logoColor=white" alt="portfolio"/></a>
<a href="mailto:hafiz12112003@gmail.com"><img src="https://img.shields.io/badge/Email-hafiz12112003%40gmail.com-0f2a63?style=for-the-badge&logo=gmail&logoColor=white" alt="email"/></a>
<a href="https://github.com/Hafiz12112003"><img src="https://img.shields.io/badge/GitHub-Hafiz12112003-060d1f?style=for-the-badge&logo=github&logoColor=white" alt="github"/></a>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## About

B.Tech Information Technology graduate (2025), based in Tamil Nadu, India. I build full stack products end to end, from the database and API to the interface and deployment, and I like adding an AI layer that does real work: reinforcement learning, retrieval, voice agents, graph models.

Open to **fresher / entry-level roles**: Full Stack Developer, Junior Web Developer, AI/ML Engineer.

<img src="assets/divider.svg" alt="" width="100%"/>

## Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### Connect Four AI Arena (flagship)
**A reinforcement-learning agent you can play against, and look inside.**
A PyTorch DQN (84-128-128-7 network, no libraries doing the RL for me) trained to play Connect Four, with three difficulty levels taken from different training checkpoints. Play it as a human, watch it face a Minimax opponent, or pit it against Llama on Groq. A live **AI Brain panel** shows the strongest neurons firing for each move, plus training curves and a leaderboard with head-to-head records. Inference runs on a numpy export of the weights so the backend fits a 512 MB free server.

`PyTorch` `DQN` `Flask` `Socket.IO` `React` `Vite` `Tailwind` `Framer Motion` `Recharts` `Groq`

[Live demo](https://connect4-ai-arena.vercel.app) | [Code](https://github.com/Hafiz12112003/connect4-ai-arena)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### Scout
**Football scouting on a graph database.**
Players, clubs, managers and agents modelled as a Neo4j graph (about 775 players across the Premier League, La Liga, Bundesliga, Ligue 1 and Serie A). Includes a player value model with similar-player search, a Hidden Gems page, a club-to-player Reach finder, and a natural-language scouting assistant powered by Groq.

`Flask` `Neo4j` `React` `Vite` `Tailwind` `d3-force` `Groq`

[Live demo](https://scout-frontend-pblr.onrender.com) | [Code](https://github.com/Hafiz12112003/scout)

</td>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### ShopNest
**E-commerce with an AI shopping assistant.**
RAG pipeline over store FAQs, streaming chat, order tracking through tool calling, and an admin analytics dashboard. Flask backend with 15+ REST APIs and JWT/bcrypt auth.

`Flask` `MongoDB Atlas` `React` `Vite` `Groq` `JWT`

[Live demo](https://shopnest-chatbot.vercel.app) | [Code](https://github.com/Hafiz12112003/shopnest-chatbot)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### VoiceLens
**Call-quality inspector for AI voice agents.**
Rule-based analysis of voice-agent conversations: a call inspector, conversation-lane timeline, rule registry, and a stateless analyze endpoint with a "Try it" workbench. Backend has 250+ tests. Demo runs on hand-written synthetic calls.

`React 19` `Flask` `SQLite` `Recharts` `pytest`

[Live demo](https://voicelens-two.vercel.app) | [Code](https://github.com/Hafiz12112003/voicelens)

</td>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### Signal Stitcher
**Turns scattered feedback into themes.**
Pipeline that ingests GitHub issues and Google Play reviews into one schema, clusters them into themes, and links cross-source evidence in a React viewer.

`Python` `TypeScript` `React`

[Live demo](https://signal-stitcher-nextcloud.netlify.app) | [Code](https://github.com/Hafiz12112003/signal-stitcher)

</td>
</tr>
</table>

<img src="assets/divider.svg" alt="" width="100%"/>

## More Work

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### Account Signal Engine
**Finds at-risk customer accounts and shows its evidence.**
Multi-tenant engine that turns usage, call and CRM signals into findings. SQL detectors plus an LLM correlator return a verdict with cited evidence, a provenance check rejects fabricated or cross-tenant citations, and a human approval queue gates every action. 17 guardrail tests. Built on synthetic data.

`FastAPI` `Postgres` `pgvector` `Redis` `Groq`

[Live demo](https://account-signal-engine.netlify.app) | [Code](https://github.com/Hafiz12112003/account-signal-engine)

</td>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### NexovAI Voice Agent
**A voice agent that books doctor appointments.**
Phone-style call in the browser: the agent checks availability, books and cancels appointments, and reads the caller's spoken phone number back before changing anything. Dashboard shows the live transcript, doctors, slots and appointments.

`Pipecat` `ElevenLabs` `Gemini` `Python` `React` `Vite`

[Code](https://github.com/Hafiz12112003/nexovai-voice-agent)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### AIVOA Complaint Management
**Pharma complaint intake.**
PDF and email ingestion, extraction, a LangGraph workflow and duplicate detection.

`Python` `LangGraph`

[Code](https://github.com/Hafiz12112003/aivoa-complaint-management-system)

</td>
<td width="50%" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### Mini SaaS Template Store
**Template marketplace.**
Full stack store for browsing and buying templates.

`React` `Node` `Express`

[Code](https://github.com/Hafiz12112003/fullstack-intern-task)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<img src="assets/bar.svg" alt="" width="100%"/>

### EyeSight
**Diabetic retinopathy detection.**
Image classification with EfficientNet, ResNet and DenseNet, reaching 90%+ accuracy, served through a React + Flask app.

`TensorFlow` `Flask` `React`

[Code](https://github.com/Hafiz12112003/Eyesight-dr-detection)

</td>
</tr>
</table>

<img src="assets/divider.svg" alt="" width="100%"/>

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=react,vite,js,ts,html,css,tailwind,python,pytorch,flask,fastapi,nodejs,express,mongodb,mysql,postgres,redis,neo4j,aws,docker,git,github,vscode&theme=dark" alt="skills"/>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Hafiz12112003&show_icons=true&hide_border=true&bg_color=060d1f&title_color=7AA2FF&icon_color=2563eb&text_color=C9D6F5&ring_color=2563eb" alt="stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hafiz12112003&layout=compact&hide_border=true&bg_color=060d1f&title_color=7AA2FF&text_color=C9D6F5" alt="languages"/>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## Certifications

AWS Cloud Practitioner | Complete Python Bootcamp (Udemy) | Java Full Stack Training (TNS India Foundation) | Advanced MS Office (Naan Mudhalvan)

<br/>

<div align="center">

**Let's build something. [hafiz12112003@gmail.com](mailto:hafiz12112003@gmail.com)**

<img src="assets/footer.svg" alt="footer" width="100%"/>

</div>
