# Subscription and Payment Management

A Laravel application for offering subscription plans with a Moyasar credit card checkout form. An administrative dashboard manages plans, merchants, users, and payment records.

## Features

- **Subscription plans:** visitors can view active plans and enter their name and email to open the subscription checkout.
- **Moyasar checkout:** the checkout page loads the Moyasar payment form for credit card payments in Saudi riyals.
- **Administration:** manage subscription plans and their features, merchants, and users.
- **Payment records:** view, filter, and delete payments, including successful and failed transactions.
- **Access control:** administrative middleware and Spatie Laravel Permission checks.
- **Localization:** a route for switching between Arabic and English, with Arabic translation files.

The current checkout view uses a Moyasar test configuration and redirects to Moyasar's own thank-you page. The repository does not include a server-side callback that records Moyasar payments automatically.

## Tech stack

PHP 8.2+, Laravel 11, Blade, SQLite (default), Spatie Laravel Permission, Spatie Media Library, Moyasar JavaScript SDK.

## Getting started

**Prerequisites:** Git, PHP 8.2 or later, Composer, Node.js and npm, and PHP with SQLite and PDO SQLite.

```bash
git clone https://github.com/munthir100/paymentSystem.git
cd paymentSystem
composer install
cp .env.example .env
php artisan key:generate
```

The example environment uses SQLite. Create the database file, which the default Laravel configuration expects at `database/database.sqlite`:

```bash
touch database/database.sqlite
```

```bash
php artisan migrate --seed
npm install
npm run build
php artisan serve
```

Open [http://localhost:8000](http://localhost:8000).

The dashboard is available at [http://localhost:8000/dashboard/login](http://localhost:8000/dashboard/login).

To use your own Moyasar settings, edit the `Moyasar.init` configuration in `resources/views/subscriptionPalns/subscribe.blade.php`. Use only a publishable key in that browser-side code.

## Project structure

```text
.
├── app/
│   ├── Filters/                    # Filters for dashboard lists
│   ├── Http/
│   │   ├── Controllers/            # MainController.php: public subscription flow
│   │   │   └── Dashboard/          # Admin controllers
│   │   ├── Middleware/             # Admin access and locale
│   │   └── Requests/               # Validation
│   ├── Models/                     # Merchants, plans, payments, users, statuses
│   └── Observers/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── lang/
│   └── views/
├── routes/
│   ├── web.php                     # Public routes
│   └── dashboard.php               # Dashboard routes
└── plan.yaml                       # Data model notes
```

## Author

[Monzer Omer](https://github.com/munthir100)
