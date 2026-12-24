# ThingsBoard CE and Keycloak — SSO Proof of Concept

**Date:** 2026-12-24  
**Scope:** MSc Cloud Platforms / VaultJect feasibility study  
**Status:** Functional PoC — PASS (operator-reported runtime and browser tests)

## Objective

Verify that ThingsBoard Community Edition can authenticate users through an external OpenID Connect (OIDC) identity provider and reuse a Keycloak login session across distinct clients, without modifying ThingsBoard source code. VaultJect itself is not part of this implementation.

## Environment and design

- Ubuntu 24.04 lab VM on VirtualBox, Docker Compose, and browser access through SSH port forwarding.
- ThingsBoard CE `thingsboard/tb-postgres:3.8.1`, RabbitMQ `rabbitmq:3.12-management`, and Keycloak `quay.io/keycloak/keycloak:26.8.4`.
- The original course Compose file is preserved. `compose.sso-lab.yml` extends it for the PoC. Node-RED and MinIO are not required for this authentication test.
- ThingsBoard and Keycloak share the Compose network. Only their required HTTP ports are published, bound to the VM loopback interface. RabbitMQ is not published to the host in the PoC.
- Keycloak is configured with a persistent data volume, realm `vaultject`, and a common issuer `http://keycloak.test:8180/realms/vaultject`.

The browser resolves `keycloak.test` to `127.0.0.1` using the workstation hosts file and reaches Keycloak through SSH forwarding. ThingsBoard resolves the same name through the Docker network alias. The two paths reach the same identity provider. The applications retain separate accounts, data stores, and authorization policies.

## Reproduction reference

This records the successful lab configuration, not a separately verified clean-install procedure. The realm, clients and users were configured manually; Compose alone does not recreate them.

1. Create a private `.env` using `.env.example` as the variable reference, supply local credentials, and keep it out of Git. The RabbitMQ credentials must be consistent with its persisted database; changing initialization variables does not automatically change an existing RabbitMQ user's password.
2. Validate and start the required services from the repository root:

   ```bash
   sudo docker compose --env-file .env -f docker-compose.yml -f compose.sso-lab.yml config --quiet
   sudo docker compose --env-file .env -f docker-compose.yml -f compose.sso-lab.yml up -d rabbitmq mytb keycloak
   ```

3. Configure SSH forwarding for ports 8080 and 8180, and a workstation hosts entry `127.0.0.1 keycloak.test`. The Keycloak container listens on port 8180 and publishes `127.0.0.1:8180:8180`. Its Compose network alias is `keycloak.test`.
4. Check startup logs and verify the discovery document:

   ```bash
   curl -fsS http://127.0.0.1:8180/realms/vaultject/.well-known/openid-configuration
   ```

   This endpoint requires the `vaultject` realm to exist first. Create the realm through the Keycloak admin console if reproducing with a fresh volume. Its expected issuer is `http://keycloak.test:8180/realms/vaultject`.

## OIDC configuration

In Keycloak, create the realm `vaultject` and a confidential OpenID Connect client `thingsboard`. Enable client authentication and standard flow (authorization code); leave unused flows and Authorization Services disabled. Register the exact valid redirect URI `http://127.0.0.1:8080/login/oauth2/code/`. Keep the generated client secret private.

In ThingsBoard, configure Security > OAuth 2.0 with a Custom provider, client ID `thingsboard`, the corresponding client secret, Web platform and POST client authentication (`client_secret_post`). Use these discovery-derived endpoints:

| Setting | Value |
| --- | --- |
| Authorization URI | `http://keycloak.test:8180/realms/vaultject/protocol/openid-connect/auth` |
| Access token URI | `http://keycloak.test:8180/realms/vaultject/protocol/openid-connect/token` |
| User info URI | `http://keycloak.test:8180/realms/vaultject/protocol/openid-connect/userinfo` |
| JSON Web Key URI | `http://keycloak.test:8180/realms/vaultject/protocol/openid-connect/certs` |
| Scope | `openid profile email` |

Use the BASIC mapper with `email` as the user name and email attribute, `given_name` and `family_name` as name attributes. Keep automatic user creation and activation disabled. Enable OAuth2 for domain `127.0.0.1:8080` and associate the Keycloak provider. For the controlled test, create a non-admin Keycloak identity and, for the positive case, a ThingsBoard Customer User with the same test email. No actual user passwords, secrets or session tokens are included here.

## Verification results

| Check | Result | Evidence |
| --- | --- | --- |
| Compose and port mapping | PASS | Effective port target/published 8180; `docker port` confirmed |
| Keycloak startup and persisted realm | PASS | Startup log and HTTP 200 discovery response after recreation |
| ThingsBoard-to-Keycloak connectivity | PASS | Docker DNS lookup and discovery response with matching issuer |
| Authorization request | PASS | Browser redirect contained `response_type=code`, client ID, expected scopes and exact callback |
| Test A: identity exists only in Keycloak | PASS | ThingsBoard rejected access with `User not found` |
| Test B: matching local Customer User exists | PASS | Successful ThingsBoard login using existing Keycloak session |
| Test C: cross-client SSO | PASS | In a new private browser session, login to Keycloak Account Console followed by ThingsBoard login without entering credentials again |

Test C uses Keycloak's built-in Account Console as the second client, not VaultJect. The successful browser flow provides functional evidence of the token exchange and user mapping; tokens were not independently inspected. These are lab observations reported during the session, not automated regression tests.

## Engineering notes and boundaries

- The original port mismatch was corrected by matching the published target with Keycloak's configured HTTP listener. Docker DNS and port publishing solve different networking problems.
- `SNMP_ENABLED=false` was used in the SSO override because SNMP is not required for the test. ThingsBoard became accessible after this change and recreation; an independent root-cause test was not performed.
- `curl` was temporarily installed in the running ThingsBoard container for diagnostics. It is not part of the original image and disappears on container recreation. It is not a deployment dependency.
- Keycloak `start-dev`, embedded H2 storage and plain HTTP are lab-only choices. They are not a production security design. Elevated CPU usage was observed and not benchmarked.
- Resource-level authorization, cross-client logout, fresh-install reproducibility and production hardening remain untested. Automatic user provisioning is intentionally disabled.

## Conclusion

The tested ThingsBoard CE release supports functional external OIDC authentication and cross-client SSO using Keycloak. This establishes feasibility for the proposed VaultJect integration. Implementing VaultJect as a separate OIDC client, and defining its own project authorization rules, remains future MSc work.
