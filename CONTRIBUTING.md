# Contributing to Spp Test

Thanks for considering a contribution! This is a small, mostly solo-maintained
project, so clear, focused pull requests help a lot.

## Ground rules

- Be kind and constructive — see our [Code of Conduct](CODE_OF_CONDUCT.md).
- Keep changes focused: one PR, one concern.
- Match the existing style of the surrounding code.

## Development setup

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

## Before opening a PR

1. Run whatever tests/build the project has (`Blade`: check for a test command
   in the manifest — `npm test`, `go test ./...`, `php artisan test`, or
   `pytest` as applicable) and make sure they pass.
2. Update the README/docs if you changed behavior or commands.
3. Describe *why* in the PR description, and link the related issue if there is one.

## Reporting bugs

Use the bug-report issue template and include steps to reproduce plus the
environment you ran. Security vulnerabilities should NOT be public issues —
see [SECURITY.md](SECURITY.md).

## Questions

Start a thread in [GitHub Discussions](https://github.com/SofyanEkaFebriyanto/spp-test/discussions)
instead of opening an issue.
