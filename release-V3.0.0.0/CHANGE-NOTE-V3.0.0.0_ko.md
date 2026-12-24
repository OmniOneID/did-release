# 변경 노트 - OpenDID v3.0.0.0

## 신규 및 변경 기능

- Holder 앱과 Issuer 사이에서 OpenDID VC 발급과 폐기를 중계하는 Proxy를 추가했습니다. 지갑·DID 등록은 필요하지 않습니다.
- Issuer에 OID4VCI Credential Offer, Pre-Authorized Code 및 Authorization Code 발급, Issuer Metadata, Credential 발급, Status List 기능을 추가했습니다.
- Holder DID 서명 기반 Credential 폐기 기능을 OpenDID 확장으로 추가했습니다. 표준 OID4VCI 폐기 프로토콜을 의미하지 않습니다.
- Verifier에 OID4VP 검증과 SD-JWT VC·mdoc 처리를 추가했습니다.
- Orchestrator에 Proxy 관리와 서버 JAR 버전 3.0.0 설정을 반영했습니다.
- TA에 OID4VCI 발급자 승인과 mdoc 신뢰 발급자 관리를 추가했습니다. 사용자 주도 Webview 발급은 Issuer가 먼저 등록을 요청한 뒤 TA에서 승인합니다.
- Ledger Service에 역할별 API Key 검증을 추가했습니다. 검증을 켜기 전에 호출 서버별로 키를 설정합니다.

## 문서

- [Orchestrator 설치 가이드](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md)
- [수동 설치 가이드](./OpenDID_Installation_Guide-V3.0.0.0_ko.md)
- [시스템 요구사항](./OpenDID_System_Requirements_ko.md)
- [문서 허브](./OpenDID_Documentation_Hub_ko.md)
- [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md#검증-대상과-버전)

## 릴리스 상태

통합 릴리스는 **3.0.0.0**, 개별 서버 빌드는 **3.0.0**입니다. [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md)에서 모듈별 검증 기준과 연동 버전을 확인하세요. 9개 서버의 실행 JAR가 모두 게시되기 전에는 [수동 설치 가이드](./OpenDID_Installation_Guide-V3.0.0.0_ko.md)에 따라 소스에서 빌드합니다.
