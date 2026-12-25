# Security Policy / Sicherheitsrichtlinie

> **Language:** English | [Deutsch](#deutsch)

---

## English

### Supported Versions

| Version | Supported | Notes |
|---|---|---|
| `0.1.x` (`master`) | Yes | Active security fixes |

### Trust Boundary & Security Model

Rinnsal is designed as a **local-first, zero-dependency Python stdlib** infrastructure layer:

- **Zero external runtime dependencies**: Only Python standard library modules (`sqlite3`, `urllib`, `subprocess`, `json`, `pathlib`).
- **Environment-based secrets**: Connector tokens (`RINNSAL_TELEGRAM_TOKEN`, `RINNSAL_DISCORD_TOKEN`, `RINNSAL_HA_TOKEN`) are read exclusively from environment variables — never commit `rinnsal.json` or credentials.
- **Path traversal protection (CWE-22)**: Chain names are validated via `validate_chain_name()` before constructing paths under `chains/`, `logs/`, and `state/`.
- **Unprivileged execution (`RunAsInvoker`)**: Rinnsal requires no administrator/root privileges and stores default SQLite data under `~/.rinnsal/rinnsal.db`.

### Reporting a Vulnerability (Private Disclosure)

Please **do not** report security vulnerabilities through public GitHub issues.

1. Contact the maintainer privately by email at `kontakt@lukas-geiger-ai.de`.
2. GitHub Private Vulnerability Reporting is currently **disabled** for this repository (`enabled: false`), so please use the email address above.

**Response timing:**
- Initial acknowledgment and triage: **as soon as possible** (no fixed SLA is promised).
- Coordinated fix and disclosure once verified.

---

<a id="deutsch"></a>

## Deutsch

### Unterstützte Versionen

| Version | Unterstützt | Hinweis |
|---|---|---|
| `0.1.x` (`master`) | Ja | Aktive Sicherheitskorrekturen |

### Vertrauensgrenze & Sicherheitsmodell

Rinnsal ist als **local-first, abhängigkeitsfreie Python-Stdlib-Schicht** konzipiert:

- **Keine externen Laufzeitabhängigkeiten**: Ausschließlich Python-Standardbibliothek (`sqlite3`, `urllib`, `subprocess`, `json`, `pathlib`).
- **Secrets über Umgebungsvariablen**: Connector-Tokens (`RINNSAL_TELEGRAM_TOKEN`, `RINNSAL_DISCORD_TOKEN`, `RINNSAL_HA_TOKEN`) werden ausschließlich über Umgebungsvariablen bezogen — `rinnsal.json` und Zugangsdaten niemals committen.
- **Path-Traversal-Schutz (CWE-22)**: Chain-Namen werden vor Dateizugriffen in `chains/`, `logs/` und `state/` über `validate_chain_name()` validiert.
- **Unprivilegierte Ausführung (`RunAsInvoker`)**: Rinnsal benötigt keine Administrator-/Root-Rechte und speichert Standard-SQLite-Daten unter `~/.rinnsal/rinnsal.db`.

### Sicherheitslücken vertraulich melden

Bitte melde Sicherheitslücken **nicht** über öffentliche GitHub-Issues.

1. Kontaktiere den Maintainer vertraulich per E-Mail unter `kontakt@lukas-geiger-ai.de`.
2. GitHub **Private Vulnerability Reporting** ist für dieses Repository derzeit **deaktiviert** (`enabled: false`); nutze daher bitte die genannte E-Mail-Adresse.

**Reaktionszeit:**
- Erste Rückmeldung und Triage: **so schnell wie möglich** (keine verbindliche SLA-Frist).
- Koordinierte Behebung und Veröffentlichung nach Verifikation.
