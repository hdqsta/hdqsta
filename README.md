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
| [sales-and-collection-app](https://github.com/hdqsta/sales-and-collection-app) | No real-time aging view, billing data typed in by hand and collection letters drafted manually → automatic aging categories (Lancar, Aging 0–4), Excel/CSV import with per-row error reports, sales follow-ups with target cash-in dates, and numbered printable collection letters | Laravel 12, React 19, Inertia.js |
| [prebilling-and-collection](https://github.com/hdqsta/prebilling-and-collection) | Task status lived in chats and personal spreadsheets, deadlines slipped and extensions were agreed verbally → shared task board with a 4-stage workflow, round-robin PIC assignment, real-time H-7/H-3/H-1 deadline reminders, and recorded extension approvals | Laravel 12, Reverb, MySQL |
| [docsort](https://github.com/hdqsta/docsort) | Scanned billing and contract paperwork piled up as scan_0042.pdf, had to be renamed by hand, and couldn't be sent to cloud OCR → local OCR that proposes consistent file names from master data and sends anything uncertain to a review queue with the reason, 1,040 tests | Python, FastAPI, Tesseract, OpenCV |

## AI, with guardrails

| Project | Problem → what it does | Stack |
|---|---|---|
| [ai-cv-builder](https://github.com/hdqsta/ai-cv-builder) | AI CV generators invent experience → Gemini tailors a CV to a job description, but every bullet must map to an id in the master profile, plus checks for made-up numbers and skills, ATS scoring, 36 tests | Laravel, Gemini, Tailwind |

## Smaller products

| Project | What it does | Stack |
|---|---|---|
| [coffee-shop-qr-menu](https://github.com/hdqsta/coffee-shop-qr-menu) | QR table ordering for a coffee shop with dynamic QRIS payments, cashier/bar boards, thermal receipts | Laravel, Livewire, Midtrans/Xendit |
| [telegram-finance-bot](https://github.com/hdqsta/telegram-finance-bot) | Logs income/expenses from plain chat messages into a self-hosted Firefly III ledger | Laravel, Firefly III, Docker |
| [konsul-dosen-mahasiswa](https://github.com/hdqsta/konsul-dosen-mahasiswa) | Lecturer–student consultation booking, in plain PHP with CSRF tokens, login rate limiting and role checks | PHP, MySQL |

## Stack

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-4E56A6?style=for-the-badge&logo=livewire&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-2D3441?style=for-the-badge&logo=alpinedotjs&logoColor=8BC0D0)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

Also: Inertia.js · SQLite · UML / ERD / DFD for system design

D3 Manajemen Informatika, Politeknik Negeri Sriwijaya · BNSP certified Junior Web Programmer
