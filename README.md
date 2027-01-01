# GeNER

GeNER (Generative Nexus of Educational Resource Assistant) is a library of open educational resources for Leyte Normal University in the Philippines. Teachers upload learning materials, and students search, save, rate and discuss them. When a teacher uploads a document, the system can suggest its details automatically.

This was our undergraduate thesis project for the BS in Information Technology, built from 2023 to early 2024. It is complete and no longer online.

> **Looking for the finished version?** This `main` branch is an early version. The final code is in the [`Combined`](https://github.com/romicchi/official-capstone/tree/Combined) branch.

## What it does

- **Resource library:** upload, search, filter, favorite, rate and download materials, organized by college and discipline
- **Automatic details:** a separate Python service reads each PDF and suggests its discipline, keywords and summary
- **Forum:** discussions with channels and replies, plus a profanity filter
- **Journal:** personal notes for each user
- **Admin area:** user verification and archiving, academic records, activity logs, charts and PDF reports
- **Roles:** separate access for students, teachers, admins and super admins

## Built with

| Part | Tools |
|---|---|
| Web application | Laravel 10, PHP 8.1, Blade, MySQL |
| File storage | Google Drive API |
| Document classification | Python, Flask, scikit-learn (TF-IDF and a support vector machine) |
| Reports | DomPDF |

## Who built it

We were a team of three.

- **Challen Jerome Uykieng** ([@romicchi](https://github.com/romicchi)): project leader and main writer of the thesis. I built the Python service for classification, keywords and summaries, and added discipline management and live search to the Laravel application.
- [@Justinecirera](https://github.com/Justinecirera) and [@NotJasu](https://github.com/NotJasu): built much of the Laravel application.

## Running it locally

You need PHP 8.1, Composer and MySQL.

```bash
git checkout Combined
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Set your database details in `.env` before running the migrations. Uploads need your own Google Drive API credentials, and the automatic suggestions need the Python service running.
