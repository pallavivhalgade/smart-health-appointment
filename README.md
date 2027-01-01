# SmartHealth Appointment Management System

[![Django checks](https://github.com/pallavivhalgade/smart-health-appointment/actions/workflows/ci.yml/badge.svg)](https://github.com/pallavivhalgade/smart-health-appointment/actions/workflows/ci.yml)

A Django application for managing appointments between patients and doctors, with role-based dashboards and an educational symptom checker.

[Live browsing demo](https://smart-health-appointment-pi.vercel.app) · [Source code](https://github.com/pallavivhalgade/smart-health-appointment)

<a id="system-architecture"></a>
## 🏗️ System Architecture

The normal scheduling path checks identity, role, slot availability, and database constraints. The symptom helper is a separate keyword-based feature, not a diagnostic AI model. The hosted browsing demo is read-only; writable deployments need persistent storage.

```mermaid
flowchart TD
    U["Patient or doctor"] --> UI["Django templates and views"]
    UI --> AUTH["Authentication and role checks"]
    AUTH --> RULES["Availability and booking validation"]
    RULES --> ORM["Django ORM and appointment constraints"]
    ORM --> DB["SQLite locally or configured PostgreSQL"]
    DB --> DASH["Role-based appointment dashboards"]
    UI --> SYM["Optional keyword symptom matching"]
    SYM --> SPECIALTY["Specialty suggestion"]
    class U entry
    class UI,AUTH,RULES,ORM,SYM process
    class DB system
    class DASH,SPECIALTY output
    classDef entry fill:#EAF2FF,stroke:#5275AD,color:#1E3556
    classDef process fill:#F0EBFA,stroke:#8870B2,color:#3B2856
    classDef system fill:#FFF2DA,stroke:#AA8440,color:#51401E
    classDef output fill:#E3F4EC,stroke:#4C8A72,color:#234C3B
    classDef pending fill:#F8E9E7,stroke:#AD706A,color:#653C37,stroke-dasharray:5 5
```

<details>
<summary><strong>Follow the implementation</strong></summary>

| Stage | Source |
| --- | --- |
| Booking and role flow | [appointments/views.py](appointments/views.py) |
| Database constraints | [appointments/models.py](appointments/models.py) |
| Database and demo configuration | [smarthealth/settings.py](smarthealth/settings.py) |
| Keyword matcher | [symptom_checker/analyzer.py](symptom_checker/analyzer.py) |

</details>

## Overview

For a quick walkthrough, open the public browsing demo to explore fictional doctor profiles, specialization filters and the educational symptom helper. Registration and appointment creation are intentionally disabled in this demo; use the local setup below to try the complete booking workflow.

Patients can register, browse doctors by specialization, book a time slot, and manage their appointments. Doctors can review requests, update appointment status, and add notes. Each account can access its own appointments and symptom history.

The symptom checker matches text against a local keyword dataset to suggest a specialty. It is not an AI diagnostic model or a substitute for medical care. Doctor self-registration does not verify professional credentials.

## Technology Stack

- Python 3.12 and Django 5.2 LTS
- SQLite for local development; PostgreSQL for writable cloud deployments
- Django templates, Bootstrap, and shared CSS
- Vercel, with Gunicorn and WhiteNoise available for other hosts
- Django tests and GitHub Actions

## Core Features

- Patient and doctor registration, authentication, and profile management
- Public doctor directory with specialization filters
- Booking, editing, cancellation, and doctor status updates
- Validation for unavailable doctors, elapsed slots, and a 30-day booking window
- Database protection against duplicate active bookings; cancelled slots can be booked again
- Keyword-based specialty suggestions and private history for signed-in users
- A read-only browsing demo with fictional profiles

## Project Structure

```text
accounts/           Users, profiles, registration, dashboards, and demo seed command
appointments/       Scheduling models, forms, availability rules, and views
symptom_checker/    Keyword dataset, analyzer, views, and history
smarthealth/        Django settings, URLs, middleware, and health endpoint
templates/          Shared layout and demo notice
static/css/         Shared site styles
scripts/            Vercel build preparation
docs/               Deployment instructions
.github/workflows/  Automated validation
```

Virtual environments, database files, uploads, bytecode, secrets, and build output are excluded from version control. Previously tracked copies are removed from the current tree; Git history is unchanged.

## Run Locally

```sh
git clone https://github.com/pallavivhalgade/smart-health-appointment.git
cd smart-health-appointment
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```sh
source .venv/bin/activate
```

Copy `.env.example` to `.env`, then install dependencies and initialize an empty local database:

```sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000/>. Register a doctor and patient to try the booking workflow. For administration, run `python manage.py createsuperuser` and visit `/admin/`.

The development server serves static assets automatically. If PowerShell prevents activation, run commands directly with `.\.venv\Scripts\python.exe`.

## Validation

```sh
python manage.py collectstatic --noinput
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test
```

Tests cover cancelled-slot reuse, duplicate active bookings, date limits, elapsed slots, authorization, registration rollback, CSRF, logout, demo write restrictions, and symptom-history isolation. GitHub Actions runs these checks on pushes and pull requests. [A recorded successful CI run](https://github.com/pallavivhalgade/smart-health-appointment/actions/runs/44483500849) passed static collection, Django system checks, migration checks and the Django test suite for revision `e544e490b1440d5360038931cf7a5cfb85c401ae`.

## Deployment

See [deployment instructions](docs/deployment.md) for Vercel environment variables, PostgreSQL setup, and alternative hosting.

| Mode | Storage | Available workflows |
| --- | --- | --- |
| Local development | Local SQLite | Full application |
| Vercel browsing demo | Generated read-only SQLite with fictional profiles | Directory, specialty filters, example symptom checks |
| Full cloud application | External PostgreSQL | Accounts and persistent appointments; profile uploads require object storage |

Vercel deployments default to the browsing demo when no `DATABASE_URL` is configured. Account and appointment writes are disabled in that mode. Persistent booking requires PostgreSQL; an ephemeral SQLite database would lose changes between function instances.

## Author

Pallavi Vijay Vholgade

B.E. Artificial Intelligence & Machine Learning

---

## About the developer

Built by **Pallavi Vholgade**. Explore my AI / ML projects, experience, and skills in my [portfolio](https://pallavi-portfolio-preview.vercel.app).

[LinkedIn](https://www.linkedin.com/in/pallavi-vholgade-05565b24b) · [Email](mailto:vhalgadepallavi45@gmail.com)
