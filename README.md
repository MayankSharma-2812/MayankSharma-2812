<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Mayank Sharma — Backend Systems, AI & MCP Tooling, Open Source" src="./assets/hero-dark.svg" width="100%" />
</picture>

<br/>

<a href="https://linkedin.com/in/mayank-sharma-7b277b312"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
<a href="mailto:msharma.dev.in@gmail.com"><img src="https://img.shields.io/badge/Email-161B22?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>&nbsp;
<a href="#featured-projects"><img src="https://img.shields.io/badge/Projects-161B22?style=flat-square" alt="Projects" /></a>&nbsp;
<a href="#open-source"><img src="https://img.shields.io/badge/Open_Source-161B22?style=flat-square" alt="Open Source" /></a>&nbsp;
<a href="#tech-stack"><img src="https://img.shields.io/badge/Stack-161B22?style=flat-square" alt="Stack" /></a>

</div>

<br/>

<p align="center">
  I build backend systems, real-time web applications, and AI/MCP developer tools — focused on correctness, reliability, and clean API design.<br/>
  I learn by shipping end-to-end systems and landing regression-tested fixes upstream.
</p>

<br/>

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧬 StreamGuard</h3>
      <p>Local-first streaming bioinformatics platform for incremental Nanopore sequencing, AMR candidate evidence, and reproducible genomic surveillance.</p>
      <p><sub>• FASTQ/gzip replay over Redis Streams · idempotent QC, <code>Kraken2</code> &amp; <code>minimap2</code><br/>• Real-time SSE console with versioned policies &amp; Zod validation</sub></p>
      <p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Redis</code> <code>React 19</code> <code>Docker</code></p>
      <p><a href="https://github.com/MayankSharma-2812/streamguard"><strong>Repository →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 Agent Hub</h3>
      <p>Zero-cloud-cost multi-agent coordination server and real-time Kanban dashboard for autonomous AI coding agents.</p>
      <p><sub>• MCP-native server for Antigravity, Claude &amp; Cursor + <code>hubd</code> daemon<br/>• Git worktree isolation and mutual file locking to avoid conflicts</sub></p>
      <p><code>TypeScript</code> <code>Node.js</code> <code>MCP</code> <code>Git Worktrees</code></p>
      <p><a href="https://github.com/MayankSharma-2812/agnt-hub"><strong>Repository →</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🪐 VyomPath</h3>
      <p>Air-gapped Martian traverse exploration workspace built for <strong>NASA Space Apps 2026</strong> using sub-meter HiRISE stereo DTMs at Jezero Crater.</p>
      <p><sub>• Multi-scale slope &amp; traverse feasibility on Float32 rasters<br/>• <strong>293 passing tests</strong> · runs 100% offline on local loopback</sub></p>
      <p><code>Python</code> <code>FastAPI</code> <code>React 18</code> <code>OpenLayers</code></p>
      <p><a href="https://vyompath.onrender.com/"><strong>Live demo</strong></a> · <a href="https://github.com/MayankSharma-2812/vyompath-spaceapps-2026"><strong>Repository →</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🧰 RentFlow</h3>
      <p>Collaborative event-equipment rental operations app engineered to prevent scheduling conflicts across inventory and dispatch.</p>
      <p><sub>• Persistent booking, warehouse dispatch, returns &amp; role-based access<br/>• Firebase Auth with automated audit and verification tests</sub></p>
      <p><code>Flutter</code> <code>Dart</code> <code>Firebase</code></p>
      <p><a href="https://github.com/kalviumcommunity/SW2627-Flutter-DART-RentMate"><strong>Repository →</strong></a></p>
    </td>
  </tr>
</table>

<br/>

## Open Source

