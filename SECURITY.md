# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | ✅        |
| < 1.0   | ❌        |

## Reporting a Vulnerability

If you discover a security vulnerability in Monolith, please report it responsibly:

- **Email:** Support@monolith-ai.store
- **Subject:** `[SECURITY] Monolith Vulnerability Report`

Please include:
- A description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline
- **Acknowledgment:** Within 48 hours
- **Initial assessment:** Within 7 days
- **Fix and disclosure:** Coordinated with the reporter

Please do **not** open public issues for security vulnerabilities. We will coordinate disclosure with you.

## Security Model

Monolith is designed as a sovereign, zero-cloud system. Key security principles:
- All inference runs locally by default
- No telemetry or phone-home
- P2P mesh uses Ed25519 cryptographic identity
- Terminal sessions run under Win32 Job Objects