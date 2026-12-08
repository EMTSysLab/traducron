# Security Model

## 1. Security objectives

Traducron should minimise attack surface, avoid unnecessary data collection, and provide technically honest explanations. It is an informational toolkit, not a command execution environment.

## 2. Command analysis

- Never execute, evaluate, or pass user input to a shell.
- Do not use `eval`, `exec`, shell subprocesses, or equivalent execution mechanisms for command analysis.
- Treat command input as untrusted text.
- Use a parser with explicit grammar and bounded input sizes.
- Clearly distinguish fully recognised syntax from partial or unknown syntax.
- Risk detection is heuristic. A missing warning must never be interpreted as proof that a command is safe.
- Do not make claims about the safety of a command's full effects, environment, aliases, functions, or shell expansion.

## 3. Cryptography

- Use the Web Crypto API for security-sensitive random generation.
- Generate random values with `crypto.getRandomValues()`.
- Do not implement cryptographic primitives manually.
- Do not use general-purpose hashes such as SHA-256 to store passwords. If password storage is ever introduced, it requires a dedicated password-hashing design and separate review.
- Never claim that a generated password is secure without describing relevant length and character-set assumptions.

## 4. Browser security

- Avoid third-party scripts and runtime dependencies.
- Apply a restrictive Content Security Policy when deployment headers are available.
- Avoid unsafe HTML injection; render user-provided text as text.
- Keep dependencies minimal, pinned, and regularly reviewed.
- Do not store secrets or sensitive command input in persistent browser storage by default.

## 5. Input handling

- Set reasonable input length and complexity limits.
- Handle malformed and adversarial input without freezing the interface.
- Avoid catastrophic regular-expression behaviour in application-owned patterns.
- Validate data at module boundaries and return explicit errors.

## 6. Release and maintenance

- Run automated tests and dependency/security checks before releases.
- Review dependency changes before merging them into the release branch.
- Publish releases deliberately; the project has a single maintainer.
- Document known limitations and security-relevant changes.

## 7. Reporting

Security concerns should be reported privately to the maintainer where possible, rather than disclosed publicly before assessment. A dedicated security contact will be documented if one is established.
