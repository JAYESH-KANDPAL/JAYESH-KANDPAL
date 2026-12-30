<div align="center">

<h1>Jayesh Kandpal</h1>

<p>
  <strong>Backend, Distributed Systems &amp; AI Infrastructure Engineer</strong><br/>
  Go • Python • PyTorch • Ray • Kafka • Kubernetes • AWS / OCI • Datadog
</p>

<p>
  <img src="https://img.shields.io/badge/Open%20to%20Work-Remote%20%7C%20Full--Time-2EA043?style=flat-square" alt="Open to Work" />
  <img src="https://img.shields.io/badge/Focus-Distributed%20Systems%20%26%20AI%20Infra-58A6FF?style=flat-square" alt="Focus" />
  <img src="https://komarev.com/ghpvc/?username=JAYESH-KANDPAL&label=Views&color=1f6feb&style=flat-square" alt="Profile Views" />
</p>

<p>
  <a href="#featured-engineering-work">Engineering Work</a> ·
  <a href="#architecture--open-source">Architecture &amp; OSS</a> ·
  <a href="#technical-stack">Stack</a> ·
  <a href="#github-activity">Activity</a> ·
  <a href="#contact">Contact</a>
</p>

</div>

---

I build **fault-tolerant backend services, streaming data pipelines, and distributed ML infrastructure** — from sub-millisecond Go/Kafka ingestion engines and Kubernetes CI/CD down to freestanding C/x86 systems code.

- **Availability:** Immediate — Backend, DevOps/SRE, Cloud, or AI Infrastructure roles (Remote worldwide)
- **Flagship Build:** [**PulseStream**](https://github.com/JAYESH-KANDPAL/pulsestream) — Go + Kafka (KRaft) + Redis Lua + TimescaleDB + live `IsolationForest` anomaly detection
- **Systems Thinking:** [**System Design Playbook**](https://github.com/JAYESH-KANDPAL/system-design-playbook) — 12 senior-level deep dives with scale math, Mermaid diagrams & failure modes

---

## Featured Engineering Work

| Project | Technical Highlights | Tech Stack |
| :--- | :--- | :--- |
| [**PulseStream**](https://github.com/JAYESH-KANDPAL/pulsestream)<br><sub>Distributed Log &amp; ML Anomaly Platform</sub> | • Async `202 Accepted` ingestion via Go Fiber + Sarama `AsyncProducer`<br>• Atomic Redis Lua token-bucket rate limiting (`1,000 rps/service`), Kafka DLQ &amp; 24h idempotency<br>• 60s sliding-window `IsolationForest` streamed live over FastAPI WebSockets<br>• Multi-arch (`amd64`/`arm64`) GHCR CI/CD + k6 load tests up to `5,000 VUs` | `Go` `Kafka` `Redis` `TimescaleDB` `Python` `FastAPI` `Next.js` `Docker` |
| [**System Design Playbook**](https://github.com/JAYESH-KANDPAL/system-design-playbook)<br><sub>12 FAANG-Level Architecture Deep Dives</sub> | • Multi-agent AI orchestration, continuous batching / PagedAttention, RAG, GPU batch inference, edge IoT &amp; webhook delivery<br>• Explicit capacity math, Mermaid diagrams, API contracts, failure modes &amp; trade-offs | `System Design` `AI Infra` `LLM` `RAG` `Mermaid` |
| [**BareMetal32**](https://github.com/JAYESH-KANDPAL/baremetal32)<br><sub>Freestanding 32-bit x86 Kernel</sub> | • Boots via GRUB Multiboot v1 with custom linker script, BSS clearing &amp; 16 KiB bootstrap stack<br>• VGA text-mode console, `kprintf`, reproducible ISO packaging &amp; QEMU validation tests | `C` `x86 ASM` `GRUB` `QEMU` `Make` |
| [**DevOps Journey**](https://github.com/JAYESH-KANDPAL/devops-journey)<br><sub>8-Stage Cloud &amp; SRE Lab</sub> | • Reproducible labs from Linux internals &amp; networking to Docker, Compose, Kubernetes, GitHub Actions CI/CD &amp; cloud deployments | `Linux` `Docker` `Kubernetes` `GitHub Actions` `Cloud` |

---

## Architecture &amp; Open Source

- **Upstream Code Reading &amp; Forks:** [**Argo CD**](https://github.com/JAYESH-KANDPAL/argo-cd) (GitOps / Kubernetes controller patterns) • [**Prometheus**](https://github.com/JAYESH-KANDPAL/prometheus) (TSDB &amp; scraping internals)
- **Engineering Standards:** MIT licensing, `SECURITY.md` reporting policies, `CONTRIBUTING.md` guides, PR templates, and automated CI checks across core repositories.

---

## Technical Stack

- **Languages:** Go, Python, TypeScript, C, Bash, x86 Assembly
- **Streaming &amp; Data:** Apache Kafka (KRaft), Redis (Lua scripting), TimescaleDB / PostgreSQL
- **AI &amp; Application:** PyTorch, Ray, FastAPI, React, Next.js, Tailwind CSS
- **Cloud, DevOps &amp; Observability:** Kubernetes, Docker, GitHub Actions, AWS, Oracle Cloud (OCI), Datadog, Linux

---

## GitHub Activity

<div align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=JAYESH-KANDPAL&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub Stats" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=JAYESH-KANDPAL&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>

<details>
<summary><strong>Interactive Extras — Contribution Snake &amp; Terminal Card</strong></summary>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JAYESH-KANDPAL/JAYESH-KANDPAL/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JAYESH-KANDPAL/JAYESH-KANDPAL/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/JAYESH-KANDPAL/JAYESH-KANDPAL/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

```text
jayesh@cloud-infra:~$ whoami --verbose
┌──────────────────────────────────────────────────────────┐
│  user      : Jayesh Kandpal (@JAYESH-KANDPAL)            │
│  os        : Linux / BareMetal32 (custom x86 kernel)     │
│  stack     : Go • Python • PyTorch • Ray • Kafka • K8s   │
│  focus     : Distributed Systems & AI Infrastructure     │
│  status    : READY_TO_SHIP • HIREABLE=true               │
└──────────────────────────────────────────────────────────┘
```

</details>

---

## Contact

Actively interviewing for **Backend, DevOps/SRE, Cloud, and AI Infrastructure** roles.

[![GitHub](https://img.shields.io/badge/GitHub-JAYESH--KANDPAL-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/JAYESH-KANDPAL)
[![PulseStream](https://img.shields.io/badge/Flagship-PulseStream-58A6FF?style=flat-square&logo=apachekafka&logoColor=white)](https://github.com/JAYESH-KANDPAL/pulsestream)
[![System Design](https://img.shields.io/badge/Docs-System%20Design%20Playbook-6F42C1?style=flat-square&logo=bookstack&logoColor=white)](https://github.com/JAYESH-KANDPAL/system-design-playbook)

<!-- Uncomment and add your links:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE)
[![Email](https://img.shields.io/badge/Email-Hire%20Me-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
-->