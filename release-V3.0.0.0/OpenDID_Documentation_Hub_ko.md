# OpenDID 문서 허브 — v3.0.0.0

## 시작 문서

- [시스템 요구사항](./OpenDID_System_Requirements_ko.md)
- [Orchestrator 설치·통합 가이드](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md)
- [수동 설치·통합 가이드](./OpenDID_Installation_Guide-V3.0.0.0_ko.md)
- [변경 노트](./CHANGE-NOTE-V3.0.0.0_ko.md)
- [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md)

## 서버 문서

서버 문서와 아키텍처 문서는 `V3.0.0` 태그를 사용합니다. API Gateway, Proxy, Orchestrator 문서는 3.0 QA 시점의 소스에 연결됩니다. Orchestrator 저장소의 설치 문서에는 2.0.0 명령이 남아 있으므로 아래 표의 **3.0 설치**를 사용하세요.

| 구성 요소 | 문서 |
| --- | --- |
| TA | [설치](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/installation/OpenDID_TAServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/admin/OpenDID_TAAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/api/TAS_API_ko.md) |
| Issuer | [설치](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/installation/OpenDID_IssuerServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/admin/OpenDID_IssuerAdmin_Operation_Guide_ko.md) · [OID4VCI API](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/api/Issuer_API_ko.md) |
| Verifier | [설치](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/installation/OpenDID_VerifierServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/admin/OpenDID_VerifierAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/api/Verifier_API_ko.md) |
| API Gateway | [설치](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/installation/OpenDID_APIGatewayServer_InstallationAndOperation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/api/APIGateway_API_ko.md) |
| CA | [설치](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/installation/OpenDID_CAServer_Installation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/api/CAS_API_ko.md) |
| Wallet | [설치](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/installation/OpenDID_WalletServer_Installation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/api/Wallet_API_ko.md) |
| Proxy | [API](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/api/Proxy_API_ko.md) · [에러 코드](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/errorCode/Proxy_ErrorCode.md) |
| Ledger Service | [설치](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/api/LedgerService_API_ko.md) |
| Demo | [설치·사용](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide_ko.md) |
| Orchestrator | [3.0 설치](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md) · [사용자 설명서](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/docs/manual/orchestrator_manual_ko.md) |

## 아키텍처·클라이언트

- [OID4VCI 발급 아키텍처](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VCI%20Issuance_ko.md)
- [OID4VP 제출 아키텍처](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VP%20Presentation_ko.md)
- [Android CA 앱](https://github.com/OmniOneID/did-ca-aos), [iOS CA 앱](https://github.com/OmniOneID/did-ca-ios): 클라이언트별 V3 문서는 별도로 갱신 예정입니다.
