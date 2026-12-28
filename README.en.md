<p align="center">
  <img src="assets/banner-en.png" alt="Israel Marcani, Computer Science Engineer and co-founder of ntropix" width="100%">
</p>

<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<p align="center"><img src="https://komarev.com/ghpvc/?username=marcanii&color=blue&style=flat&label=Views" alt="Views"></p>

## About me

I'm a **Computer Science Engineer** and **co-founder of [ntropix](https://ntropix.dev)**, a Bolivian software engineering company, where I work as a developer and systems administrator.

- **Academic and financial systems:** enrollment, grades, payments, certificates and graduation for higher education institutions.
- **Architecture:** Event Sourcing, CQRS, change data capture with Kafka and long-running processes with Temporal.
- **Infrastructure:** production servers, deployments, CI/CD, migrations, networking and SSL.
- **Engineering with AI agents:** Claude Code is part of my daily work, within a process that includes specs, tests and human review.

Almost everything you see here came out of teamwork, and I still have a lot to learn.

## Contact

<p>
  <a href="https://linkedin.com/in/marcanii"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" height="36"></a>
  <a href="mailto:israelmarcani10@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Email" height="36"></a>
  <a href="https://gitlab.com/marcanii"><img src="https://skillicons.dev/icons?i=gitlab" alt="GitLab" height="36"></a>
  <a href="https://instagram.com/marcanii02"><img src="https://skillicons.dev/icons?i=instagram" alt="Instagram" height="36"></a>
  <a href="https://twitter.com/israel_marcani"><img src="https://skillicons.dev/icons?i=twitter" alt="Twitter" height="36"></a>
  <a href="https://facebook.com/abel.marcani.5"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/facebook.svg" alt="Facebook" height="36"></a>
</p>

## Technologies and tools

<table>
  <tr>
    <td align="center" width="33%"><b>Languages</b><br><br><img src="https://skillicons.dev/icons?i=ts,js,go,py,php" alt="TypeScript, JavaScript, Go, Python, PHP" height="44"></td>
    <td align="center" width="33%"><b>Frontend</b><br><br><img src="https://skillicons.dev/icons?i=nextjs,react,vue,astro,tailwind" alt="Next.js, React, Vue, Astro, Tailwind" height="44"></td>
    <td align="center" width="33%"><b>Backend</b><br><br><img src="https://skillicons.dev/icons?i=nestjs,nodejs" alt="NestJS, Node.js" height="44"> <img src="assets/icons/temporal.svg" alt="Temporal" title="Temporal" height="44"></td>
  </tr>
  <tr>
    <td align="center" width="33%"><b>Data and events</b><br><br><img src="https://skillicons.dev/icons?i=postgres,mysql,kafka" alt="PostgreSQL, MySQL, Kafka" height="44"> <img src="assets/icons/minio.svg" alt="MinIO" title="MinIO" height="44"></td>
    <td align="center" width="33%"><b>Infrastructure</b><br><br><img src="https://skillicons.dev/icons?i=linux,docker,aws,gcp,gitlab" alt="Linux, Docker, AWS, GCP, GitLab" height="44"></td>
    <td align="center" width="33%"><b>AI and agents</b><br><br><img src="assets/icons/claude.svg" alt="Claude Code" title="Claude Code" height="44"> <img src="assets/icons/modelcontextprotocol.svg" alt="Model Context Protocol" title="Model Context Protocol" height="44"> <img src="https://skillicons.dev/icons?i=pytorch" alt="PyTorch" height="44"></td>
  </tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/marcanii/marcanii/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/marcanii/marcanii/output/github-contribution-grid-snake.svg" alt="My GitHub contributions" width="100%">
</picture>

## How I work today: Software Factory

At ntropix we follow the *software factory* model: the engineer's work shifts from writing every line to building and improving the system that produces it.

<img src="assets/software-factory-en.png" alt="The line of a software factory: input, spec, build, four parallel checks, approver and a risk-based decision" width="100%">

<sub>Figure from our essay <a href="https://ntropix.dev/en/blog/the-software-factory/">The software factory</a>, adapted from Zach Lloyd (Warp) and Eric Risco.</sub>

- **Versioned context:** `CLAUDE.md`, domain glossaries and architecture decisions (ADRs) inside each repository.
- **Skills, hooks and MCP:** repeatable processes to write specs, implement with tests and review code.
- **Agents in parallel:** each task runs in its own isolated environment, with its own branch, containers and data.
- **Human gates:** depending on the risk, a change merges on its own or goes through a PR that a person reviews.

## Projects

Newest to oldest, by when I started on each one. Screenshots use demo data or academic catalogs, with no personal data from clients. The interfaces are in Spanish.

