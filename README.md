<h1 align="center">Hi 👋, I'm Kevin Gracia Orejuela</h1>

<p align="center">
  <b>Technical Lead · Mobile &amp; AI agents</b><br/>
  <i>PhD student in software engineering (UCLM, Spain) · Veneto, Italy 🇮🇹 · from Ecuador 🇪🇨</i>
</p>

<p align="center">
  <a href="https://orcid.org/0009-0005-0308-4873"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
</p>

## 🚀 About me

I lead mobile teams and build apps end to end, with a focus on how they behave in production. Lately I've been exploring on-device intelligence: models that run privately on the phone, with no server round trip.

- 📱 **Mobile:** React Native and native iOS &amp; Android, scalable app architecture, video playback
- ⚡ **Production:** stability, performance and security, with close attention to crash rates
- 📈 **Growth:** analytics, attribution, notifications, ads and monetization
- 🧠 **AI:** coding agents and their evals, MCP, and local models (Apple Intelligence on the phone, Ollama on the Mac)
- 🔬 **Research:** published on real-time communication; now a PhD student in software engineering

## ⭐ Featured project: [MobaDex](https://github.com/kevingo710/mobadex)

A React Native app built on Clean Architecture that I use as a testbed for AI engineering. Changes are proposed by coding agents and only accepted when automated checks pass: types, lint, tests, architecture rules and a secret scan. Code, not the model, decides when a change is done.

I compared two setups on the same 4 tasks:

| Setup       | Who does the work                                                                              | Pass | Total cost | Time         |
| ----------- | ---------------------------------------------------------------------------------------------- | ---- | ---------- | ------------ |
| Claude only | Claude does everything                                                                         | 4/4  | $3.71      | 2.4 min/task |
| Hybrid      | A local model writes the code; Claude plans, tests, reviews and takes over if it gets stuck | 4/4  | $0.49      | 23 min/task  |

It is a small test on one machine, but it shows the trade-off: the hybrid is much cheaper and about ten times slower.

Every run is recorded in Neo4j so it can be inspected afterwards. [Live demo](https://kevingo710.github.io/mobadex/) · [Benchmarks](https://github.com/kevingo710/mobadex/blob/master/docs/benchmarks.md)

<a href="https://github.com/kevingo710/mobadex"><img src="https://raw.githubusercontent.com/kevingo710/mobadex/master/docs/media/agent-graph.gif" width="560" alt="Run graph in Neo4j: pipeline steps, model routes and a run with an escalation"/></a>

## 🧩 Side projects

Small things I build in my own time, for myself and the people around me.

- 🇮🇹 **[Italiano per te](https://italianoperte.app)** (App Store, Ecuador only): my final project for the CPIA course, after moving from Ecuador to Italy. I turned my notes for the CILS B1 exam into an iPhone app, so classmates could review in 10 minutes a day, with help in Spanish.
- ⌚ **Forja** (in development): a training app for obstacle and trail races that reads Apple Watch data and proposes changes to each session. Daily coaching runs on device; planning with Claude is opt-in.
- 📲 **[scriptable-toolkit](https://github.com/kevingo710/scriptable-toolkit)**: iOS scripts for Scriptable, like a spoken morning briefing I trigger from Shortcuts.

## 🔬 Research

> Gracia Orejuela, K. J., Gorozabel Bazurto, M. B., &amp; Chango Sailema, W. G. (2024). **Long polling, websockets y server-sent events: comunicación para el envío de datos en tiempo real** [Long polling, WebSockets and Server-Sent Events: real-time data communication]. *Mikarimin. Revista Científica Multidisciplinaria*, *10*(3), 101–120.
> 📄 [DOI 10.61154/mrcm.v10i3.3272](https://doi.org/10.61154/mrcm.v10i3.3272) · [ResearchGate](https://www.researchgate.net/publication/385509077_Long_polling_websockets_y_server-sent_events_comunicacion_para_el_envio_de_datos_en_tiempo_real_Comunicacion_de_datos_en_tiempo_real)

- Peer reviewer for *Mikarimin* (2024)

## 🛰️ NASA Space Apps Challenge: mentoring

I coach student teams from a raw NASA open-data brief to a working, demoable prototype in 48 hours: challenge framing, NASA datasets, rapid mobile/web MVPs, pitch and live demo.

- 🎥 [Training session (video)](https://youtu.be/JQhSS41FXxk)
- 📱 [example-expo](https://github.com/kevingo710/example-expo): Expo starter used in the mobile workshop
- 🌐 [example-pucese-one](https://github.com/kevingo710/example-pucese-one): web starter used with PUCESE students

## 🛠️ Tech stack

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?style=flat-square&logo=nx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Apple Intelligence](https://img.shields.io/badge/Apple_Intelligence-000000?style=flat-square&logo=apple&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

## 🎓 Education

| Degree                                      | University                                         | Year        |
| ------------------------------------------- | -------------------------------------------------- | ----------- |
| **PhD** in Advanced Information Technologies | Universidad de Castilla-La Mancha, Spain           | In progress |
| **MSc** in Information Technologies         | Pontificia Universidad Católica del Ecuador        | 2023        |
| **Engineer** in Information Technologies    | Pontificia Universidad Católica del Ecuador        | 2022        |

## 🌍 Languages

- 🇪🇸 **Spanish:** native
- 🇬🇧 **English:** B2 (Cambridge Linguaskill)
- 🇮🇹 **Italian:** B1 (CILS)
