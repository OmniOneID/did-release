# Change Note - OpenDID v3.0.0.0

## New and Updated Features

- Added Proxy to relay OpenDID VC issuance and revocation between the Holder app and Issuer. It needs no wallet or DID registration.
- Added OID4VCI issuance to Issuer, including Credential Offers, Pre-Authorized Code and Authorization Code flows, Issuer Metadata, credential delivery, and Status Lists.
- Added an OpenDID extension for Holder-signed credential revocation. This extension is not a standard OID4VCI revocation protocol.
- Added OID4VP verification and SD-JWT VC and mdoc handling to Verifier.
- Updated Orchestrator to manage the Proxy service and use version 3.0.0 server JARs.
- Added TA approval of OID4VCI issuers and management of trusted mdoc issuers. For user-initiated Webview issuance, Issuer submits a registration request before TA approval.
- Added role-based API key validation to Ledger Service. Configure the calling servers before enabling validation.

## Documentation

- [Orchestrator installation guide](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md)
- [Manual installation guide](./OpenDID_Installation_Guide-V3.0.0.0.md)
- [System requirements](./OpenDID_System_Requirements.md)
- [Documentation hub](./OpenDID_Documentation_Hub.md)
- [QA plan](./QA-PLAN-V3.0.0.0.md#scope-and-versions)

## Release Status

The integrated release is **3.0.0.0**. Individual servers build as **3.0.0**. See the [QA plan](./QA-PLAN-V3.0.0.0.md) for the revisions under test and dependency versions. Until all nine executable server JARs are available, follow the [manual installation guide](./OpenDID_Installation_Guide-V3.0.0.0.md) to build from source.
