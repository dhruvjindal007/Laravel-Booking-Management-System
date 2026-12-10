<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102A43,55:176B87,100:38BDF8&height=190&section=header&text=BookingPro&fontSize=60&fontColor=FFFFFF&fontAlignY=42&desc=Laravel%20Booking%20Management%20System&descSize=18&descAlignY=69" alt="BookingPro — Laravel Booking Management System" width="100%" />

# BookingPro

### A full-stack booking and administration platform built with Laravel

**Manage bookings, organize users, publish website content and monitor operational activity — from one application.**

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Blade](https://img.shields.io/badge/Blade-Templates-F05340?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/docs/12.x/blade)

[![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Pest](https://img.shields.io/badge/Pest-3-30363D?style=flat-square)](https://pestphp.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Configured-2088FF?style=flat-square&logo=githubactions&logoColor=white)](../../actions)

[Overview](#overview) · [Features](#core-features) · [Screenshots](#application-showcase) · [Architecture](#system-architecture) · [Setup](#getting-started) · [Routes](#route-reference) · [Roadmap](#development-roadmap)

</div>

---

## Overview

BookingPro is a server-rendered booking management application that brings together customer-facing booking workflows and an administrative workspace. It demonstrates how Laravel's MVC architecture, session authentication, Eloquent persistence and Blade views can be combined to build a multi-role web application.

Unlike a standalone booking form, the project includes account management, database-backed public pages and dashboard summaries alongside booking operations.

<div align="center">

| 2 account types | 3 core data models | 5 application controllers |
| :---: | :---: | :---: |
| Admin & client | Users, bookings & webpages | Authentication, bookings, users, pages & contact |

</div>

> [!NOTE]
> This is a development-stage portfolio application. Separate role-oriented interfaces are implemented, but authorization and validation require additional hardening before use with real customer data.

## Core Features

| Module | Implemented functionality |
| --- | --- |
| **Authentication** | Registration, credential validation, session-based login, logout and dashboard selection. |
| **Booking management** | Create, list, edit and delete booking records with a name, date, status and associated user. |
| **Client workspace** | Personal booking list and user-specific dashboard totals. |
| **Administration** | All-booking view, user management, webpage management and aggregate dashboard counts. |
| **Profile management** | View and update account information through dedicated profile screens. |
| **Content management** | Create, edit and delete database-backed webpages; display pages through slug-based routes. |
| **Contact form** | Validate submitted name, email and message, then display a confirmation. Email delivery and storage are not implemented. |

### Dashboard capabilities

<table>
<tr>
<th width="50%">Administrator workspace</th>
<th width="50%">Client workspace</th>
</tr>
<tr>
<td valign="top">
<ul>
<li>View aggregate account and booking totals</li>
<li>Manage users and booking records</li>
<li>Maintain dynamic website content</li>
<li>Review webpage counts and active pages</li>
<li>Manage profile information</li>
</ul>
</td>
<td valign="top">
<ul>
<li>View bookings associated with the signed-in account</li>
<li>Create and maintain booking records through booking forms</li>
<li>Review personal booking and completion counts</li>
<li>Manage profile information</li>
</ul>
</td>
</tr>
</table>

The account type determines the dashboard selected after login: `1` represents an administrator, while `2` represents a client. These are interface and workflow distinctions, not a guarantee of enforced access permissions.

## Application Showcase

<div align="center">
  <img src="bookingms/img/0.png" alt="BookingPro welcome screen" width="94%" />
  <p><em>Public landing experience</em></p>
</div>

<table>
<tr>
<td width="50%" align="center"><img src="bookingms/img/1.png" alt="Login screen" width="100%" /><br/><strong>Account access</strong></td>
<td width="50%" align="center"><img src="bookingms/img/2.png" alt="User-facing booking interface" width="100%" /><br/><strong>Client experience</strong></td>
</tr>
</table>

<div align="center">
  <img src="bookingms/img/3.png" alt="Booking management screen" width="94%" />
  <p><em>Booking management interface</em></p>
</div>

### Administrator Dashboard

<div align="center">
  <img src="bookingms/img/admin.png" alt="BookingPro administrator dashboard" width="94%" />
</div>

### User Dashboard

<div align="center">
  <img src="bookingms/img/user.png" alt="BookingPro user dashboard" width="94%" />
</div>

## System Architecture

BookingPro follows a conventional Laravel MVC architecture. Browser requests reach named web routes, controllers execute application logic, Eloquent models interact with MySQL, and Blade templates render the response. Vite manages the configured frontend asset pipeline.

```mermaid
flowchart TD
    A[Browser] --> B[Laravel web routes]
    B --> C[Session authentication]
    B --> P[Public pages and contact]
    C --> D[Application controllers]
    D --> E[AuthController]
    D --> F[BookingController]
    D --> G[UserController]
    D --> H[WebPageController]
    P --> H
    P --> J[ContactController]
    E --> K[Eloquent models]
    F --> K
    G --> K
    H --> K
    K --> M[(MySQL)]
    E --> V[Blade views and redirects]
    F --> V
    G --> V
    H --> V
    J --> V
    V --> A
    classDef front fill:#12476b,stroke:#38bdf8,color:#fff;
    classDef logic fill:#403878,stroke:#a78bfa,color:#fff;
    classDef data fill:#145440,stroke:#34d399,color:#fff;
    class A,B,V front;
    class C,D,E,F,G,H,J,P logic;
    class K,M data;
```

### Authentication flow

```mermaid
flowchart TD
    A[Register or sign in] --> B[Validate submitted fields]
    B --> C{Credentials accepted?}
    C -- No --> D[Return to login with error]
    C -- Yes --> E{Account type}
    E -- 1 --> F[Admin dashboard]
    E -- 2 --> G[User dashboard]
    F --> H[Authenticated web requests]
    G --> H
    H --> I[Logout]
```

New self-registered accounts are created as clients. Registration hashes the supplied password using Laravel's hashing utilities; the login controller uses Laravel authentication and redirects according to account type.

### Booking workflow

```mermaid
sequenceDiagram
    actor U as Signed-in user
    participant R as Web routes
    participant C as BookingController
    participant DB as MySQL via Eloquent
    U->>R: Open booking form
    R->>C: Load form data
    C-->>U: Render Blade form
    U->>R: Submit booking details
    R->>C: Process request
    C->>C: Validate creation fields and select user ID
    C->>DB: Insert booking record
    DB-->>C: Persist result
    C-->>U: Redirect to booking list
```

For client creation, the booking is associated with the signed-in user. Administrator creation accepts a selected user. The personal list filters records using the authenticated user's ID. These creation and listing rules do not currently extend to all edit/delete operations.

## Data Model

The diagram below represents the logical application fields visible in the models and controllers. It is not a claim that every database foreign-key constraint or Eloquent relationship has been defined.

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : associated_with
    USERS {
        bigint id PK
        string name
        string email
        string phone_no
        int user_type
        string password
    }
    BOOKINGS {
        bigint id PK
        string name
        datetime booking_datetime
        int status
        bigint user_id
    }
    WEBPAGES {
        bigint id PK
        string name
        string slug
        text html
        int status
        bigint created_by
        bigint updated_by
    }
```

| Model | Responsibility |
| --- | --- |
| `User` | Account identity, contact information, authentication and account type. |
| `Bookings` | Booking name, scheduled date, status and associated account. |
| `WebPage` | Editable page content, slug, visibility status and audit-related attributes. |

### Booking status convention

| Value | Label in booking form |
| :---: | --- |
| `1` | Booked |
| `2` | Booking cancelled |
| `3` | Booking fulfilled |

Dashboard completion counts use status `3`. The creation validator currently accepts `0` and `1`, so cancellation and fulfillment values need to be reconciled with the form before the full lifecycle is reliable.

### Dynamic website pages

The webpage module stores HTML content and a slug, and the public page controller retrieves content for `/page/{name}`. The administrative listing and dynamic navigation use active-page filtering. Publishing controls and HTML sanitization should be strengthened before untrusted users can manage content.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Framework | Laravel `^12.0` |
| Language | PHP `^8.2` |
| Rendering | Blade, HTML, CSS and Bootstrap-style components |
| Asset tooling | Vite `^6.2.4`, Laravel Vite plugin, Tailwind CSS `^4.0.0` |
| Persistence | MySQL, Eloquent ORM, migrations |
| Authentication | Laravel session authentication and password hashing |
| Development | Composer, Artisan, npm, concurrently |
| Testing | Pest `^3.8`, Laravel testing tools |
| Automation | GitHub Actions workflow (requires configuration fixes) |

## Getting Started

### Prerequisites

- PHP 8.2 or later with the Laravel-required extensions, including PDO MySQL.
- Composer 2.
- MySQL server with access to create a local database.
- Node.js 22 (recommended for local asset tooling) and npm.
- Git.

### 1. Clone and enter the application

```bash
git clone https://github.com/dhruvjindal007/Laravel-Booking-Management-System.git
cd Laravel-Booking-Management-System/bookingms
composer install
npm install
```

> [!IMPORTANT]
> The Laravel application is inside `bookingms/`, not the repository root. Run Artisan, Composer and npm application commands from that directory.

### 2. Configure the environment

<details>
<summary><strong>Windows — Command Prompt</strong></summary>

```cmd
copy .env.example .env
```

</details>

<details>
<summary><strong>Linux / macOS</strong></summary>

```bash
cp .env.example .env
```

</details>

If `.env` already exists, retain it and edit only the values that need updating.

Create a MySQL database in your local MySQL client:

```sql
CREATE DATABASE IF NOT EXISTS bookingms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Update the corresponding entries in `.env`:

```dotenv
APP_NAME=BookingPro
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bookingms
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
```

Use your actual local database username and password; the empty password above is only a local configuration placeholder.

### 3. Initialize Laravel

```bash
php artisan key:generate
php artisan migrate
php artisan migrate:status
```

Confirm that the `users`, `bookings`, `webpages` and framework support tables are available in the database. The user-table migration was reviewed; the full booking and webpage migration inventory could not be independently enumerated. If either domain table is missing, inspect the repository's migrations or obtain the intended schema before starting the app.

### 4. Launch the development environment

```bash
composer run dev
```

This repository defines a Composer script that launches Artisan's local server, the queue listener and Vite together.

Alternatively, use two terminals from `bookingms/`:

```bash
# Terminal 1
php artisan serve
```

```bash
# Terminal 2
npm run dev
```

Visit **http://127.0.0.1:8000** in your browser.

### 5. Create a local account

Open `/signup` and register a client account. For administrator testing, on a database that you own and control, use the Laravel Tinker console to promote your own newly registered account:

```bash
php artisan tinker
```

```php
$user = App\Models\User::where('email', 'your-local-email@example.com')->firstOrFail();
$user->user_type = 1;
$user->save();
exit
```

Replace the placeholder email with your registered local account. Sign out and sign back in to reach the administrator dashboard. The supplied `DatabaseSeeder` creates a generic test user rather than explicitly configuring an administrator, so no default administrator credentials are assumed here.

## Route Reference

The application uses server-rendered web routes and form submissions, rather than a standalone JSON REST API. The following is a grouped reference to `bookingms/routes/web.php`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Landing page |
| GET | `/page/{name}` | Dynamic content by slug |
| GET / POST | `/login` | Login screen and authentication |
| GET / POST | `/signup` | Registration screen and account creation |
| GET | `/logout` | End authentication session |
| POST | `/contact-submit` | Validate contact form |
| GET | `/dashboard/admin` | Administrator dashboard |
| GET | `/dashboard/user` | User dashboard |
| GET | `/booking/all` | All bookings |
| GET | `/booking/my` | Current user's booking list |
| GET / POST | `/booking/add` / `/booking/save` | Create form / save record |
| GET / POST | `/booking/{id}` | Edit form / update record |
| GET / POST | `/booking/delete/{id}` | Delete confirmation / deletion |
| GET | `/user` | User management list |
| GET / POST | `/user/add` / `/user/save` | Create form / save user |
| GET / POST | `/user/{id}` | Edit form / update user |
| GET / POST | `/user/delete/{id}` | Delete confirmation / deletion |
| GET | `/webpage` | Active webpage management list |
| GET / POST | `/webpage/add` / `/webpage/save` | Create form / save webpage |
| GET / POST | `/webpage/{id}` | Edit form / update webpage |
| GET / POST | `/webpage/delete/{id}` | Delete confirmation / deletion |
| GET / POST | `/profile` | View / save current profile |
| GET | `/up` | Framework health endpoint |

Dashboard, booking, webpage, user and profile routes are grouped under `auth` middleware. Administrator-specific authorization and ownership policies are recommended separately; the table describes routes, not permissions.

Inspect the actual registered route list with:

```bash
php artisan route:list
```

## Repository Structure

```text
Laravel-Booking-Management-System/
├── .github/workflows/
│   └── laravel.yml                  # CI workflow
├── bookingms/                       # Laravel application root
│   ├── app/
│   │   ├── Http/Controllers/
│   │   │   ├── AuthController.php
│   │   │   ├── BookingController.php
│   │   │   ├── UserController.php
│   │   │   ├── WebPageController.php
│   │   │   └── ContactController.php
│   │   └── Models/
│   │       ├── User.php
│   │       ├── Bookings.php
│   │       └── WebPage.php
│   ├── bootstrap/app.php
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/DatabaseSeeder.php
│   ├── img/                         # Existing application screenshots
│   ├── resources/views/
│   │   ├── AdminDashboard/
│   │   ├── UserDashboard/
│   │   ├── auth/
│   │   └── dynamic.blade.php
│   ├── routes/web.php
│   ├── tests/
│   ├── .env.example
│   ├── composer.json
│   ├── package.json
│   └── vite.config.js
└── README.md
```

Selected application files and folders; framework-generated and supporting files are omitted for clarity.

## Testing & Quality

Run from `bookingms/`:

```bash
composer run test
npm run build
```

The Composer manifest includes Pest and the Laravel Pest plugin, and the repository contains an example HTTP response test. These commands are provided for local verification; comprehensive test coverage and passing builds have not been established.

<details>
<summary><strong>Continuous integration notes</strong></summary>

The existing `.github/workflows/laravel.yml` is configured for pushes and pull requests to `main`, excluding documentation-only changes. It currently selects PHP 8.0 and runs application commands at repository root. To align it with the code, update the PHP runtime to 8.2 or later, set `defaults.run.working-directory: bookingms`, and ensure the test database is prepared with the necessary schema. Do not interpret the presence of the workflow as a passing CI result.

</details>

## Development Roadmap

Before deploying beyond local development, prioritize authorization and data integrity over additional features.

- [ ] Add server-side role policies for administrative actions and enforce booking ownership.
- [ ] Restrict editable account fields and replace fixed password behavior with validated password-change flows.
- [ ] Unify booking status validation, form options and completion metrics; correct user redirects.
- [ ] Add consistent request validation, not-found handling and safe session lifecycle operations.
- [ ] Enforce webpage publication rules and sanitize stored HTML.
- [ ] Implement actual contact message persistence or delivery.
- [ ] Add authorization, booking lifecycle and profile regression tests; fix CI runtime and working directory.
- [ ] Add availability checks, scheduling conflict prevention, search and pagination as future enhancements.

> [!CAUTION]
> Use only local or disposable test data until these security and validation improvements are implemented. The application is not presented as production-ready, and no payment, real-time availability, email delivery or double-booking prevention is claimed.

### Deployment considerations

For a future production deployment, configure the web server to use Laravel's `public/` directory, set `APP_ENV=production` and `APP_DEBUG=false`, securely provision database credentials and application keys, build assets with `npm run build`, and run database migrations under a controlled release process. Use HTTPS, configure writable runtime directories, and run a queue worker if background jobs are needed. Complete the hardening checklist before public exposure.

## Author

<div align="center">

**Dhruv Jindal**

[![GitHub](https://img.shields.io/badge/GitHub-dhruvjindal007-181717?style=for-the-badge&logo=github)](https://github.com/dhruvjindal007)

Built as a practical exploration of Laravel MVC, relational data management and multi-role web applications.

<sub>The Composer manifest declares MIT metadata for the Laravel application. No standalone repository license was confirmed during review.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102A43,55:176B87,100:38BDF8&height=100&section=footer" alt="Decorative footer" width="100%" />

</div>
