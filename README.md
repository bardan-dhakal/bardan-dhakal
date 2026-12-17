<div align="center">

# Bardan Dhakal

Software engineer · infrastructure, low-level systems &amp; performance
<br><sub>CS @ UT Arlington</sub>

[![Email](https://img.shields.io/badge/Email-0E2A47?style=flat-square&logo=gmail&logoColor=white)](mailto:bardandhakal2@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0E2A47?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/bardan-dhakal)
[![GitHub](https://img.shields.io/badge/GitHub-0E2A47?style=flat-square&logo=github&logoColor=white)](https://github.com/bardan-dhakal)

</div>

---

### whoami

CS senior at UT Arlington (graduating Dec 2026). Across four internships and a stack of side projects, I've gravitated to infrastructure and low-level systems: network automation, deployment orchestration, concurrency, and performance work. Most interested in the problems where reliability and correctness genuinely matter.

Where I spend my time, top to bottom:

```text
  backend   │  APIs · services · data models            │   NestJS · GraphQL · Postgres
   infra    │  deploy · orchestrate · reconcile state    │   Temporal · Docker · K8s · NetBox
  systems   │  concurrency · memory · performance        │   C++ · atomics · epoll · Linux
```

---

### My Experience and What I built

**Crusoe** · *Software Engineer Intern, Cloud Infrastructure Network Platform*
- Built a spec-driven network automation pipeline in Python that diffs declared intent against NetBox and applies only the computed delta, replacing manual config entry (**8 VLANs, 1,080 interface memberships** provisioned automatically).
- Automated NVIDIA Cumulus Linux switch OS upgrades as a **Temporal** workflow of idempotent, retryable steps, turning a destructive manual SSH process into a **15–20 min** run that's resumable after mid-run failure and parallel across devices.

**Boston University (SAIL)** · *Software Engineer Intern ×2*
- Automated LLM evaluation pipeline (Langfuse SDK), **500+** inputs, **−80%** manual testing time.
- NestJS/TypeScript + Apollo GraphQL + MongoDB API, 15+ resolvers, **−60%** over-fetching; Docker on OpenShift with zero-downtime releases.

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[Lock-Free Memory Allocator](https://github.com/bardan-dhakal/Lock-Free-Memory-Allocator)** | Concurrent allocator hitting **10× throughput** over `std::allocator` via lock-free / atomic (CAS) design, cache-aware layout | `C++20` `atomics` `Valgrind` |
| **[HTTP/1.1 Server](https://github.com/bardan-dhakal/cpp-HTTP-1.1-Server)** | Multi-threaded server, **100+ concurrent connections** at sub-ms tail latency, epoll event loop + zero-copy I/O | `C++17` `epoll` `TCP/IP` |
| **[AutoBoard · HackUTD 2025 🏆](https://github.com/bardan-dhakal/HackUTD_2025)** | Serverless vendor-onboarding system, **−85%** onboarding time, built end-to-end in 24h | `Python` `AWS Lambda` `NLP` |

---

### Toolbox

**Languages**
![C++](https://img.shields.io/badge/C++-0E2A47?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-0E2A47?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-0E2A47?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-0E2A47?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0E2A47?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-0E2A47?style=flat-square&logo=gnubash&logoColor=white)

**Systems & Infra**
![Linux](https://img.shields.io/badge/Linux-157A8C?style=flat-square&logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-157A8C?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-157A8C?style=flat-square&logo=kubernetes&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-157A8C?style=flat-square&logo=temporal&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC%2FREST-157A8C?style=flat-square&logo=grpc&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-157A8C?style=flat-square&logo=graphql&logoColor=white)

**Data & Tooling**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-55636E?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-55636E?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-55636E?style=flat-square&logo=mongodb&logoColor=white)
![Git](https://img.shields.io/badge/Git-55636E?style=flat-square&logo=git&logoColor=white)
![GDB](https://img.shields.io/badge/GDB-55636E?style=flat-square&logo=gnu&logoColor=white)

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=bardan-dhakal&show_icons=true&hide_border=true&count_private=true&title_color=6FD8C8&icon_color=6FD8C8&text_color=c9d1d9&bg_color=0D1117">
  <img src="https://github-readme-stats.vercel.app/api?username=bardan-dhakal&show_icons=true&hide_border=true&count_private=true&title_color=0E2A47&icon_color=157A8C&text_color=24292f&bg_color=ffffff" alt="Bardan's GitHub stats">
</picture>

</div>