| Repository | Contribution | Status |
| :--- | :--- | :---: |
| **[boa-dev/boa](https://github.com/boa-dev/boa/pull/5528)** | Fixed `Map` and `Set` iterator indices after `clear()`, with regression tests for active iterators. | ![Merged](https://img.shields.io/badge/Merged-238636?style=flat-square) |
| **[react/react-native](https://github.com/react/react-native/pull/57487)** | Fixed decimal value parsing in the `transformOrigin` string parser ([`0a60ec9`](https://github.com/react/react-native/commit/0a60ec9deab31bcefa7ca9947276222f078b0c36)). | ![Merged via Meta sync](https://img.shields.io/badge/Merged_(Meta_sync)-238636?style=flat-square) |
| **[gprMax/gprMax](https://github.com/gprMax/gprMax/pulls?q=is%3Apr+author%3AMayankSharma-2812+is%3Amerged)** | **7 merged PRs** — mutable default fixes ([`#854`](https://github.com/gprMax/gprMax/pull/854)), CLI `--overwrite`, non-ASCII headers &amp; Windows multiprocessing safety. | ![7 Merged](https://img.shields.io/badge/7_Merged-238636?style=flat-square) |
| **[hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard/pull/7394)** | Added an Agent Hub MCP server integration contribution. | ![Merged](https://img.shields.io/badge/Merged-238636?style=flat-square) |
| **[sktime/skpro](https://github.com/sktime/skpro/pull/937)** | Fixed `SquaredDistrLoss` using `log_pdf` instead of `pdf` with tests; consolidated duplicate validation in [`#917`](https://github.com/sktime/skpro/pull/917). | ![Merged](https://img.shields.io/badge/Merged-238636?style=flat-square) |

<sub>Also merged: <a href="https://github.com/Priyanshu-byte-coder/devtrack/pull/4654"><code>devtrack#4654</code></a> (query param default fix), plus minor doc &amp; error-message fixes in <a href="https://github.com/sktime/sktime/pull/9585"><code>sktime#9585</code></a> and <a href="https://github.com/sktime/skpro/pull/833"><code>skpro#833</code></a>.</sub>

<br/>

## More Work

| Project | Description | Links |
| :--- | :--- | :--- |
| **METHER OS** | Self-hosted AI orchestration environment with FastAPI, React/TS, event-driven tools, memory &amp; tiered permissions. | [Repo](https://github.com/MayankSharma-2812/METHER-OS) |
| **LifeLine** | Emergency blood and critical-medicine discovery app (React, Node.js, Express, MongoDB, OpenRouter). | [Live](https://lifeline-amber-omega.vercel.app/) · [Repo](https://github.com/MayankSharma-2812/Lifeline) |
| **Job Tracker** | Collaborative Next.js app — auth/middleware signature verification, API fixes &amp; DB consistency improvements. | [Repo](https://github.com/kalviumcommunity/SW2627-Nextjs-JobTracker) |
| **GitHub Repo Analyzer** | Repository metrics, dependency inspection, and AI-assisted summaries. | [Live](https://github-repo-analyzer-by-mayank.vercel.app/) |
| **AI Dataset Quality Inspector** | Automated bias, missingness, and drift detection prototype. | [Repo](https://github.com/MayankSharma-2812/ai-dataset-quality-inspector) |
| **Codebase Q&amp;A** | Team RAG project over GitHub repos using PostgreSQL + pgvector and Ollama. <sub><em>In development</em></sub> | — |

<br/>

## Tech Stack

| | |
| :--- | :--- |
| **Languages** | `Python` `TypeScript` `JavaScript` `Dart` `C++` `SQL` `Solidity` |
| **Backend & Data** | `FastAPI` `Node.js` `Express` `Flask` `PostgreSQL` `pgvector` `Redis Streams` `MongoDB` `SSE` `MCP` |
| **Frontend & Mobile** | `React` `Next.js` `Tailwind CSS` `Flutter` `Firebase` `Supabase` `OpenLayers` |
| **AI & Infrastructure** | `RAG` `Embeddings` `Ollama` `OpenRouter` `Docker` `Linux` `GitHub Actions` |

<br/>

## Education & Recognition

- **B.Tech CSE — Software Product Engineering**, Kalvium × JECRC University · *Expected 2029*
- **Team Lead**, Smart India Hackathon 2025 (*LifeLink* — blockchain disaster-relief fund tracking)
- **Participant**, NASA Space Apps Challenge 2026 — Jaipur (*VyomPath*)
- **IT Wizard**, Birla Public School, Pilani · **Best Website Creator**, 2024

---

<p align="center">
  <sub>Open to internships in <strong>backend engineering, full-stack, developer tooling &amp; AI infrastructure</strong>.</sub><br/>
  <sub><a href="https://linkedin.com/in/mayank-sharma-7b277b312">LinkedIn</a> · <a href="mailto:msharma.dev.in@gmail.com">msharma.dev.in@gmail.com</a> · Jaipur, India</sub>
</p>
