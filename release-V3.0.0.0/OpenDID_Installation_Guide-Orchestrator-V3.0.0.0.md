# OpenDID Installation Guide — Orchestrator — v3.0.0.0

## 1. OpenDID Introduction

This guide sets up the OpenDID 3.0 integration environment with Orchestrator. Orchestrator controls TA, Issuer, Verifier, API Gateway, CA, Wallet, Proxy, Demo, and the selected ledger backend. The integrated release is 3.0.0.0. Server build artifacts use 3.0.0.

Proxy relays OpenDID VC issuance and revocation between the Holder app and Issuer. It requires no entity registration, wallet, or DID. OID4VCI is an additional Issuer issuance path with its own endpoints and credential offer flow.

## 2. Installation Overview

1. Prepare Java, Node.js, Git, Docker, Compose, Bash, and disk space.
2. Check out the Orchestrator source and build or obtain each 3.0.0 server JAR.
3. Start Orchestrator, choose a ledger, then start PostgreSQL and the ledger service.
4. Check service configuration, register the entities, then configure Issuer, TA trust lists, and Verifier.
5. Run the OpenDID, OID4VCI, and OID4VP integration checks.

## 3. System Requirements

See [System Requirements](./OpenDID_System_Requirements.md). Confirm ports 9001, 8090–8095, 8097–8099, and 5430 are available or update the Orchestrator configuration. Java 21 is required by the server builds. Use each repository's Gradle wrapper.

## 4. Prerequisites

