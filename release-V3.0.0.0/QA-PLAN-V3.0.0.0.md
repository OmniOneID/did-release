# QA Plan V3.0.0.0

[한국어](./QA-PLAN-V3.0.0.0_ko.md) · [Change note](./CHANGE-NOTE-V3.0.0.0.md) · [Documentation hub](./OpenDID_Documentation_Hub.md)

| Item | Details |
| --- | --- |
| **Kickoff meeting** | To be scheduled |
| **Issue assignee** | Unassigned |
| **Purpose** | Verify fresh installations, existing issuance and presentation flows, and OID4VC integration for OpenDID 3.0.0.0 |
| **Branch under test** | `release/QA-v3.0.0` in `did-release` |
| **Status** | Planning. No test results or approvals recorded. |

## Scope and versions

Test [manual installation](./OpenDID_Installation_Guide-V3.0.0.0.md) and [Orchestrator installation](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md) in separate clean environments. Check the [system requirements](./OpenDID_System_Requirements.md) and record the commit and JAR file name used for each test. The table uses `V3.0.0` to identify the version under test. Test compatibility with the 2.0.0 CLI and Besu Contract files bundled with Orchestrator.

| Module | Version | Test baseline | Changes and test scope |
| --- | --- | --- | --- |
| [did-doc-architecture](#did-doc-architecture) | 3.0.0 | `V3.0.0` | OID4VCI issuance and revocation, OID4VP presentation and credential formats |
| [did-ta-server](#did-ta-server) | 3.0.0 | `V3.0.0` | Certificate VC publication, issuer approval and mdoc trust lists |
| [did-issuer-server](#did-issuer-server) | 3.0.0 | `V3.0.0` | OID4VCI, Status Lists and Holder-signed revocation |
| [did-verifier-server](#did-verifier-server) | 3.0.0 | `V3.0.0` | OID4VP, DCQL scopes and status checks |
| [did-wallet-server](#did-wallet-server) | 3.0.0 | `V3.0.0` | Certificate URL persistence and LSS lookup |
| [did-ca-server](#did-ca-server) | 3.0.0 | `V3.0.0` | Signup with an app-generated user ID and certificate lookup |
| [did-api-server](#did-api-server) | 3.0.0 | `V3.0.0` | Versioned DID Document lookup and LSS key forwarding |
| [did-proxy-server](#did-proxy-server) | 3.0.0 | `V3.0.0` | OpenDID VC issuance and revocation relay |
| [did-cli-tool-server](#did-cli-tool-server) | 2.0.0 | `tool/did-cli-tool-server-2.0.0.jar` | Compatibility of existing wallet and DID generation |
| [did-besu-contract](#did-besu-contract) | 2.0.0 | `shells/Besu/did-besu-contract-2.0.0.tar.gz` | Existing contract deployment and ledger compatibility |
| [did-demo-server](#did-demo-server) | 3.0.0 | `V3.0.0` | Issuance QR codes and policy-based presentation |
| [did-orchestrator-server](#did-orchestrator-server) | 3.0.0 | `V3.0.0` | Proxy controls, configuration generation and startup |
| [did-ledger-service-server](#did-ledger-service-server) | 3.0.0 | `V3.0.0` | API key roles and DID and VC history |
| [did-release](#did-release) | 3.0.0.0 | `release/QA-v3.0.0` | Korean and English guides and integrated version consistency |

### SDKs bundled with the servers

These versions come from the JARs in each server’s `libs` directory and include unchanged dependencies. Standalone SDK releases, mobile apps, client SDKs, and `did-demo-app` are outside this server QA scope. Record the wallet and app versions used for integration.

| Version | SDK |
| --- | --- |
| 3.0.0 | `did-common-sdk-server`, `did-crypto-sdk-server`, `did-issuer-sdk-server`, `did-mso-mdoc-sdk-server`, `did-oid4vc-authorization-sdk-server`, `did-oid4vc-formatter-sdk-server`, `did-oid4vci-sdk-server`, `did-oid4vp-sdk-server`, `did-sd-jwt-vc-sdk-server`, `did-ta-sdk-server`, `did-verifier-sdk-server` |
| 2.0.1 | `did-zkp-sdk-server` (Verifier) |
| 2.0.0 | `did-blockchain-sdk-server`, `did-core-sdk-server`, `did-datamodel-sdk-server`, `did-wallet-sdk-server`, `did-zkp-sdk-server` (Verifier uses ZKP SDK 2.0.1) |
| 1.0.0 | `opendid-vc-sdk-server` |

## Module checks

Prepare a test user and wallet. Verify presentation with a valid credential before testing revocation and replay rejection in separate cases. Run `CLI` and `BESU` checks when using those components. The documentation row identifies the references to compare with observed behavior.

### did-doc-architecture

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | Markdown |
| **Integrated modules** | Issuer, Verifier, Wallet |
| **Documentation** | [OID4VCI Issuance](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VCI%20Issuance.md) · [OID4VP Presentation](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VP%20Presentation.md) |
| **Key changes** | OID4VCI issuance and revocation, OID4VP presentation and credential formats |
| **QA checks** | **DOC-01** Trace both grants against the Issuer API and check who initiates issuance and receives each request.<br>**DOC-02** Match SD-JWT VC and mdoc examples to Issuer Metadata and Verifier policy. Check that Holder-signed revocation is identified as an OpenDID extension. |

### did-ta-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | did-ta-sdk-server, Issuer, Verifier, LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/installation/OpenDID_TAServer_Installation_Guide.md) · [Admin](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/admin/OpenDID_TAAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/api/TAS_API.md) |
| **Key changes** | Certificate VC publication, issuer approval and mdoc trust lists |
| **QA checks** | **TA-01** Register TA and approve an entity. The certificate URL in the enrollment response must resolve to that entity’s certificate.<br>**TA-02** Compare the list before and after the Issuer request. TA must display `REQUESTED` after submission and `ACTIVE` after approval.<br>**TA-03** Load mdoc types from public metadata and allow one. Only the selected `docType` should remain after saving. |

### did-issuer-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | did-issuer-sdk-server, did-oid4vci-sdk-server, TA, Proxy, Wallet, LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/installation/OpenDID_IssuerServer_Installation_Guide.md) · [Admin](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/admin/OpenDID_IssuerAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/api/Issuer_API.md) |
| **Key changes** | OID4VCI, Status Lists and Holder-signed revocation |
| **QA checks** | **ISS-01** Save metadata and compare the public URL and six read-only endpoints. The configuration must appear in `credential_configurations_supported`.<br>**ISS-02** Run Pre-Authorized Code and Authorization Code separately. For each offer, obtain a token, submit Holder proof, and receive the requested credential format.<br>**ISS-03** Reusing the nonce and proof must not issue another credential. If the extension is enabled, verify that Holder-signed revocation updates the Status List. |

### did-verifier-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | did-verifier-sdk-server, did-oid4vp-sdk-server, TA, Wallet, LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/installation/OpenDID_VerifierServer_Installation_Guide.md) · [Admin](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/admin/OpenDID_VerifierAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/api/Verifier_API.md) |
| **Key changes** | OID4VP, DCQL scopes and status checks |
| **QA checks** | **VER-01** Bind a DCQL scope to a policy. Submit SD-JWT VC and mdoc separately and check the returned claims and verified format.<br>**VER-02** Expect rejection for missing required claims or a revoked credential with status checks enabled. A valid existing OpenDID VP must still pass its policy. |

### did-wallet-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | TA, CA, LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/installation/OpenDID_WalletServer_Installation_Guide.md) · [Admin](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/admin/OpenDID_WalletAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/api/Wallet_API.md) |
| **Key changes** | Certificate URL persistence and LSS lookup |
| **QA checks** | **WAL-01** View the certificate after Wallet enrollment. After restart, the URL returned by TA must still resolve to the same certificate.<br>**WAL-02** With LSS validation enabled, retrieve a DID Document using a valid read key and confirm rejection with a deactivated key. |

### did-ca-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | TA, Wallet, LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/installation/OpenDID_CAServer_Installation_Guide.md) · [Admin](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/admin/OpenDID_CAAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/api/CAS_API.md) |
| **Key changes** | Signup with an app-generated user ID and certificate lookup |
| **QA checks** | **CA-01** Call `signup` from the test app with a new user ID, register without a password or OTP, and continue the Holder flow with that user.<br>**CA-02** Save the CA enrollment certificate URL and verify that the admin console displays the corresponding certificate. |

### did-api-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper |
| **Integrated modules** | LSS / Besu |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/installation/OpenDID_APIGatewayServer_InstallationAndOperation_Guide.md) · [API](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/api/APIGateway_API.md) |
| **Key changes** | Versioned DID Document lookup and LSS key forwarding |
| **QA checks** | **API-01** Call `/api/v1/did-doc` for a DID with history. Expect the requested revision with `versionId` and the latest document without it.<br>**API-02** Supply `lss.api-key` with `dev,lss`. When validation is enabled, LSS must accept the valid key and reject an invalid key. |

### did-proxy-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper |
| **Integrated modules** | Holder, Issuer |
| **Documentation** | [API](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/api/Proxy_API.md) |
| **Key changes** | OpenDID VC issuance and revocation relay |
| **QA checks** | **PRX-01** Set `issuer.url` and trace the offer, profile, issuance, completion, and revocation through Holder → Proxy → Issuer. TA must stay outside the relay path.<br>**PRX-02** Check the failure response and logs when Issuer is unreachable. Proxy must require no entity registration, wallet, or DID generation. |

### did-cli-tool-server

| Item | Details |
| --- | --- |
| **Module version** | 2.0.0 |
| **Environment** | Java 21, Orchestrator |
| **Integrated modules** | TA, Issuer, Verifier, CA, Wallet |
| **Documentation** | [Orchestrator setup and entity registration](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md) |
| **Key changes** | Compatibility of existing wallet and DID generation |
| **QA checks** | **CLI-01** Generate wallets and DID Documents for enrolled entities in an isolated test directory. Each server must load its own files and proceed with enrollment. |

### did-besu-contract

| Item | Details |
| --- | --- |
| **Module version** | 2.0.0 |
| **Environment** | Docker Compose, Node.js, npm, Hardhat |
| **Integrated modules** | Orchestrator, TA, Issuer, API Gateway |
| **Documentation** | [Besu Contract](https://github.com/OmniOneID/did-besu-contract/blob/V2.0.0/README.md) |
| **Key changes** | Existing contract deployment and ledger compatibility |
| **QA checks** | **BESU-01** Deploy the contracts on Besu. Register and retrieve a TA DID and Issuer VC metadata. The results must match the stored values. |

### did-demo-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper |
| **Integrated modules** | Issuer, Verifier, Proxy, Wallet |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide.md) |
| **Key changes** | Issuance QR codes and policy-based presentation |
| **QA checks** | **DEMO-01** Check the Credential Offer QR and Tx Code on OID4VC Issuing. Complete issuance with a compatible wallet and repeat the existing OpenDID Issuing flow.<br>**DEMO-02** Select DID VP and OID4VP policies in separate runs. Scan each QR code, submit, and match the Demo result to the Verifier session. |

### did-orchestrator-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL, Bash, Docker Compose, Node.js |
| **Integrated modules** | API, CA, Demo, Issuer, Proxy, TA, Verifier, Wallet, LSS / Besu |
| **Documentation** | [3.0 installation](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md) · [Manual](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/docs/manual/orchestrator_manual.md) |
| **Key changes** | Proxy controls, configuration generation and startup |
| **QA checks** | **ORC-01** Start LSS and Besu in separate environments. Each must generate seven service configurations and preserve the separate Proxy configuration.<br>**ORC-02** Check Proxy start, stop, status, and logs. Proxy must be absent from `/entities` and wallet and DID generation controls. |

### did-ledger-service-server

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0 |
| **Environment** | JDK 21, Gradle wrapper, PostgreSQL |
| **Integrated modules** | TA, Issuer, Verifier, API Gateway, CA, Wallet |
| **Documentation** | [Installation](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide.md) · [Admin](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/admin/OpenDID_LedgerServiceAdmin_Operation_Guide.md) · [API](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/api/LedgerService_API.md) |
| **Key changes** | API key roles and DID and VC history |
| **QA checks** | **LSS-01** Configure `TAS`, `ISSUER`, and `READ` keys for callers and enable validation. Verify the permitted registrations and reads for each role.<br>**LSS-02** Expect `401` for missing or disabled keys and `403` for writes with a `READ` key. Check DID and VC status history after valid updates. |

### did-release

| Item | Details |
| --- | --- |
| **Module version** | 3.0.0.0 |
| **Environment** | Git, Markdown |
| **Integrated modules** | All modules listed above |
| **Documentation** | [Requirements](./OpenDID_System_Requirements.md) · [Manual](./OpenDID_Installation_Guide-V3.0.0.0.md) · [Orchestrator](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md) · [Hub](./OpenDID_Documentation_Hub.md) · [Changes](./CHANGE-NOTE-V3.0.0.0.md) |
| **Key changes** | Korean and English guides and integrated version consistency |
| **QA checks** | **REL-01** Check links and images in both languages and reproduce both installation paths. Match server versions, ports, database names, and admin setup order.<br>**REL-02** Before publication, compare tested commits with release tags. Record executable JAR names and hashes. Document any differences and retest results. |

## Execution log

Use the same check IDs for both languages and record each run here once. No results have been recorded yet.

- Identify the installation method, ledger, OS, source commit, JAR file name and hash, and app and wallet versions. Remove personal data, keys, and tokens from logs and screenshots.
- Use `Pass` for an observed match, `Fail` for a mismatch, `Blocked` for an impediment, and `N/A` for a check outside the run’s scope. Link reproduction steps and the issue for failures and blockers. Give a reason for each exclusion.
- Append a row for each retest. Installation and admin screenshots alone cannot establish successful issuance or presentation. Record approval separately under the [release process](../docs/RELEASE-PROCESS.md).

| Date / tester | Check ID | Environment and revisions | Observed result | Status | Evidence / issue |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |
