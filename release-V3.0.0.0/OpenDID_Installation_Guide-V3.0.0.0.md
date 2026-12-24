# OpenDID Installation Guide — Manual — v3.0.0.0

## 1. OpenDID Introduction

This guide describes manual installation of OpenDID 3.0 servers. The integrated release version is 3.0.0.0 and individual server build versions are 3.0.0. Proxy relays OpenDID VC issuance and revocation between the Holder app and Issuer. It needs no entity registration, wallet, or DID. OID4VCI issuance is provided by Issuer as a separate protocol path.

## 2. Installation Overview

Install the database and selected ledger backend, then TA and API Gateway. Configure and start Issuer, Verifier, CA, Wallet, Proxy, and Demo. Register only entities that require registration. Complete administrator setup before end-to-end issuance and presentation tests.

## 3. System Requirements

See [System Requirements](./OpenDID_System_Requirements.md). The default Orchestrator port map can be used as a local reference even when starting services manually. The defaults are TA 8090, Issuer 8091, Verifier 8092, API 8093, CA 8094, Wallet 8095, Proxy 8097, Ledger Service 8098, and Demo 8099. Check every server's own configuration because ports and backend URLs may be overridden.

## 4. Prerequisites

Install Java 21, Git, and the PostgreSQL tools for your environment. If you use the supplied Docker scripts, run the Compose and Bash checks in [System requirements](./OpenDID_System_Requirements.md). Use each repository’s Gradle wrapper.

### 4.1. Source and version