Install Git, Java 21, Node.js 22.12.0, Docker, Compose, and Bash. Run the preflight checks in [System requirements](./OpenDID_System_Requirements.md). Check each module’s target version in the [QA plan](./QA-PLAN-V3.0.0.0.md#scope-and-versions).

## 5. Installation and Registration

### 5.1. Orchestrator source and server artifacts

```bash
git clone --branch release/QA-v3.0.0 https://github.com/OmniOneID/did-orchestrator-server.git
cd did-orchestrator-server
git checkout --detach 40d6709730126832e1aa7bccb9c4da1951a702cf
cd source/did-orchestrator-server
./gradlew build
```

If the branch has been deleted, follow [section 4.1 of the manual guide](./OpenDID_Installation_Guide-V3.0.0.0.md#41-source-and-version) to fetch the commit above. Run the remaining commands from `source/did-orchestrator-server`, which contains `configs/application.yml`.

Build the nine servers using [section 5.1 of the manual guide](./OpenDID_Installation_Guide-V3.0.0.0.md#51-build-and-run-each-server). Place each executable `*-3.0.0.jar` in its directory under `jars/` — `API`, `CA`, `Demo`, `Issuer`, `LSS`, `Proxy`, `TA`, `Verifier`, or `Wallet`. Check the file names against `configs/application.yml`. Use `bash download.sh 3.0.0` in place of this step only when all nine `V3.0.0` releases, including API Gateway and Proxy, provide their JARs.

**Linux and WSL2 compatibility** — If `/bin/sh` runs `dash`, the Bash arrays in the configuration script cause generation to fail. Before starting the selected ledger, replace the final call to `easy-adoption-injector.sh` in its local `start.sh` with the corresponding line below. Keep the other commands intact.

| File | Configuration script invocation |
| --- | --- |
| `shells/LSS/start.sh` | `bash "$SCRIPT_DIR/easy-adoption-injector.sh" "$SERVER_IP"` |
| `shells/Besu/start.sh` | `bash easy-adoption-injector.sh "$SERVER_IP"` |

Keep wallet, DID, password, API key, and database files out of source control. Starting the ledger regenerates the seven service configurations listed in section 5.3. Back up custom settings before restarting an existing environment.

### 5.2. Start Orchestrator

```bash
./gradlew bootRun
```

Open `http://localhost:9001`. On first access, choose Hyperledger Besu or Ledger Service (LSS). In Configuration, confirm server JAR version 3.0.0 and Proxy port 8097. See the [Orchestrator manual](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/docs/manual/orchestrator_manual.md) for the controls.

### 5.3. Start PostgreSQL and the ledger

1. Under Dashboard → Repositories, start PostgreSQL (default `5430`). Check for the `tas`, `issuer`, `verifier`, `cas`, and `wallet` databases. LSS also requires the `lss` database.
2. Start Besu or LSS (default `8098` for LSS). Check for a generated `application.yml` in each of `TA`, `Issuer`, `Verifier`, `CA`, `Wallet`, `API`, and `Demo` under `jars/`. Verify the selected profiles and service addresses. If a file is missing or empty, check the Bash invocation in section 5.1 and the ledger logs before starting services.
3. Proxy uses a separate `jars/Proxy/application.yml`. Verify that `issuer.url` (default `http://localhost:8091`) points to an Issuer reachable from Proxy. Compare the seven generated files with your backups and reapply the required overrides.
4. With LSS, configure callers before enabling key validation as described in [section 4.3 of the manual guide](./OpenDID_Installation_Guide-V3.0.0.0.md#43-lss-api-key). If you supply API Gateway settings in an external file, check `lss.api-key` in `jars/API/application.yml` as well.

![Orchestrator dashboard with Proxy running](./images/orchestrator-proxy-running-v3.jpg)

### 5.4. Register entities and start services

Follow [section 5.2 of the manual guide](./OpenDID_Installation_Guide-V3.0.0.0.md#52-entity-registration-sequence). Start and register TA first. Check API Gateway connectivity to the ledger, then start and register Issuer, Verifier, CA, and Wallet in order. Generate wallets and DID Documents only for entities that need them. Start Proxy and Demo as services. Check that Proxy is absent from `/entities` and has no wallet or DID controls. Verify connectivity to Issuer in the status view and logs.

## 6. Admin Configuration

Change the password at first login and complete entity registration in each Admin Console. Follow the [server admin guides](./OpenDID_Documentation_Hub.md#server-documentation) for KYC, VC schemas, issue profiles, and OpenDID VP policies.

1. In **Issuer**, configure Metadata, Credential Configurations, and Client Settings.
2. For user-initiated Webview issuance, request List Provider registration in **Issuer**, then approve the request in **TA**.
3. For mdoc verification, load the public Issuer Metadata in **TA** and select allowed `docType` values.
4. In **Verifier**, configure Configuration, DCQL Scope, and Policy.

The examples combine 3.0 admin guide screenshots and captures from fresh local databases on 2026-11-10. Ports 8190, 8191, and 8192 belong to that environment. Use addresses reachable by your servers and wallet. After setup, verify actual issuance and presentation in section 7.

### 6.1. Issuer Admin — OID4VCI issuance

After entity registration, configure Metadata → Credential Configurations → Client Settings. Add List Provider registration only for user-initiated Webview issuance. Follow the [Issuer Admin guide](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/admin/OpenDID_IssuerAdmin_Operation_Guide.md) for VC schemas and issue profiles.

#### 6.1.1. Issuer Metadata

Select **EDIT** to review the Credential Issuer base URL, Authorization Servers, and request and response encryption settings. Save your changes. The Credential Offer, Credential, Nonce, Revocation, Deferred, and Notification endpoints are **read-only** values derived from the base URL. Fetch `/.well-known/openid-credential-issuer` and check that the wallet can reach the published addresses.

| Screen item | Purpose |
| --- | --- |
| Credential Issuer / Authorization Servers | Issuer base URL and authorization server URLs. |
| Credential Offer / Credential / Nonce Endpoint | Addresses for offers, credential requests, and one-time `c_nonce` requests. |
| Revocation / Deferred / Notification Endpoint | Addresses for revocation, deferred issuance, and notifications. Revocation is an OpenDID extension. |
| Request / Response Encryption | Supported and required encryption settings for credential requests and responses. |

<img src="./images/issuer-oid4vci-metadata.png" width="800" alt="Issuer OID4VCI Metadata example"/>

- Example Issuer Metadata screen for checking the public issuer URL and endpoints.

<img src="./images/issuer-oid4vci-metadata-live.jpg" width="800" alt="Live Issuer Metadata upper view"/>

- Live Metadata upper view with the capture Issuer public URL and basic settings.

<img src="./images/issuer-oid4vci-metadata-live-bottom.jpg" width="800" alt="Live Issuer Metadata endpoint view"/>

- Lower view showing Credential, Nonce, and other endpoints on port 8191.

#### 6.1.2. Credential Configurations

Register the credential format and Metadata exposed to Wallets. The capture example saves `CaptureMdocPID` as `mso_mdoc-did` with doctype `org.omnione.opendid.doc`. Registered configurations are assembled into `credential_configurations_supported` when public Issuer Metadata is retrieved.

| Screen item | Purpose |
| --- | --- |
| Configuration ID / Format | Identifier of the issuance configuration and credential format. |
| Identifiers (SDK) | Value used by the SDK to identify the credential (`mDocPID` in this example). |
| Document type (doctype) / Display name | Actual mdoc document type and name shown to Wallet users. |
| Scope / Cryptographic binding methods | Optional scope used to request it and supported key binding methods. |
| Claims | Claim paths, display labels, required flags, and value types. |

<img src="./images/issuer-oid4vci-config-register-live.jpg" width="800" alt="Live Credential Configuration form upper view"/>

- Empty registration form upper view for Configuration ID, format, and SDK identifier.

<img src="./images/issuer-oid4vci-config-register-live-bottom.jpg" width="800" alt="Live Credential Configuration form lower view"/>

- Lower form section for docType, display name, and claims.

<img src="./images/issuer-oid4vci-config-list-active-live.jpg" width="800" alt="Live saved Issuer Credential Configuration list"/>

- Saved Credential Configuration list showing CaptureMdocPID and its mdoc format.

<img src="./images/issuer-oid4vci-config-active-live.jpg" width="800" alt="Live Issuer mdoc Credential Configuration detail upper view"/>

- Saved detail upper view showing CaptureMdocPID, mso_mdoc-did, and mDocPID.

<img src="./images/issuer-oid4vci-config-active-live-bottom.jpg" width="800" alt="Live Issuer mdoc Credential Configuration detail lower view"/>

- Saved detail lower view showing `org.omnione.opendid.doc` and the given_name claim.

#### 6.1.3. Client Settings

Review common and platform-specific clients used for OID4VCI authorization. A Redirect URI returns the user to the app after authorization and must match the URI registered by that app. The captures show existing settings, not a newly created client.

| Screen item | Purpose |
| --- | --- |
| Main Client Settings | Common Client ID, secret, redirect URIs, and scopes. |
| Android / iOS Client | Client IDs and redirect URIs for the mobile apps. |
| Android / iOS OpenID Client | Separate client values for the OpenID variants of those apps. |

<img src="./images/issuer-oid4vci-client-settings.png" width="800" alt="Issuer Client Settings example"/>

- Example client settings for app Client IDs and redirect URIs.

<img src="./images/issuer-oid4vci-client-settings-live.jpg" width="800" alt="Live Issuer client settings upper view"/>

- Client settings upper view showing OID4VCI authorization and client defaults.

<img src="./images/issuer-oid4vci-client-settings-live-middle.jpg" width="800" alt="Live Issuer client settings middle view"/>

- Android and iOS Client IDs and redirect URIs in the middle section.

<img src="./images/issuer-oid4vci-client-settings-live-bottom.jpg" width="800" alt="Live Issuer client settings lower view"/>

- OpenDID Android and iOS Client settings in the lower section.

#### 6.1.4. List Provider

Request registration only for user-initiated Webview issuance. **List Provider URL** is read-only. Set `list.url` to the TA base URL in Issuer’s `src/main/resources/config/application.yml` or external configuration. With Orchestrator, override it in `jars/Issuer/application.yml`. Restart Issuer after a change, check the displayed address and Metadata URI, then submit the request.

| Screen item | Purpose |
| --- | --- |
| List Provider URL | Read-only TA address from Issuer’s `list.url` setting. |
| Credential Issuer | Issuer identifier loaded from its DID. |
| Credential Issuer Metadata URI / User Initiation URI | Issuer information and issuance start addresses. |
| Registration Status / Refresh | Saved request-time state and reload of Issuer registration information. |

<img src="./images/issuer-oid4vci-list-provider.png" width="800" alt="Issuer List Provider example"/>

- Example List Provider form for reviewing the TA URL and Issuer Metadata URI.

<img src="./images/issuer-oid4vci-list-provider-live.jpg" width="800" alt="Live Issuer List Provider form before enrollment"/>

- Before registration, the default TA address is `http://127.0.0.1:8090`. The capture environment used port 8190 in `list.url`.

<img src="./images/issuer-oid4vci-list-provider-requested-live.jpg" width="800" alt="Live Issuer List Provider page still showing REQUESTED after TA approval"/>

- Issuer retains the `REQUESTED` status saved at submission. Check the current status in TA Admin → OID4VCI Credential Issuers after approval.

### 6.2. TA Admin — trust lists

#### 6.2.1. OID4VCI Credential Issuers

For user-initiated Webview issuance, Issuer submits a List Provider registration request. When a `REQUESTED` entry appears, check the Issuer Metadata URI and user initiation URI and approve the entry as `ACTIVE`. If the list is empty, check the request and TA address in [section 6.1.4](#614-list-provider).

| Screen item | Purpose |
| --- | --- |
| Credential Issuer | Identifier of the requesting issuer (`did:omn:issuer` in the capture environment). |
| Credential Issuer Metadata URI | Address where Wallet and List Provider retrieve issuer information. |
| User Initiation URI | Address where the user starts issuance. |
| Current Status / Status History | Current approval state and its change history. |

<img src="./images/ta-oid4vci-issuer-detail.png" width="800" alt="TA OID4VCI issuer status example"/>

- Example issuer detail showing where to check status and status history.

<img src="./images/ta-oid4vci-issuers-live.jpg" width="800" alt="Live TA OID4VCI issuer list before registration"/>

- The list is empty before Issuer submits a request.

<img src="./images/ta-oid4vci-issuer-active-live.jpg" width="800" alt="Live TA OID4VCI issuer ACTIVE detail"/>

- TA approval result: current status and history show ACTIVE.

#### 6.2.2. mDoc Trusted Issuers

For mdoc verification, select the registered Issuer. Check that the mdoc configuration saved in [section 6.1.2](#612-credential-configurations) appears in the public metadata. Select **Load docTypes** and allow only the types you require. The capture environment allowed `org.omnione.opendid.doc`.

| Screen item | Purpose |
| --- | --- |
| Issuer / DID | Issuer entity and DID to trust. |
| Issuer metadata URL / Load docTypes | Load the mdoc types declared in Issuer Metadata. |
| docTypes / Current Status | Allowed document types and registration state. |

<img src="./images/ta-mdoc-edit-live.jpg" width="800" alt="TA mdoc trusted issuer docType edit screen"/>

- The registered Issuer Metadata was loaded and `org.omnione.opendid.doc` was allowed.

<img src="./images/ta-mdoc-register-live.jpg" width="800" alt="Live TA mdoc trusted issuer form before enrollment"/>

- The mdoc trusted issuer form before selecting an Issuer and docType.

<img src="./images/ta-mdoc-issuer-active-live.jpg" width="800" alt="Live TA mdoc trusted issuer ACTIVE detail"/>

- Registered mdoc trusted issuer detail showing the allowed docType and ACTIVE status.

### 6.3. Verifier Admin — OID4VP verification

After Verifier entity registration, configure Configuration → DCQL Scope Management → Policy Management. For baseline OpenDID VP policies, follow the [Verifier Admin guide](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/admin/OpenDID_VerifierAdmin_Operation_Guide.md).

#### 6.3.1. Configuration

Configure Verifier information sent to Wallets, session lifetime, and encryption options. The server has one such configuration, which applies to all OID4VP requests. The capture environment saves Base URL `http://127.0.0.1:8192`.

| Screen item | Purpose |
| --- | --- |
| Base URL / Client Name | Verifier base URL and name shown to Wallet users. |
| Client ID Scheme / Value | Verifier identification method and DID or redirect URI value. |
| Session TTL / Invocation Scheme | Session lifetime and Wallet invocation URI scheme. |
| Response Mode / JWE | `direct_post.jwt` response mode and encryption algorithms. |
| Enforce Claim Constraints / JSON Preview | Whether to enforce DCQL claims and a preview of saved settings. |

<img src="./images/verifier-oid4vp-config.png" width="800" alt="Verifier OID4VP Configuration example"/>

- Example OID4VP configuration for the Verifier URL, Client ID, and encryption.

<img src="./images/verifier-oid4vp-config-live.jpg" width="800" alt="Live Verifier OID4VP configuration upper view"/>

- Live upper view showing Base URL on port 8192 and the Verifier DID.

<img src="./images/verifier-oid4vp-config-live-bottom.jpg" width="800" alt="Live Verifier OID4VP configuration lower view"/>

- Lower view showing direct_post.jwt, JWE settings, and JSON Preview.

#### 6.3.2. DCQL Scope Management

A Scope groups the credential and claims requested from a Wallet into a DCQL Query. A Policy references that Scope. The capture example requests the `given_name` claim from an `org.omnione.opendid.doc` mdoc through `capture_pid_mdoc`.

| Screen item | Purpose |
| --- | --- |
| Scope / Description / Enabled | Request identifier, description, and whether it can be used. |
| Credential ID / Format | ID of a credential within DCQL and the requested format. |
| Meta `doctype_value` | Required mdoc document type. |
| Claims / DCQL Query JSON Preview | Requested namespace and claim, and generated query. |

<img src="./images/verifier-oid4vp-scope-edit-live.jpg" width="800" alt="Verifier DCQL scope edit upper view"/>

- The saved mdoc scope shows its identifier, format, and doctype.

<img src="./images/verifier-oid4vp-scope-edit-live-bottom.jpg" width="800" alt="Verifier DCQL scope edit lower view"/>

- The claim namespace and DCQL query use `org.omnione.opendid.doc`.

<img src="./images/verifier-oid4vp-scope-register-live.jpg" width="800" alt="Live Verifier DCQL scope form upper view"/>

- Empty DCQL scope form upper view for Scope and Credential ID.

<img src="./images/verifier-oid4vp-scope-register-live-bottom.jpg" width="800" alt="Live Verifier DCQL scope form lower view"/>

- Lower form section for format-specific metadata and JSON Preview.

<img src="./images/verifier-oid4vp-scope-list-active-live.jpg" width="800" alt="Live saved Verifier DCQL scope list"/>

- Saved scope list showing capture_pid_mdoc enabled.

<img src="./images/verifier-oid4vp-scope-active-live.jpg" width="800" alt="Live Verifier DCQL scope detail"/>

- Saved scope detail upper view with its name and the beginning of the DCQL query.

<img src="./images/verifier-oid4vp-scope-active-live-bottom.jpg" width="800" alt="Live Verifier DCQL scope detail lower view"/>

- Lower detail showing the query with `org.omnione.opendid.doc` and the given_name claim.

#### 6.3.3. Policy Management

An OID4VP Policy links to one previously registered DCQL Scope. When verification starts with a Policy, the linked Scope's DCQL Query is used in the Wallet request. The capture environment links `Capture PID mdoc policy` to `capture_pid_mdoc`.

| Screen item | Purpose |
| --- | --- |
| Policy Title | Name that identifies the verification policy. |
| Scope | DCQL Scope used by the Policy. Select an enabled Scope during registration. |
| Policy ID | Identifier assigned automatically when saved. |

<img src="./images/verifier-oid4vp-policy-register.png" width="800" alt="Verifier OID4VP Policy registration example"/>

- Example OID4VP policy form linking a previously registered DCQL scope.

<img src="./images/verifier-oid4vp-policy-register-live.jpg" width="800" alt="Live Verifier policy form"/>

- Empty policy form for a title and linked DCQL scope.

<img src="./images/verifier-oid4vp-policy-list-active-live.jpg" width="800" alt="Live saved Verifier OID4VP policy list"/>

- Saved policy list linking Capture PID mdoc policy to capture_pid_mdoc.

<img src="./images/verifier-oid4vp-policy-active-live.jpg" width="800" alt="Live Verifier OID4VP policy detail"/>

- Policy detail showing its title and linked DCQL scope.

Configure Demo URLs and test data using the [Demo guide](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide.md). Record actual credential issuance and presentation results separately against the [QA plan](./QA-PLAN-V3.0.0.0.md).

## 7. OpenDID Test Guide

1. Verify all selected services are healthy in Orchestrator and that Proxy has no wallet/DID generation controls.
2. Complete Holder registration, then run an OpenDID VC issuance through **Holder app → Proxy → Issuer**. Verify the offer/profile, issuance, and completion responses. Confirm TA is not the relay for this issuance path.
3. Run an OID4VCI issuance from Issuer: read Issuer Metadata, obtain a Credential Offer, complete either Pre-Authorized Code or Authorization Code, submit Holder proof, and retrieve the credential. Use a compatible OID4VCI wallet and the [Demo guide](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide.md).
4. Check the Credential Status List and, where configured, the OpenDID Holder-signed revocation extension. Verify invalid or reused nonce/proof requests are rejected.
5. Submit an OpenDID VP and, separately, an OID4VP presentation to Verifier. Check supported SD-JWT VC and mdoc paths.

Record the results against the [QA plan](./QA-PLAN-V3.0.0.0.md). Android and iOS app instructions will be updated separately.

![Proxy API endpoints in Swagger](./images/proxy-api-v3.jpg)
