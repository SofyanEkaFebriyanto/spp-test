# Spp Test

SPP tuition-payment admin for UKK RPL — Laravel app managing students, classes, SPP fees and payments with role-based access.

![GitHub release](https://img.shields.io/github/v/release/SofyanEkaFebriyanto/spp-test?label=release) ![GitHub license](https://img.shields.io/github/license/SofyanEkaFebriyanto/spp-test) ![Repo size](https://img.shields.io/github/repo-size/SofyanEkaFebriyanto/spp-test) ![Last commit](https://img.shields.io/github/last-commit/SofyanEkaFebriyanto/spp-test)

## Features

- Students, classes (kelas), SPP fee tiers, and payments
- Role-based UI (admin/petugas/siswa) via `RoleMiddleware`
- UKK RPL brief PDF kept in-repo for traceability

## Tech stack

Node.js / npm (React/Vite), PHP / Laravel, Docker

## Getting started

```bash
composer install
cp .env.example .env   # then set DB credentials
php artisan key:generate
php artisan migrate
php artisan serve
```

Frontend assets, if present:

```bash
npm install && npm run dev
```

## Project structure

- `.editorconfig`
- `.env.example`
- `.gitattributes`
- `.gitignore`
- `Dockerfile`
- `README.md`
- `UKK RPL - Aplikasi Pembayaran SPP.pdf`
- `app`
- `artisan`
- `bootstrap`
- `composer.json`
- `composer.lock`
- `config`
- `database`
- `nixpacks.toml`
- `package-lock.json`
- `package.json`
- `phpunit.xml`

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first,
and follow our [Code of Conduct](CODE_OF_CONDUCT.md). Questions and ideas are
welcome in [GitHub Discussions](https://github.com/SofyanEkaFebriyanto/spp-test/discussions) —
please search existing threads before opening a new one.

Found a security issue? See [SECURITY.md](SECURITY.md) for how to report it
privately.

## License

Licensed under the [MIT License](LICENSE).

---
Maintained by [Sofyan Eka Febriyanto](https://github.com/SofyanEkaFebriyanto) · Portfolio: [sefy.my.id](https://sefy.my.id)
