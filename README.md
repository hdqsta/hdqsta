<p align="center"><img src="./assets/banner.png" alt="I build web apps that replace manual work" width="100%" /></p>

I build internal tools that replace spreadsheet-driven business processes: billing, collection,
project aging, approvals. The kind of work where the real problem isn't the CRUD, it's that
nobody trusts the Excel file anymore.

I've also been on the user side of those processes. During my internship in B2B sales at
PLN Icon Plus (Sumbagsel) I handled 100+ customer accounts in an internal CRM and covered for
the collection team, so I tend to start from the workflow, not the database.

Lately I've been adding LLMs to this kind of tool, but with guardrails: output that can't be
traced back to real data gets rejected, not shipped.

🌐 [Portfolio](https://hatta-portfolio.vercel.app) · 💼 [LinkedIn](https://linkedin.com/in/m-hatta-siddiq)

## Business process tools

| Project | Problem → what it does | Stack |
|---|---|---|
| [SIMONA](https://github.com/hdqsta/monitoring-aging-aktivasi-layanan) | Project aging was counted by hand in Excel and nobody could tell who changed what → daily auto-aging, locked progress updates until blockers are filled in, and an audit panel that shows who touched each record | Laravel 11, MySQL, Alpine.js |
| [sales-collection-app](https://github.com/hdqsta/sales-collection-app) | Overdue invoices tracked across scattered notes → receivable aging, sales follow-up log, and generated collection letters (SP1–SP3, isolation, termination) | Laravel, React, Inertia.js |
| [prebilling-and-collection](https://github.com/hdqsta/prebilling-and-collection) | Billing deadlines slipping between Sales and Collection → one place to track them, with deadline extensions approved by Sales *(work in progress)* | Laravel |

## AI, with guardrails

| Project | Problem → what it does | Stack |
|---|---|---|
| [ai-cv-builder](https://github.com/hdqsta/ai-cv-builder) | AI CV generators invent experience → Gemini tailors a CV to a job description, but every bullet must map to an id in the master profile, plus checks for made-up numbers and skills, ATS scoring, 36 tests | Laravel, Gemini, Tailwind |

## Smaller products

| Project | What it does | Stack |
|---|---|---|
| [choffeshop-qr-menu](https://github.com/hdqsta/choffeshop-qr-menu) | QR table ordering for a coffee shop with dynamic QRIS payments, cashier/bar boards, thermal receipts | Laravel, Livewire, Midtrans/Xendit |
| [telegram-finance-bot](https://github.com/hdqsta/telegram-finance-bot) | Logs income/expenses from plain chat messages into a self-hosted Firefly III ledger | Laravel, Firefly III, Docker |
| [konsul-dosen-mahasiswa](https://github.com/hdqsta/konsul-dosen-mahasiswa) | Lecturer–student consultation booking, in plain PHP with CSRF tokens, login rate limiting and role checks | PHP, MySQL |

## Stack

Laravel · PHP · Livewire · React · Next.js · Inertia.js · Tailwind CSS · Alpine.js ·
MySQL · PostgreSQL · SQLite · Docker · Figma (UI/UX) · UML / ERD / DFD

D3 Manajemen Informatika, Politeknik Negeri Sriwijaya · BNSP certified Junior Web Programmer
