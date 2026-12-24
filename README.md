<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a5f&height=180&section=header&text=Arash%20Salehkhah&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Senior%20Backend%20Engineer%20%C2%B7%20Payments%20%C2%B7%20Distributed%20Systems%20%C2%B7%20AI%20Agents&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Arash Salehkhah, Senior Backend Engineer: payments, distributed systems, AI agents" />

[![Ask my AI: ask.devarash.icu](https://img.shields.io/badge/Ask%20my%20AI-ask.devarash.icu-6366f1?style=for-the-badge)](https://ask.devarash.icu)
[![Website: devarash.icu](https://img.shields.io/badge/devarash.icu-0f172a?style=for-the-badge&logo=googlechrome&logoColor=white)](https://devarash.icu)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arashsalehkhah)
[![Email: me@devarash.icu](https://img.shields.io/badge/me%40devarash.icu-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:me@devarash.icu)

[![Open to work: remote, contract or full-time, relocation](https://img.shields.io/badge/Open%20to%20work-remote%20%C2%B7%20contract%20or%20full--time%20%C2%B7%20relocation-22c55e?style=flat-square)](https://www.linkedin.com/in/arashsalehkhah)
![Based in Yerevan (UTC+4)](https://img.shields.io/badge/Based%20in-Yerevan%20(UTC%2B4)-334155?style=flat-square)

</div>

Hey, I'm Arash 👋 a backend engineer who likes building things that have to keep working: payments, APIs, infrastructure, and lately a lot of AI agents.

- 🛠️ Right now I'm at [Dragonfruit](https://www.dragonfruitmedia.co/), a YouTube growth agency, as IT Systems & Automations Coordinator: automations in Google Apps Script and Make for a company of 80+ people, and a custom MCP server I built from scratch that connects the team's tools to their AI workflows.
- 🎮 Before that I led the backend of a live gaming platform with real money flowing through it: payments, a creator marketplace, a game launcher, and the tests and monitoring that kept it all running.
- 🤖 I built AI features there too: a live world-building product with sandboxed agents and MCP tools, plus real-time voice and memory for long conversations in an internal tool that hasn't been released.
- 🌐 Earlier I ran my own fleet of Linux servers and wrote networking tools in Go, which is where sluice came from.
- 🔬 On the side I tinker with machine learning: hypergraphs, reinforcement learning and a bit of computer vision.

💬 Curious about my work? Ask my AI at [ask.devarash.icu](https://ask.devarash.icu). It answers from my own notes and shows where each answer came from.

## Stack

<div align="center">

**Backend**

<img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,go,py,fastapi,express&theme=dark" height="40" alt="Backend icons" />

TypeScript · Node.js · NestJS · Go · Python · FastAPI · Express

**Data**

<img src="https://skillicons.dev/icons?i=postgres,redis,mongodb,dynamodb,prisma,mysql&theme=dark" height="40" alt="Data icons" />

PostgreSQL · Redis · MongoDB · DynamoDB · Prisma · MySQL

**Infra & DevOps**

<img src="https://skillicons.dev/icons?i=docker,aws,cloudflare,linux,nginx,githubactions,bash,vercel&theme=dark" height="40" alt="Infrastructure and DevOps icons" />

Docker · AWS · Cloudflare · Linux · Nginx · GitHub Actions · Bash · Vercel

**Frontend & Desktop**

<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,electron&theme=dark" height="40" alt="Frontend and desktop icons" />

React · Next.js · Tailwind CSS · Electron

**ML**

<img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark" height="40" alt="Machine learning icons" />

PyTorch · scikit-learn

</div>

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [rag-me](https://github.com/devarashs/rag-me) · [live](https://ask.devarash.icu)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Postgres and pgvector](https://img.shields.io/badge/Postgres%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Framework-free RAG assistant that answers questions about my work with cited sources. A relevance gate calibrated from measured similarity, injection-resistant prompts, Postgres rate limits on HMAC'd IPs, and an evaluation suite to keep it honest.

</td>
<td width="50%" valign="top">

### [sluice](https://github.com/devarashs/sluice)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TLS, pinned certificates](https://img.shields.io/badge/TLS-pinned-0f172a?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

TCP tunnelling in Go: multiplexed reverse tunnels over TLS with certificate pinning, so many logical connections share one secured link, with Prometheus metrics for throughput and connection health.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [market-lens](https://github.com/devarashs/market-lens)

![Python asyncio](https://img.shields.io/badge/Python%20asyncio-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

Real-time crypto market microstructure: live order books and trades from nine exchanges, normalised into one model and kept healthy through disconnects, rate limits and format changes.

</td>
<td width="50%" valign="top">

### [netforge](https://github.com/devarashs/netforge)

![Go, standard library only](https://img.shields.io/badge/Go-stdlib%20only-00ADD8?style=flat-square&logo=go&logoColor=white)
![Releases: semantic versions from CI](https://img.shields.io/badge/releases-semver%20from%20CI-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Zero-dependency network and security toolkit: X.509 certificate tooling, AES-256-GCM with hand-written PBKDF2, RSA-OAEP, network diagnostics, and authorised load testing. Fully automated semantic-version releases.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Cubby](https://github.com/ZeroNode-Labs/cubby-server)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)

Self-hosted, privacy-first cloud storage on any S3-compatible backend. In development and not yet ready for production use. Built under [ZeroNode Labs](https://github.com/ZeroNode-Labs).

</td>
<td width="50%" valign="top">

### [EC-h-Louvain](https://github.com/devarashs/EC-h-Louvain)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Research: hypergraphs](https://img.shields.io/badge/research-hypergraphs-8b5cf6?style=flat-square)

Experiments in hypergraph community detection: Node2Vec, DeepWalk and hyper2vec embeddings, clustered with k-means, are the starting point for Louvain and h-Louvain. The result: these starts mostly don't help, and in the one case that gains, a much cheaper start does about as well.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [crypto-dono](https://github.com/devarashs/crypto-dono)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

Self-hosted crypto donations for live streams. Viewers pay through NOWPayments; signed payment webhooks are verified, recorded once however often they are retried, and shown as OBS alerts over Server-Sent Events. Also shows Twitch and Kick events.

</td>
<td width="50%" valign="top">

### [Cubby Drive Client](https://github.com/ZeroNode-Labs/cubby-drive-client)

![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

Android file manager for Linux servers over SSH/SFTP, in React Native with a native Kotlin module: queued transfers with retry and resume, a remote text editor, and media streamed straight from the server.

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br />

- [**Reinforcement Learning Playground**](https://github.com/devarashs/implementation-for-stable-baselines3-gym): PPO, DQN and SAC agents across six environments, five from Gymnasium and one from MiniHack, with custom reward shaping.
- [**Facial attribute classification**](https://github.com/devarashs/facial_attribute_classification): PyTorch model combining ResNet-18, a bidirectional LSTM and multi-head attention.
- [**DirectPortForward-Go**](https://github.com/devarashs/DirectPortForward-Go): TCP port forwarder designed for thousands of concurrent connections, the predecessor to sluice.
- [**e-Vision**](https://github.com/ChillHubCore/e-Vision-Server) (2024, archived): online-shop builder with CMS, CRM, a [React admin panel](https://github.com/ChillHubCore/e-Vision-admin-panel) and a [Next.js page builder](https://github.com/ChillHubCore/e-vision-page-builder).

</details>

## Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=devarashs&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" height="165" alt="GitHub activity totals for devarashs" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=devarashs&layout=compact&theme=github_dark&hide_border=true&langs_count=8" height="165" alt="Most used languages in devarashs's repositories" />

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:0f172a&height=100&section=footer" width="100%" alt="Footer wave" />

</div>
