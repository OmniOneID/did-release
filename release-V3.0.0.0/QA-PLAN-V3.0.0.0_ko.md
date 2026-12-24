# QA 계획서 V3.0.0.0

[English](./QA-PLAN-V3.0.0.0.md) · [변경 노트](./CHANGE-NOTE-V3.0.0.0_ko.md) · [문서 허브](./OpenDID_Documentation_Hub_ko.md)

| 구분 | 내용 |
| --- | --- |
| **착수미팅** | 미정 |
| **이슈할당** | 미정 |
| **검증요청목적** | OpenDID 3.0.0.0 통합 배포 전 신규 설치, 기존 발급·제출 경로와 OID4VC 연동 검증 |
| **대상 브랜치** | `did-release`의 `release/QA-v3.0.0` |
| **진행 상태** | 검증 예정. 실행 결과와 승인 기록 없음 |

## 검증 대상과 버전

[수동 설치](./OpenDID_Installation_Guide-V3.0.0.0_ko.md)와 [Orchestrator 설치](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md)를 각각 새 환경에서 검증합니다. [시스템 요구사항](./OpenDID_System_Requirements_ko.md)을 확인하고, 테스트에 사용한 커밋과 JAR 파일명을 기록합니다. 표의 `V3.0.0`은 검증 대상 버전입니다. CLI와 Besu Contract는 Orchestrator에 포함된 2.0.0 파일로 호환성을 확인합니다.

