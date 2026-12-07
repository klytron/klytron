<!--
  Profile README for github.com/klytron (repo klytron/klytron).
  Honesty rule: use only figures approved in PERSONAL-BRANDING/CLAIM-POLICY.md, link every figure to its
  klytron.com case study, and point every project link at https://www.klytron.com/portfolio/<slug>.
  Never link client sites. ScrybaSMS links only to its klytron.com case study.
-->

# Hi 👋, I'm Michael K. Laweh

### IT Consultant & Digital Solutions Architect | More than a decade | Agentic AI Systems

[![Website](https://img.shields.io/badge/Website-klytron.com-0A66C2?style=flat-square)](https://www.klytron.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-case%20studies-222222?style=flat-square)](https://www.klytron.com/portfolio)
[![Contact](https://img.shields.io/badge/Contact-get%20in%20touch-2EA44F?style=flat-square)](https://www.klytron.com/contact)

I architect resilient, scalable systems that reduce operational bottlenecks and deliver measurable business outcomes, from custom multi-tenant SaaS platforms to autonomous AI pipelines and low-downtime cloud infrastructure.

- 🏢 Founder & Lead Architect at **LAWEITECH Company Limited**
- 🧠 Deep in **Agentic AI**: multi-agent systems, RAG, LLM orchestration, MCP integrations
- 📡 Built and ran ScrybaSMS, a global SMS platform: **22K+ users served** and **450K+ messages** ([case study](https://www.klytron.com/portfolio/scrybasms-messaging-platform))
- 📦 Maintaining **4 open-source Laravel and PHP packages** on Packagist ([see all four](https://www.klytron.com/portfolio/my-4-laravel-packages))
- 🎓 Pursuing a **BSc in Computer Science** at University of the People (expected 2028)
- 💬 Ask me about **SaaS architecture, agentic AI workflows, application rescue, low-downtime deployment**
- 📫 Work with me: **[klytron.com/contact](https://www.klytron.com/contact)**

---

### 🛠 What I Build

| Area | Focus |
|------|-------|
| **Custom Web Apps & SaaS** | Multi-tenant platforms with strict data isolation, offline-first architecture, Laravel and PHP ecosystems |
| **AI & Automation** | Custom AI agents, LLM workflow design, RAG, MCP, automated business pipelines |
| **Cloud & DevOps** | Low-downtime deployment pipelines, CI/CD, Docker, Kubernetes, IaC (Terraform, Ansible) |
| **Application Rescue** | Hardening, refactoring, and launching fragile AI or DIY prototypes into production |
| **Legacy Modernization** | Low-downtime moves from Yii, CodeIgniter and raw PHP into Laravel |
| **Open Source** | 4 packages on Packagist (backup, deployment, scheduler alerts, storage) |

More detail: [klytron.com/services](https://www.klytron.com/services)

---

### 📦 Open-Source Packages

| Package | What it does | Why it mattered |
|---------|--------------|-----------------|
| [**laravel-backup-complete-restore**](https://www.klytron.com/portfolio/laravel-backup-complete-restore-enterprise-package) [![Packagist](https://img.shields.io/packagist/v/klytron/laravel-backup-complete-restore.svg?style=flat-square)](https://packagist.org/packages/klytron/laravel-backup-complete-restore) | Restores both the database and the files from a Spatie Laravel Backup archive with one command, with dry runs and health checks | Laravel had good backup tools but no full restore of files and database together. This turned a manual, error-prone recovery into one command, first for the ShynDorca e-commerce platform |
| [**laravel-google-drive-filesystem**](https://www.klytron.com/portfolio/laravel-google-drive-filesystem-storage-package) [![Packagist](https://img.shields.io/packagist/v/klytron/laravel-google-drive-filesystem.svg?style=flat-square)](https://packagist.org/packages/klytron/laravel-google-drive-filesystem) | Google Drive as a normal Laravel Storage disk, using the same Storage facade syntax | Let ShynDorca keep product images, uploads and daily backups on Google Drive instead of filling server disks or paying growing S3 bills |
| [**php-deployment-kit**](https://www.klytron.com/portfolio/php-deployment-kit) [![Packagist](https://img.shields.io/packagist/v/klytron/php-deployment-kit.svg?style=flat-square)](https://packagist.org/packages/klytron/php-deployment-kit) | Reusable Deployer recipes for Laravel, Yii2, API and plain PHP apps, with a dry-run plan check that needs no SSH | Replaced the deploy tasks I kept rewriting in every project with one package, giving consistent, low-downtime releases with health checks |
| [**laravel-schedule-telegram-output**](https://www.klytron.com/portfolio/laravel-task-schedule-telegram-output-package) [![Packagist](https://img.shields.io/packagist/v/klytron/laravel-schedule-telegram-output.svg?style=flat-square)](https://packagist.org/packages/klytron/laravel-schedule-telegram-output) | Chain `->sendOutputToTelegram()` onto any scheduled command to get its output in Telegram when it finishes | Shows whether a backup or data sync finished without tailing logs or logging into the server |

Also public: [**gdsync-linux**](https://github.com/klytron/gdsync-linux), a two-way Google Drive sync daemon for Linux ([case study](https://www.klytron.com/portfolio/gdsync-linux)).

---

### 🚀 How a release ships with php-deployment-kit

```mermaid
flowchart LR
    A[dep klytron:plan<br/>dry-run plan check, no SSH] --> B[Pre-flight checks<br/>unpushed-commit guard, validation]
    B --> C[Deployer lock<br/>and new release]
    C --> D[Build release<br/>env decryption, Composer, Vite, asset mapping]
    D --> E[Atomic symlink switch<br/>release becomes current]
    E --> F[Post-deploy checks<br/>HTTP health check, sitemap, fonts, images]
    F --> G[Notify and time<br/>deploy alert, duration metrics]
```

Read more in the [php-deployment-kit case study](https://www.klytron.com/portfolio/php-deployment-kit).

---

### 📝 Recent Blog Posts

- [Moving Off PaaS: Deploying Production Laravel Stacks with Kamal 2](https://www.klytron.com/blog/moving-off-paas-kamal-2-laravel)
- [Distributed Background Processing: Scaling Temporal Workflows with Laravel](https://www.klytron.com/blog/scaling-temporal-workflows-laravel)
- [Webhook Security 101: Why You Should Never Trust an Incoming Payload](https://www.klytron.com/blog/webhook-security-101-never-trust-payload)
- [How I Built a Markdown CMS in Laravel With Zero Database](https://www.klytron.com/blog/how-i-built-a-markdown-cms-in-laravel-with-zero-database)
- [Precision Deployment: Low-Downtime Launches on Dedicated Servers & VPS](https://www.klytron.com/blog/zero-downtime-laravel-deployment-vps-dedicated-servers)

▶ [More articles on klytron.com/blog](https://www.klytron.com/blog) · [RSS feeds](https://www.klytron.com/feeds)

---

### 🧰 Core Stack

`Laravel` · `PHP` · `Python` · `TypeScript` · `Vue.js` · `React` · `PostgreSQL` · `MySQL` · `Redis` · `Docker` · `Kubernetes` · `Terraform` · `Ansible` · `Deployer`

---

🌐 **Website:** [klytron.com](https://www.klytron.com) | **Portfolio:** [klytron.com/portfolio](https://www.klytron.com/portfolio) | **Résumé:** [klytron.com/cv](https://www.klytron.com/cv) | **Contact:** [klytron.com/contact](https://www.klytron.com/contact)

**Elsewhere:** [LinkedIn](https://www.linkedin.com/in/klytron) · [X](https://x.com/klytron_dev) · [Stack Overflow](https://stackoverflow.com/users/4030034/klytron) · ☕ [Buy me a coffee](https://www.klytron.com/buy-me-a-coffee)
