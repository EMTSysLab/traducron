# Architecture

## 1. Architectural direction

Traducron is planned as a static, client-side web application. Core domain logic must remain independent from the UI framework so it can be reused by a Progressive Web App and, if justified later, a desktop wrapper.

## 2. Proposed technology

- Astro for the application shell and static delivery.
- TypeScript for application and domain code.
- Tailwind CSS for styling, subject to accessibility and maintainability review.
- Vitest for unit and component-level logic tests.
- Playwright for browser-level end-to-end tests.
- A static web server such as Caddy for deployment.

Dependency versions will be selected and pinned during implementation. This document records architectural intent, not an installed or validated stack.

## 3. Logical layers

1. **Domain:** pure parsers, validators, calculators, converters, and formatters.
2. **Application:** use cases, state coordination, and feature orchestration.
3. **Presentation:** accessible UI components and pages.
4. **Platform:** browser APIs such as Web Crypto, storage, and service workers.

Domain modules must not depend on presentation components or network services.

## 4. Offline-first requirements

- Bundle application code, fonts, icons, and required assets locally.
- Avoid runtime dependencies on CDNs or third-party hosted scripts.
- Use a service worker to cache the application shell and static assets.
- Version and update caches deliberately; do not allow stale application assets to persist indefinitely.
- Ensure all core tools remain usable when offline.
- Do not make network availability a precondition for calculations or parsing.

## 5. Internationalisation

- Keep translation resources separate from domain logic.
- Use English as the canonical source locale and Spanish as the first translation.
- Define locale selection and fallback behaviour centrally.
- Keep command syntax, code samples, and machine-readable tokens locale-neutral.

## 6. Data flow

User input is handled in the browser, passed to a domain function, and rendered as a result. The normal processing path must not send input to a remote endpoint.

## 7. Testing strategy

- Unit tests for parsers, converters, calculations, and security-sensitive edge cases.
- Property-based or table-driven tests where useful for input ranges and conversions.
- End-to-end tests for critical user journeys and offline behaviour.
- Accessibility checks for keyboard operation, focus management, and semantic structure.

## 8. Deployment direction

The first deployment target is static hosting. A future self-hosted deployment may use a hardened static web server container. No container, VM, or production deployment is part of the initial repository foundation.

A desktop wrapper (for example, Tauri) may be evaluated later. It is not part of the initial implementation scope.
