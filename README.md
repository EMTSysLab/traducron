# Traducron

**Linux Administration & Automation Toolkit**

Traducron is a privacy-first toolkit for Linux administrators and DevOps practitioners. It brings practical command-line explainers, configuration builders, validators, and calculators together in one fast, accessible interface.

The project is designed for personal use first and broader community use over time. It is intended to be multilingual, offline-capable, and useful without sending user input to a server.

## Project principles

- **Local-first:** process user input in the browser; no application backend is required for core tools.
- **Privacy by design:** no telemetry, advertising, tracking, or unnecessary external requests.
- **Offline by design:** keep application logic and assets self-contained so the application can work offline.
- **Safe by default:** explain and analyse commands; never execute user-supplied commands.
- **Multilingual:** English is the source language for the project; Spanish is the first planned translation.
- **Open development, single maintainer:** the repository is public, while project implementation and release decisions remain with the maintainer.

## Planned toolkit

- Cron expression parser, explainer, and visual builder.
- Linux permissions calculator for `chmod` and `chown`.
- Linux command-line analyser with risk warnings.
- systemd `OnCalendar` helper and Cron conversion.
- Regular expression tester and recipe library.
- IPv4/IPv6 CIDR calculator and encoding utilities.
- Secure random password and token generator using the Web Crypto API.

The list is a product direction, not a claim that these features are already implemented.

## Product status

Traducron is in its initial planning and foundation stage. Features, interfaces, and technical choices may change as requirements are validated.

## Documentation

- [Product requirements](docs/PRD.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security model](docs/SECURITY.md)
- [Privacy principles](docs/PRIVACY.md)
- [Roadmap](docs/ROADMAP.md)
- [Maintainer and contribution policy](CONTRIBUTING.md)

## Development

The initial architecture is planned around a static web application using Astro, TypeScript, and locally bundled assets. Automated tests will use Vitest and Playwright. The exact dependency versions will be selected and pinned when implementation begins.

No backend or database is planned for core functionality.

## License

The project license has not yet been selected. Until a license is added, all rights are reserved by the copyright holder. Do not assume that the public availability of this repository grants permission to reuse, modify, or redistribute its contents.