### ntropix products · 2026

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/asistente-whatsapp.jpg" alt="WhatsApp sales assistant" width="100%">
      <br><b>WhatsApp sales assistant</b><br><sub>👤 Main author</sub><br><br>
      AI agent that answers using the business's real catalog and guides each person through to their order. The team follows every conversation and can take over. Built on the Ntropix Medical codebase.<br><br>
      <sub>Next.js · PostgreSQL · WhatsApp API · LLM</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/social-networks.jpg" alt="Social media with agents" width="100%">
      <br><b>Social media with agents</b><br><sub>👤 Main author</sub><br><br>
      Agents write and design posts in the brand voice. Nothing goes out until a person approves it.<br><br>
      <sub>Next.js · PostgreSQL · Claude Code · Playwright</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/facturacion-siat.jpg" alt="SIAT electronic invoicing" width="100%">
      <br><b>SIAT electronic invoicing</b><br><sub>👤 Main author · in pilot</sub><br><br>
      Online invoices with Bolivia's national tax service for multiple taxpayers: issuing, voiding, contingency mode and a log of every call.<br><br>
      <sub>Next.js · PostgreSQL · SOAP / XML</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/work-vps.jpg" alt="work-vps" width="100%">
      <br><b>work-vps</b><br><sub>👥 Team work · contributor</sub><br><br>
      The platform behind our software factory: development servers on GCP, Azure and AWS, with an isolated environment for each person or agent.<br><br>
      <sub>Python · Svelte · Coder · Docker · Tailscale</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/ntropix-medical.jpg" alt="Ntropix Medical" width="100%">
      <br><b>Ntropix Medical</b><br><sub>👥 Team work</sub><br><br>
      Scheduling, CRM and WhatsApp for medical offices. An AI agent talks with patients and books appointments, within the limits each office sets.<br><br>
      <sub>Next.js · PostgreSQL · WhatsApp API · Google Sheets</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://files.ntropix.dev"><img src="assets/file-service.jpg" alt="File Service and SDKs" width="100%"></a>
      <br><b>File Service and SDKs</b><br><sub>👤 Main author</sub><br><br>
      File storage for multiple projects. The browser uploads directly with signed URLs, and every file is verified and deduplicated.<br><br>
      <sub>Go · PostgreSQL · MinIO</sub><br>
      <sub><a href="https://files.ntropix.dev/docs">Documentation</a> · <a href="https://github.com/ntropix/file-service-sdk">SDKs for Node, Python, Go and PHP</a></sub>
    </td>
  </tr>
</table>

### Academic systems · 2024 – 2026

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="assets/esam-convenios.jpg" alt="ESAM · Agreements and graduation" width="100%">
      <br><b>ESAM · Agreements and graduation</b><br><sub>👥 Team work · since Dec 2025</sub><br><br>
      Payments under university agreements, enrollment, certifications and postgraduate graduation. Every change is stored as an auditable event.<br><br>
      <sub>NestJS · Next.js · MySQL · Kafka · Debezium · Temporal</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/cca.jpg" alt="CCA · Academic system" width="100%">
      <br><b>CCA · Academic system</b><br><sub>👥 Team work · since May 2025</sub><br><br>
      Degree programs, courses, schedules, attendance, grades, Moodle and verifiable certificates, across several campuses.<br><br>
      <sub>NestJS · Next.js · MySQL · Moodle</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/siac.jpg" alt="CEPI-USFX · SIAC" width="100%">
      <br><b>CEPI-USFX · SIAC</b><br><sub>👥 Team work · since Oct 2024</sub><br><br>
      Postgraduate academic and accounting system: programs, enrollment, payments, faculty, certificates and Moodle, with portals for students and teachers.<br><br>
      <sub>NestJS · Vue 3 · PostgreSQL · Moodle</sub>
    </td>
  </tr>
</table>

### University years · 2022 – 2024

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/marcanii/proyecto-ccbol2024"><img src="https://github.com/marcanii/proyecto-ccbol2024/blob/main/screenshots/screenshots01.png" alt="CCBOL2024" width="100%"></a>
      <br><b><a href="https://github.com/marcanii/proyecto-ccbol2024">CCBOL2024</a></b><br><br>
      Registration, payments and certificates for Bolivia's National Computer Science Congress.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/marcanii/Proyecto-SIS330"><img src="https://github.com/marcanii/Proyecto-SIS330/blob/main/screenshot01.png" alt="BuddyBot" width="100%"></a>
      <br><b><a href="https://github.com/marcanii/Proyecto-SIS330">BuddyBot</a></b><br><br>
      Self-driving robot: reinforcement learning (PPO), computer vision and Jetson Nano.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/marcanii/Proyecto-Final-StarFighter"><img src="https://github.com/marcanii/Proyecto-Final-StarFighter/blob/master/screenshot01.png" alt="StarFighter" width="100%"></a>
      <br><b><a href="https://github.com/marcanii/Proyecto-Final-StarFighter">StarFighter</a></b><br><br>
      Spaceship game in C++ built with design patterns.
    </td>
  </tr>
</table>
