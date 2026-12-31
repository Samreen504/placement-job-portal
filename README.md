# Job & Application Tracker Portal

A web-based Job & Application Tracker Portal that helps users find job opportunities and manage their job applications.

## Project Overview

This project is being developed as part of a web development internship. It uses Laravel, Vue.js, Inertia.js, and Tailwind CSS.
## Prerequisites

Make sure the following tools are installed:

- PHP 8.3 or higher
- Composer
- Node.js and npm
- MySQL
- Git
## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd placement-job-portal
```

### 2. Install PHP dependencies

```bash
composer install
```

### 3. Install JavaScript dependencies

```bash
npm install
```

### 4. Configure environment variables

```bash
copy .env.example .env
```

### 5. Generate application key

```bash
php artisan key:generate
```

### 6. Configure the database

Create a MySQL database named `placement_job_portal`.

Update the database settings in the `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=placement_job_portal
DB_USERNAME=root
DB_PASSWORD=
```

### 7. Run database migrations

```bash
php artisan migrate
```

### 8. Build frontend assets

```bash
npm run build
```

### 9. Start the development server

```bash
composer run dev
```
## Development Environment

The project was set up and tested using the following versions:

- PHP: 8.3.38
- Laravel: 13.50.0
- Composer: 2.10.3
- Node.js: 22.24.0
- npm: 10.9.9
- MySQL: 8.4.3
- Git: 2.47.1