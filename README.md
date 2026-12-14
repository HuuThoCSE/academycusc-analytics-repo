# Open edX Analytics

Learning Analytics integration for Open edX.

## Technology Stack

| Component | Version |
|---|---|
| Tutor | 22.0.4 |
| Aspects | 9.1.0 |
| Platform Plugin Aspects | 4.1.0 |
| Event Routing Backends | 10.1.0 |
| ClickHouse | 25.8 |
| Vector | 0.54.0 |
| Python | 3.12 |

## Architecture

- Open edX Django App Plugin
- Central Tutor Plugin configuration
- ClickHouse Analytics Database
- Vector Event Ingestion
- Apache Superset Dashboard
- dbt Reporting Models

## Repository Structure

- deployment/: Docker images and dependencies
- config/: Central configuration integration
- scripts/: Installation and operation scripts
- tests/: Integration and acceptance tests
- reports/: Local diagnostic reports
- docs/: Technical documentation
- .github/workflows/: CI/CD workflows

## Deployment Targets

- Tutor Dev
- Tutor Local Production

## Configuration Policy

All platform configuration is managed through the
central platform_config.py Tutor plugin.

Generated Tutor environment files must not be
modified manually.

## Security

Personal information, credentials, runtime data,
database backups and raw tracking logs must not
be committed to this repository.

## Implementation Status

- Development runtime: verified
- Database migration: verified
- Aspects initialization: verified
- Historical data backfill: verified
- Superset health check: verified
- Live xAPI ingestion: pending
- OAuth SSO: pending
- Dashboard authorization: pending
- Local production deployment: pending
