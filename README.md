# Authorized Security Lab Dossier

Authorized cybersecurity lab threat model and rules of engagement for an
intentionally vulnerable cybersecurity training laboratory.

## Overview

This dossier documents the authorized scope, asset inventory, trust boundaries,
data flows, STRIDE threat model, abuse cases, ranked mitigations, and rules of
engagement for a controlled cybersecurity training laboratory at RabTech
Academy (Batch AUG-2026).

## Contents

- **Sameh_Authorized_Security_Lab_Dossier.docx** — Full lab dossier document
  covering purpose, written authorization, asset inventory, trust boundaries,
  data-flow diagrams, threat model, abuse cases, mitigations, and rules of
  engagement.

- **LICENSE** — MIT License

## Purpose

This is an educational cybersecurity lab dossier documenting authorized testing
scope and procedures. It is intended for learning and demonstration purposes
only.

## Authorization Scope

Testing is permitted only against explicitly authorized assets:

| Asset | Environment | IP / URL |
|-------|-------------|----------|
| LAB-01 | Isolated localhost | http://127.0.0.1:8080 |
| LAB-02 | Private host-only network | 192.168.56.20 |

Any system, IP address, URL, service, or device not explicitly listed is out of
scope.

## Security

- No production systems or personal devices are in scope.
- No denial of service or third-party scanning is authorized.
- No persistence or outbound traffic is permitted on lab assets.
- Test credentials and secrets must be redacted and not published.

## License

MIT License. See LICENSE file for details.
