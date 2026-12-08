# Privacy Principles

## 1. Default position

Traducron is designed to process user input locally in the browser. Core features must not require an account, backend processing service, or remote storage.

## 2. Data minimisation

- Do not collect personal data unless a clearly justified feature requires it.
- Do not include advertising, analytics, tracking pixels, or behavioural profiling.
- Do not transmit command text, cron expressions, regular expressions, generated passwords, or other tool inputs to external services.
- Do not persist user input by default.

## 3. Network activity

The application may need network access to obtain the initial application files and explicitly requested updates. After installation or caching, core tools should work offline.

Any future feature that introduces network communication must document:
- what data is transmitted;
- the destination and purpose;
- whether transmission is optional;
- how the user is informed and can disable it.

## 4. Local storage

If local preferences or saved configurations are introduced, store only what is necessary, explain the behaviour, and provide a clear way to clear the data. Secrets and generated credentials must not be persisted by default.

## 5. Transparency

Privacy claims must match the implemented behaviour. Changes to network requests, storage, telemetry, or third-party dependencies require review of this document.
