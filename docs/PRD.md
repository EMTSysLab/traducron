# Product Requirements Document

## 1. Product summary

Traducron is a multilingual, privacy-first toolkit for Linux administration and automation. It provides focused utilities that help users understand, construct, validate, and convert common Linux configuration and command-line inputs.

The first release targets individual Linux administrators and DevOps practitioners. The product should remain approachable to learners without compromising technical accuracy.

## 2. Goals

- Consolidate frequently used Linux administration utilities in one interface.
- Explain technical inputs clearly, with precise terminology and actionable warnings.
- Keep core processing entirely client-side.
- Support offline use as a first-class requirement.
- Provide an accessible, responsive, professional interface.
- Support additional languages without duplicating application logic.

## 3. Non-goals

- Executing shell commands or scripts.
- Managing remote hosts or storing infrastructure credentials.
- Providing a general-purpose terminal or shell emulator.
- Sending user input to a hosted processing service.
- Requiring user accounts, analytics, or a database for core features.

## 4. Target users

- Linux system administrators.
- DevOps, platform, and SRE practitioners.
- Technical students and Linux learners.

## 5. Functional scope

### 5.1 Cron

- Parse standard five-field cron expressions and documented macros.
- Explain each field and show upcoming scheduled occurrences.
- Support an explicit timezone, with the browser's local timezone available as a default.
- Provide a visual expression builder.
- Explain day-of-month/day-of-week OR semantics.
- Document implementation-specific syntax and daylight-saving-time limitations.

### 5.2 Linux permissions

- Model read, write, and execute permissions for owner, group, and others.
- Convert between symbolic, octal, and textual representations.
- Explain SUID, SGID, and sticky bits.
- Include common presets such as 600, 644, and 755.
- Generate `chown` examples.
- Distinguish directory semantics from regular-file semantics.
- Warn about broadly permissive modes such as 777 and 666.

### 5.3 Command analyser

- Parse command text without invoking a shell.
- Explain recognised commands, options, and arguments.
- Provide coverage metadata for supported syntax.
- Detect selected destructive or high-impact patterns, including recursive deletion, disk-writing operations, synchronisation deletion flags, and dangerous redirections.
- Never claim that an unrecognised or partially parsed command is safe.

### 5.4 systemd calendar helper

- Explain supported `OnCalendar` expressions.
- Convert between Cron and systemd calendar expressions where semantics can be preserved.
- Clearly identify conversions that are approximate or unsupported.

### 5.5 Regular expressions

- Provide an interactive regex tester.
- Include documented recipes and examples.
- Keep matching and validation local to the browser.

### 5.6 Additional utilities

- IPv4 and IPv6 CIDR calculations.
- Base64 and URL encoding/decoding.
- JSON formatting and validation.
- Secure random password and token generation using `crypto.getRandomValues()`.

## 6. Internationalisation

- English is the canonical source language for interface strings and technical documentation.
- Spanish is the first planned translation.
- All user-facing strings must be externalised; do not embed interface copy in business logic.
- Use stable translation keys and a documented fallback language.
- Format dates, numbers, and other locale-sensitive values using standard internationalisation APIs where appropriate.
- Technical syntax, command names, and configuration tokens must never be translated.

## 7. Quality attributes

- Responsive layout and keyboard accessibility.
- No third-party runtime scripts, analytics, advertising, or tracking.
- Core tools work without network access after the application has been installed or cached.
- Deterministic, unit-tested parsing and conversion logic.
- Clear error states and explicit limits of supported syntax.
- No silent data transmission.

## 8. Success criteria

A feature is ready when its supported syntax and limitations are documented, its core logic has automated tests, its interface is keyboard-accessible, and it does not require a network service for normal operation.
