<p align="center"><img src="/art/logo.svg" alt="Logo Laravel Sanctum"></p>

<p align="center">
    <a href="https://github.com/xaamin/sanctum/actions"><img src="https://github.com/xaamin/sanctum/workflows/tests/badge.svg" alt="Build Status"></a>
    <a href="https://packagist.org/packages/xaamin/sanctum"><img src="https://img.shields.io/packagist/dt/xaamin/sanctum" alt="Total Downloads"></a>
    <a href="https://packagist.org/packages/xaamin/sanctum"><img src="https://img.shields.io/packagist/v/xaamin/sanctum" alt="Latest Stable Version"></a>
    <a href="https://packagist.org/packages/xaamin/sanctum"><img src="https://img.shields.io/packagist/l/xaamin/sanctum" alt="License"></a>
</p>

## Introduction

Sanctum provides a featherweight authentication system for SPAs and simple APIs.

## Installation

This package requires PHP >= 8.0 and Laravel >= 9 (Laravel 13 requires PHP >= 8.3).

Step 1 - Install the package on your project
```
composer require xaamin/sanctum
```

Step 2 - The service provider is registered automatically through Laravel package discovery. If you have disabled discovery, add `Laravel\Sanctum\SanctumServiceProvider::class` to `bootstrap/providers.php` (Laravel 11+) or to the `providers` array in `config/app.php` (Laravel 9/10).

Step 3 - Use `sanctum` as your driver for `api` guard in your `config/auth.php` file, copy the auth config file sample from [here](https://raw.githubusercontent.com/xaamin/sanctum/main/config/sanctum.php).
```
'guards' => [
    'api' => [
        'driver' => 'sanctum',
        'provider' => 'users',
        'hash' => false,
    ],
],
```

## Official Documentation

Documentation for Sanctum can be found on the [Laravel website](https://laravel.com/docs/sanctum).

## Contributing

Thank you for considering contributing to Sanctum! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

Please review [our security policy](https://github.com/xaamin/sanctum/security/policy) on how to report security vulnerabilities.

## License

Sanctum is open-sourced software licensed under the [MIT license](LICENSE.md).