| 모듈 | 버전 | 검증 기준 | 주요 변경 및 검증 범위 |
| --- | --- | --- | --- |
| [did-doc-architecture](#did-doc-architecture) | 3.0.0 | `V3.0.0` | OID4VCI 발급·폐기, OID4VP 제출과 자격증명 형식 |
| [did-ta-server](#did-ta-server) | 3.0.0 | `V3.0.0` | 가입 증명서 게시, 발급자 승인과 mdoc 신뢰 목록 |
| [did-issuer-server](#did-issuer-server) | 3.0.0 | `V3.0.0` | OID4VCI, Status List와 Holder 서명 폐기 |
| [did-verifier-server](#did-verifier-server) | 3.0.0 | `V3.0.0` | OID4VP, DCQL Scope와 상태 검증 |
| [did-wallet-server](#did-wallet-server) | 3.0.0 | `V3.0.0` | 가입 증명서 URL 저장과 LSS 조회 |
| [did-ca-server](#did-ca-server) | 3.0.0 | `V3.0.0` | 앱 생성 사용자 ID 기반 가입과 증명서 조회 |
| [did-api-server](#did-api-server) | 3.0.0 | `V3.0.0` | DID Document 버전 조회와 LSS 키 전달 |
| [did-proxy-server](#did-proxy-server) | 3.0.0 | `V3.0.0` | OpenDID VC 발급·폐기 중계 |
| [did-cli-tool-server](#did-cli-tool-server) | 2.0.0 | `tool/did-cli-tool-server-2.0.0.jar` | 기존 CLI의 지갑·DID 생성 호환성 |
| [did-besu-contract](#did-besu-contract) | 2.0.0 | `shells/Besu/did-besu-contract-2.0.0.tar.gz` | 기존 컨트랙트 배포와 원장 호환성 |
| [did-demo-server](#did-demo-server) | 3.0.0 | `V3.0.0` | 발급 QR과 정책별 VP 제출 |
| [did-orchestrator-server](#did-orchestrator-server) | 3.0.0 | `V3.0.0` | Proxy 서비스 관리, 서버 설정 생성과 기동 |
| [did-ledger-service-server](#did-ledger-service-server) | 3.0.0 | `V3.0.0` | 역할별 API Key와 DID·VC 상태 이력 |
| [did-release](#did-release) | 3.0.0.0 | `release/QA-v3.0.0` | 국문·영문 가이드와 통합 버전 정합성 |

### 서버에 포함된 SDK

아래 버전은 서버별 `libs`에 포함된 JAR 기준입니다. 변경되지 않은 의존성도 함께 기록합니다. 각 SDK의 독립 릴리스, 모바일 앱·클라이언트 SDK와 `did-demo-app`은 이번 서버 검증 범위에서 제외합니다. 연동에 사용한 지갑과 앱 버전은 실행 기록에 남깁니다.

| 버전 | SDK |
| --- | --- |
| 3.0.0 | `did-common-sdk-server`, `did-crypto-sdk-server`, `did-issuer-sdk-server`, `did-mso-mdoc-sdk-server`, `did-oid4vc-authorization-sdk-server`, `did-oid4vc-formatter-sdk-server`, `did-oid4vci-sdk-server`, `did-oid4vp-sdk-server`, `did-sd-jwt-vc-sdk-server`, `did-ta-sdk-server`, `did-verifier-sdk-server` |
| 2.0.1 | `did-zkp-sdk-server` (Verifier) |
| 2.0.0 | `did-blockchain-sdk-server`, `did-core-sdk-server`, `did-datamodel-sdk-server`, `did-wallet-sdk-server`, `did-zkp-sdk-server` (Verifier는 ZKP SDK 2.0.1 사용) |
| 1.0.0 | `opendid-vc-sdk-server` |

## 모듈별 검증 항목

테스트용 사용자와 지갑을 준비합니다. 정상 발급한 Credential로 제출을 먼저 확인한 뒤 별도 테스트 건으로 폐기·재사용 거절을 검증합니다. `CLI`와 `BESU`는 해당 구성 요소를 사용할 때 확인합니다. 문서갱신 항목은 각 모듈의 동작과 대조할 문서입니다.

### did-doc-architecture

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | Markdown |
| **연동모듈** | Issuer, Verifier, Wallet |
| **문서갱신** | [OID4VCI Issuance](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VCI%20Issuance_ko.md) · [OID4VP Presentation](https://github.com/OmniOneID/did-doc-architecture/blob/V3.0.0/docs/concepts/OID4VP%20Presentation_ko.md) |
| **주요변경사항** | OID4VCI 발급·폐기, OID4VP 제출과 자격증명 형식 |
| **QA포인트** | **DOC-01** 아키텍처 문서의 두 인가 흐름을 Issuer API와 대조하고 발급 시작 주체와 각 요청의 수신자가 일치하는지 확인합니다.<br>**DOC-02** SD-JWT VC와 mdoc 예시의 형식·문서 유형이 발급자 Metadata와 Verifier 정책에 일치하고, Holder 서명 폐기가 OpenDID 확장으로 표시되는지 확인합니다. |

### did-ta-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | did-ta-sdk-server, Issuer, Verifier, LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/installation/OpenDID_TAServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/admin/OpenDID_TAAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/api/TAS_API_ko.md) |
| **주요변경사항** | 가입 증명서 게시, 발급자 승인과 mdoc 신뢰 목록 |
| **QA포인트** | **TA-01** TA 등록 후 엔티티를 승인합니다. 가입 응답의 증명서 URL에서 해당 엔티티의 증명서를 조회할 수 있어야 합니다.<br>**TA-02** Issuer 요청 전후를 비교합니다. 요청 후 `REQUESTED`가 나타나고 승인 후 TA 상세에서 `ACTIVE`가 보여야 합니다.<br>**TA-03** 공개 Metadata에서 mdoc 유형을 불러와 하나만 허용합니다. 저장 후 허용 목록에 선택한 `docType`만 남아야 합니다. |

### did-issuer-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | did-issuer-sdk-server, did-oid4vci-sdk-server, TA, Proxy, Wallet, LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/installation/OpenDID_IssuerServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/admin/OpenDID_IssuerAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/api/Issuer_API_ko.md) |
| **주요변경사항** | OID4VCI, Status List와 Holder 서명 폐기 |
| **QA포인트** | **ISS-01** Metadata를 저장하고 공개 URL과 6개 읽기 전용 Endpoint를 대조합니다. 발급 구성이 `credential_configurations_supported`에 나타나야 합니다.<br>**ISS-02** Pre-Authorized Code와 Authorization Code를 별도 실행합니다. 각 Credential Offer에서 토큰과 Holder Proof를 거쳐 요청한 형식의 Credential을 수령해야 합니다.<br>**ISS-03** 같은 Nonce와 Proof를 재사용하면 추가 발급이 거절돼야 합니다. 폐기 확장을 사용하면 Holder 서명 폐기 후 Status List에서 상태 변경을 확인합니다. |

### did-verifier-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | did-verifier-sdk-server, did-oid4vp-sdk-server, TA, Wallet, LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/installation/OpenDID_VerifierServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/admin/OpenDID_VerifierAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/api/Verifier_API_ko.md) |
| **주요변경사항** | OID4VP, DCQL Scope와 상태 검증 |
| **QA포인트** | **VER-01** DCQL Scope를 정책에 연결하고 SD-JWT VC와 mdoc을 각각 제출합니다. 요구한 클레임과 검증 형식이 결과에 표시돼야 합니다.<br>**VER-02** 필수 클레임이 없거나 상태 검증에서 폐기된 Credential은 거절돼야 합니다. 기존 OpenDID VP는 유효한 정책으로 제출에 성공해야 합니다. |

### did-wallet-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | TA, CA, LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/installation/OpenDID_WalletServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/admin/OpenDID_WalletAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/api/Wallet_API_ko.md) |
| **주요변경사항** | 가입 증명서 URL 저장과 LSS 조회 |
| **QA포인트** | **WAL-01** Wallet 가입 후 관리자 화면에서 증명서를 조회합니다. 서버를 재시작해도 TA가 반환한 URL로 같은 증명서를 조회할 수 있어야 합니다.<br>**WAL-02** LSS 검증을 켠 환경에서 유효한 조회 키로 DID Document를 읽고 비활성 키로 같은 요청이 거절되는지 확인합니다. |

### did-ca-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | TA, Wallet, LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/installation/OpenDID_CAServer_Installation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/admin/OpenDID_CAAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/api/CAS_API_ko.md) |
| **주요변경사항** | 앱 생성 사용자 ID 기반 가입과 증명서 조회 |
| **QA포인트** | **CA-01** 테스트 앱에서 새 사용자 ID로 `signup`을 호출해 비밀번호·OTP 없이 등록하고, 등록된 사용자로 Holder 절차를 진행합니다.<br>**CA-02** CA 가입 응답의 증명서 URL을 저장한 뒤 관리자 화면에 해당 증명서가 표시되는지 확인합니다. |

### did-api-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper |
| **연동모듈** | LSS / Besu |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/installation/OpenDID_APIGatewayServer_InstallationAndOperation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/api/APIGateway_API_ko.md) |
| **주요변경사항** | DID Document 버전 조회와 LSS 키 전달 |
| **QA포인트** | **API-01** 변경 이력이 있는 DID로 `/api/v1/did-doc`을 호출합니다. `versionId` 지정 시 해당 버전이, 생략 시 최신 문서가 반환돼야 합니다.<br>**API-02** `dev,lss`에서 `lss.api-key`를 주입한 뒤 조회합니다. 키 검증이 켜진 LSS에서 유효한 키는 허용되고 잘못된 키는 거절돼야 합니다. |

### did-proxy-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper |
| **연동모듈** | Holder, Issuer |
| **문서갱신** | [API](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/api/Proxy_API_ko.md) |
| **주요변경사항** | OpenDID VC 발급·폐기 중계 |
| **QA포인트** | **PRX-01** `issuer.url`을 설정하고 Holder → Proxy → Issuer로 발급 제안, 프로파일, 발급, 완료 및 폐기를 확인합니다. TA가 중계하지 않아야 합니다.<br>**PRX-02** Issuer에 연결할 수 없을 때 실패 응답과 로그를 확인합니다. Proxy에는 엔티티 등록이나 지갑·DID 생성 단계가 없어야 합니다. |

### did-cli-tool-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 2.0.0 |
| **개발환경** | Java 21, Orchestrator |
| **연동모듈** | TA, Issuer, Verifier, CA, Wallet |
| **문서갱신** | [Orchestrator 설치 및 엔티티 등록](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md) |
| **주요변경사항** | 기존 CLI의 지갑·DID 생성 호환성 |
| **QA포인트** | **CLI-01** 격리된 테스트 경로에서 가입 대상 엔티티의 지갑과 DID Document를 생성합니다. 각 서버가 자신의 파일을 읽고 등록을 진행할 수 있어야 합니다. |

### did-besu-contract

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 2.0.0 |
| **개발환경** | Docker Compose, Node.js, npm, Hardhat |
| **연동모듈** | Orchestrator, TA, Issuer, API Gateway |
| **문서갱신** | [Besu Contract](https://github.com/OmniOneID/did-besu-contract/blob/V2.0.0/README_ko.md) |
| **주요변경사항** | 기존 컨트랙트 배포와 원장 호환성 |
| **QA포인트** | **BESU-01** Besu 환경에서 컨트랙트를 배포하고 TA의 DID 등록·조회, Issuer의 VC 메타데이터 등록·조회를 확인합니다. 저장한 값과 조회 결과가 일치해야 합니다. |

### did-demo-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper |
| **연동모듈** | Issuer, Verifier, Proxy, Wallet |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide_ko.md) |
| **주요변경사항** | 발급 QR과 정책별 VP 제출 |
| **QA포인트** | **DEMO-01** OID4VC Issuing에서 Credential Offer QR과 Tx Code를 확인하고 호환 지갑으로 발급을 완료합니다. 기존 OpenDID Issuing도 확인합니다.<br>**DEMO-02** DID VP와 OID4VP 정책을 각각 선택합니다. QR을 스캔하고 제출을 완료한 뒤 Demo 결과가 Verifier의 세션 결과와 일치해야 합니다. |

### did-orchestrator-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL, Bash, Docker Compose, Node.js |
| **연동모듈** | API, CA, Demo, Issuer, Proxy, TA, Verifier, Wallet, LSS / Besu |
| **문서갱신** | [3.0 설치](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md) · [사용자 설명서](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/docs/manual/orchestrator_manual_ko.md) |
| **주요변경사항** | Proxy 서비스 관리, 서버 설정 생성과 기동 |
| **QA포인트** | **ORC-01** LSS와 Besu를 별도 환경에서 시작합니다. 각 환경에서 7개 서버 설정이 생성되고 Proxy의 별도 설정이 유지돼야 합니다.<br>**ORC-02** Proxy의 시작·중지·상태·로그를 확인합니다. `/entities` 응답과 지갑·DID 생성 대상에서 Proxy가 제외돼야 합니다. |

### did-ledger-service-server

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0 |
| **개발환경** | JDK 21, Gradle wrapper, PostgreSQL |
| **연동모듈** | TA, Issuer, Verifier, API Gateway, CA, Wallet |
| **문서갱신** | [설치](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide_ko.md) · [관리](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/admin/OpenDID_LedgerServiceAdmin_Operation_Guide_ko.md) · [API](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/api/LedgerService_API_ko.md) |
| **주요변경사항** | 역할별 API Key와 DID·VC 상태 이력 |
| **QA포인트** | **LSS-01** `TAS`, `ISSUER`, `READ` 키를 서버별로 등록하고 검증을 켭니다. 각 역할에서 허용하는 등록 또는 조회가 성공해야 합니다.<br>**LSS-02** 키 누락·비활성 키는 `401`, `READ` 키로 쓰기를 시도하면 `403`이어야 합니다. 정상 변경 후 DID와 VC 상태 이력을 조회합니다. |

### did-release

| 항목 | 내용 |
| --- | --- |
| **모듈버전** | 3.0.0.0 |
| **개발환경** | Git, Markdown |
| **연동모듈** | 위 검증 대상 전체 |
| **문서갱신** | [시스템 요구사항](./OpenDID_System_Requirements_ko.md) · [수동 설치](./OpenDID_Installation_Guide-V3.0.0.0_ko.md) · [Orchestrator](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md) · [문서 허브](./OpenDID_Documentation_Hub_ko.md) · [변경 노트](./CHANGE-NOTE-V3.0.0.0_ko.md) |
| **주요변경사항** | 국문·영문 가이드와 통합 버전 정합성 |
| **QA포인트** | **REL-01** 두 언어의 링크와 이미지를 확인하고 신규 환경에서 두 설치 경로를 재현합니다. 서버 버전과 포트, DB 이름, 관리자 설정 순서가 일치해야 합니다.<br>**REL-02** 공개 전 검증한 커밋과 배포 태그를 대조하고 각 실행 JAR의 파일명과 해시를 기록합니다. 차이가 있으면 원인과 재검증 결과를 남깁니다. |

## 검증 결과 기록

- 국문과 영문은 같은 항목 ID를 사용합니다. 실행 결과는 [공통 기록표](./QA-PLAN-V3.0.0.0.md#execution-log)에 한 번만 기록합니다. 아직 기록된 결과가 없습니다.
- 설치 방식, 원장, OS, 소스 커밋, JAR 파일명·해시, 사용한 앱·지갑 버전을 실행별로 기록합니다. 스크린샷과 로그에서 개인정보와 키, 토큰을 제거합니다.
- 항목마다 `Pass`(기대 결과 충족), `Fail`(불일치), `Blocked`(진행 불가), `N/A`(적용 제외) 중 하나를 기록합니다. 불일치·차단 시 재현 절차와 이슈를, 적용 제외 시 사유를 남깁니다.
- 재검증은 새 행에 기록합니다. 설치와 관리자 화면 확인만으로 발급·제출 검증을 통과 처리할 수 없습니다. 승인 여부는 [릴리스 절차](../docs/RELEASE-PROCESS.md)에 따라 별도로 기록합니다.
