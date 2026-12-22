# RealTimeAPIPro

A Laravel 10 authentication API with localized responses (English / Arabic), OTP email verification, role-based permissions and a Stripe Checkout demo.

## Features

- Register, login, profile update, forgot / reset password with Laravel Sanctum
- Email verification and password reset by one-time code (`ichtrojan/laravel-otp`)
- Every route is prefixed by `{locale}` (`en` / `ar`); a `SetAppLang` middleware switches the language of responses
- `LoggedIn` event with listeners that send a login notification and a welcome mail
- Roles and permissions management for admins with `spatie/laravel-permission`
- Stripe Checkout session and success page (`/checkout`)
- Redis (Predis) for cache and queues

## Endpoints (prefix `/api/{locale}`)

| Method | Path | Auth |
| --- | --- | --- |
| POST | `/register`, `/login` | — |
| POST | `/forget-password`, `/reset-password` | — |
| GET / PUT | `/profile` | Bearer token |
| POST | `/email-verification` | Bearer token |
| GET | `/resend-email-verification` | Bearer token |
| CRUD | `/admin/role-permission` | Bearer token |

## Run locally

```bash
composer install
cp .env.example .env   # set DB, MAIL, REDIS and STRIPE_* keys
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

## Stack

PHP 8.1 · Laravel 10 · Sanctum · Spatie Permission · Redis · Stripe
