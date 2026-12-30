# Accounting System

An accounting and inventory system for businesses with several branches.

## Features

- Sales and purchase invoices, with returns
- Inventory lots, stock movements, transfers and alerts
- Customer and supplier accounts, payments and printable statements
- Treasury, expenses and journal entries
- Daily closing reports

## Tech stack

PHP 8.2, Laravel 11, Livewire 3, Tailwind CSS, Vite

## Run it locally

```sh
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```
