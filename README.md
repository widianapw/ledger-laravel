# Ledger

Ledger is a Laravel and Filament web app for recording income and expenses. It groups transactions into categories and shows where money comes from and where it goes over a selected date range.

![Ledger dashboard with category and income and expense charts](docs/dashboard.png)

The dashboard and [transactions table](docs/transactions.png) use fictional records.

## Features

- Add and edit income and expense transactions.
- Organize records into categories and subcategories.
- Filter the transaction list by category, type, and date.
- Compare totals by category and by transaction type on the dashboard.

## Run locally

Use PHP 8.2 or newer with SQLite support, Composer, and Node.js with npm. From the repository directory:

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm install
npm run build
php artisan make:filament-user
php artisan serve
```

Open [the Ledger panel](http://127.0.0.1:8000/app) and sign in as the user you created. Add a category and subcategory, then record transactions within the dashboard’s date range to populate the charts.

Run the existing tests with `php artisan test`.