Check the target versions in the [QA plan](./QA-PLAN-V3.0.0.0.md#scope-and-versions). Check out the `V3.0.0` tag for TA, Issuer, Verifier, CA, Wallet, Demo, and Ledger Service. For API Gateway and Proxy, use the QA commits in the documentation URLs in section 5.1. For example, check out TA and Proxy as follows.

```bash
git clone --branch V3.0.0 https://github.com/OmniOneID/did-ta-server.git
git clone --branch release/QA-v3.0.0 https://github.com/OmniOneID/did-proxy-server.git
git -C did-proxy-server checkout --detach 8654bcde597325aa1268a461d6f18844cfc5c987
```

If the QA branch has been deleted, clone without `--branch release/QA-v3.0.0`. In that repository, run `git fetch origin <commit SHA>` followed by `git checkout --detach <commit SHA>`. Use a fresh directory if an existing checkout has local changes. Check `version = '3.0.0'` in each `build.gradle` and record `git rev-parse HEAD` in the QA log.

### 4.2. Database, ledger, and configuration

Prepare a PostgreSQL database and account for each service below. The table lists the `dev` profile files under `src/main/resources/config/` and the default database names. Set the URL and credentials in `spring.datasource` or override them in your deployment. Files ending in `-sample.yml` are examples.

| Server | Configuration file | Database |
| --- | --- | --- |
| TA | `application-databases.yml` | `tas` |
| Issuer | `application-database.yml` | `issuer` |
| Verifier | `application.yml` → `spring.datasource` | `verifier` |
| CA | `application-database.yml` | `cas` |
| Wallet | `application-database.yml` | `wallet` |
| Ledger Service | `application-database.yml` | `lss` |

PostgreSQL defaults to port `5430`. Follow the server guides in section 5.1 for migrations. Verifier reads its database settings from `application.yml`. Editing `application-databases-sample.yml` has no effect on its `dev` connection.

- **Besu** — Set up the network and contracts using the [Besu Contract guide](https://github.com/OmniOneID/did-besu-contract/blob/V2.0.0/README.md) and check each server’s blockchain configuration.
- **Ledger Service (LSS)** — Prepare the `lss` database and start LSS using the [LSS installation guide](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide.md). For TA, Issuer, Verifier, CA, Wallet, and API Gateway, set `lss.url` in `application-lss.yml` to a reachable address and run with `dev,lss`. Run LSS itself with `dev`.

Check ports, TA and peer URLs, and wallet paths. Replace Proxy’s `issuer.url` with the address of your Issuer. Inside a container, `localhost` refers to that container.

### 4.3. LSS API Key

When enabling API key validation, follow the steps below. If validation is already enabled, configure each server before its first ledger request.

1. In LSS Admin → **API Key Management**, issue a separate key for each caller. Select `TAS` for TA, `ISSUER` for Issuer, and `READ` for read-only services. The key appears only once. Keep it out of source control and QA records.
2. In the TA, Issuer, Verifier, CA, and Wallet admin consoles, save the key under **Server Configuration → Ledger Service Server** (`API_KEY_LSS`). For API Gateway, supply `lss.api-key` for `application-lss.yml` through external configuration.
3. After configuring all callers, enable **Server Configuration → API Key Validation** in LSS Admin and select **Update**. Validation takes effect immediately.
4. Test an authorized ledger operation from each service. A missing or invalid `X-API-Key` returns `401`. Insufficient permissions return `403`. See [section 8 of the LSS installation guide](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide.md#81-api-key-overview).

## 5. Installation and Registration

### 5.1. Build and run each server

This example starts TA with Besu. Follow the startup sequence in section 5.2. To prepare JARs for Orchestrator, stop after `ls`. Include the frontend build for servers that provide an admin console.

```bash
cd did-ta-server/source/did-ta-server
./gradlew clean build
ls build/libs/*3.0.0*.jar
java -jar build/libs/did-ta-server-3.0.0.jar --spring.profiles.active=dev
```

For other servers, change the directory and executable JAR name using the table below. Exclude `*-plain.jar`. For LSS callers listed in section 4.2, replace the final option with `--spring.profiles.active=dev,lss`. Run each service in a separate terminal. Check the startup log for database and ledger connectivity and, where available, check `http://127.0.0.1:<port>/actuator/health`.

| Repository | Gradle project | Detailed installation guide |
| --- | --- | --- |
| `did-ledger-service-server` | `source/did-ledger-service-server` | [Ledger Service](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide.md) |
| `did-ta-server` | `source/did-ta-server` | [TA](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/installation/OpenDID_TAServer_Installation_Guide.md) |
| `did-api-server` | `source/did-api-server` | [API Gateway](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/installation/OpenDID_APIGatewayServer_InstallationAndOperation_Guide.md) |
| `did-issuer-server` | `source/did-issuer-server` | [Issuer](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/installation/OpenDID_IssuerServer_Installation_Guide.md) |
| `did-verifier-server` | `source/did-verifier-server` | [Verifier](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/installation/OpenDID_VerifierServer_Installation_Guide.md) |
| `did-ca-server` | `source/did-ca-server` | [CA](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/installation/OpenDID_CAServer_Installation_Guide.md) |
| `did-wallet-server` | `source/did-wallet-server` | [Wallet](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/installation/OpenDID_WalletServer_Installation_Guide.md) |
| `did-proxy-server` | `source/did-proxy-server` | [Proxy API](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/api/Proxy_API.md) |
| `did-demo-server` | `source/did-demo-server` | [Demo](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide.md) |

### 5.2. Entity registration sequence

1. In the TA Admin Console, complete the server password, basic information, DID creation, ledger registration, and membership certificate issuance. TA must be registered before it can approve other entities.
2. Verify API Gateway connectivity to the selected ledger backend. API Gateway does not need TA entity registration.
3. In order, start Issuer, Verifier, CA, and Wallet. Create a DID Document and request registration in each admin UI. Approve and register it on the ledger in TA Admin, then finish membership certificate issuance in that server's admin UI.
4. Check Proxy's `issuer.url` and start it. Proxy has no wallet, DID, or TA registration step.
5. Configure Demo with the running service URLs and test data. Demo is not a TA entity.

For field-level registration instructions, see the [server admin guides](./OpenDID_Documentation_Hub.md#server-documentation) and [admin screen captures](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md#6-admin-configuration). Install Android and iOS clients separately.

| Order | Component | Action |
| --- | --- | --- |
| 1 | PostgreSQL and Besu or Ledger Service | Start the database and selected ledger backend and set URLs and credentials in each server config. |
| 2 | TA | Build, start, and register TA. Complete initial admin settings. |
| 3 | API Gateway | Build, start, and point it at the ledger backend. |
| 4 | Issuer | Build, start, register the entity, and obtain its membership certificate. |
| 5 | Verifier | Build, start, register the entity, and obtain its membership certificate. |
| 6 | CA and Wallet | Build, start, and complete their required entity registration and settings. |
| 7 | Proxy | Configure connectivity to Issuer, then build and start Proxy. No Proxy wallet, DID, or TA entity registration. |
| 8 | Demo | Build, start, and configure the service URLs for integration tests. |

For each component, follow the exact build command, runtime profile, database migration, and configuration steps in its [server-specific installation guide](./OpenDID_Documentation_Hub.md). Use the produced 3.0.0 JAR and verify its health endpoint before moving to the next component. Do not use a 2.0.0 JAR under a renamed 3.0.0 filename.

Open Proxy’s Swagger page after startup to check the available endpoints.

![Proxy API endpoints](./images/proxy-api-v3.jpg)

## 6. Admin Configuration

After first login and entity registration in each console, follow these steps. [Section 6 of the Orchestrator guide](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md#6-admin-configuration) shows the same screens.

1. In **Issuer**, configure Metadata → Credential Configurations → Client Settings. Verify that the public metadata lists the required credential formats.
2. For user-initiated Webview issuance, check `list.url` and request List Provider registration in **Issuer**. In **TA** → OID4VCI Credential Issuers, review the `REQUESTED` entry and approve it as `ACTIVE`.
3. For mdoc verification, load Issuer Metadata in **TA** → mDoc Trusted Issuers and register each permitted `docType`.
4. In **Verifier**, configure OID4VP Configuration → DCQL Scope → Policy in order.

In Demo, enter the running server URLs and prepare issuance/presentation test data. Refer to the [documentation hub](./OpenDID_Documentation_Hub.md) for API and admin details. Android and iOS client instructions will be updated separately.

## 7. OpenDID Test Guide

1. Complete Holder registration and verify the server health and ledger mode.
2. Issue an OpenDID VC through Holder app → Proxy → Issuer. Verify offer/profile, issuance, and completion responses. Check that Proxy has no entity wallet/DID.
3. Test OID4VCI separately using Issuer Metadata and a compatible wallet: Credential Offer, Pre-Authorized Code or Authorization Code, Token, proof, Credential, and Status List. Where enabled, test the Holder-signed revocation extension and nonce reuse rejection.
4. Submit an OpenDID VP and an OID4VP presentation to Verifier. Verify supported credential formats and status checks.

Record results against the [QA plan](./QA-PLAN-V3.0.0.0.md).
