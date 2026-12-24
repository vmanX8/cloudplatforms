# Cloud Platforms

MSc Cloud Platforms coursework, laboratory configurations and integration experiments.

## Laboratory configurations

- [Original course Docker Compose](docker-compose.yml)
- [ThingsBoard and Keycloak SSO lab override](compose.sso-lab.yml)
- [Environment variable template](.env.example)

The original course configuration is preserved. Additional integration experiments use separate Compose overrides.

## ThingsBoard and Keycloak SSO Proof of Concept

A functional OAuth 2.0 / OpenID Connect integration between ThingsBoard Community Edition and Keycloak.

- ThingsBoard CE 3.8.1
- Keycloak 26.8.4
- Docker Compose and RabbitMQ
- Authorization Code Flow
- Controlled local user mapping
- Verified cross-client Single Sign-On

The experiment establishes authentication feasibility for the proposed VaultJect MSc application. VaultJect itself has not yet been integrated.

[Technical report, configuration and verification results](docu/THINGSBOARD-KEYCLOAK-SSO.md)

## Academic material

Course lecture documents are organized in the [docu](docu/) directory.

## Security and scope

This repository contains educational laboratory configurations, not production-ready deployments.

Local credentials must be stored in an ignored `.env` file. Never commit passwords, client secrets or authentication tokens.
