# OpenDID 설치 가이드 — Orchestrator — v3.0.0.0

## 1. OpenDID 소개

이 문서는 Orchestrator를 사용해 OpenDID 3.0 통합 환경을 구성하는 방법을 설명합니다. 통합 릴리스 버전은 3.0.0.0, 개별 서버 빌드 버전은 3.0.0입니다. Orchestrator는 TA, Issuer, Verifier, API Gateway, CA, Wallet, Proxy, Demo와 선택한 원장 백엔드를 관리합니다.

Proxy는 OpenDID VC 발급·폐기 시 Holder 앱과 Issuer 사이에서 TA 대신 중계하는 서비스입니다. 엔티티가 아니므로 지갑·DID 등록 단계가 없습니다. OID4VCI는 Issuer가 제공하는 별도의 발급 경로입니다.

## 2. 설치 개요

1. Java, Node.js, Git, Docker, Compose, Bash와 디스크 공간을 준비합니다.
2. Orchestrator 소스를 받고 각 3.0.0 서버 JAR를 빌드하거나 준비합니다.
3. Orchestrator를 시작하고 사용할 원장을 선택한 뒤 PostgreSQL과 원장 서비스를 시작합니다.
4. 서버별 설정을 확인하고 엔티티를 등록한 뒤 Issuer, TA 신뢰 목록, Verifier를 설정합니다.
5. OpenDID, OID4VCI, OID4VP 통합 테스트를 실행합니다.

## 3. 시스템 요구사항

[시스템 요구사항](./OpenDID_System_Requirements_ko.md)을 확인하세요. 기본 포트 9001, 8090–8095, 8097–8099, 5430의 사용 가능 여부를 확인하거나 Orchestrator 설정을 수정합니다. 서버 빌드는 Java 21을 사용하며 Gradle은 각 저장소의 wrapper를 사용합니다.

## 4. 사전 준비

Git, Java 21, Node.js 22.12.0, Docker, Compose, Bash를 준비하고 [시스템 요구사항](./OpenDID_System_Requirements_ko.md)의 실행 전 점검을 마칩니다. [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md#검증-대상과-버전)에서 각 모듈의 검증 대상 버전을 확인합니다.

## 5. 설치 및 등록

### 5.1. Orchestrator 소스와 서버 아티팩트

```bash
git clone --branch release/QA-v3.0.0 https://github.com/OmniOneID/did-orchestrator-server.git
cd did-orchestrator-server
git checkout --detach 40d6709730126832e1aa7bccb9c4da1951a702cf
cd source/did-orchestrator-server
./gradlew build
```

브랜치가 삭제된 경우 [수동 설치 가이드 4.1절](./OpenDID_Installation_Guide-V3.0.0.0_ko.md#41-소스와-버전-확인)에 따라 위 커밋을 받습니다. 이후 명령은 `configs/application.yml`이 있는 `source/did-orchestrator-server`에서 실행합니다.

[수동 설치 가이드 5.1절](./OpenDID_Installation_Guide-V3.0.0.0_ko.md#51-서버별-빌드와-실행)에 따라 9개 서버를 빌드합니다. 실행 JAR(`*-3.0.0.jar`)를 `jars/` 아래의 `API`, `CA`, `Demo`, `Issuer`, `LSS`, `Proxy`, `TA`, `Verifier`, `Wallet` 폴더에 각각 넣고 `configs/application.yml`의 파일명과 대조합니다. API Gateway와 Proxy를 포함해 9개 모두 `V3.0.0` 릴리스에 게시된 경우에만 `bash download.sh 3.0.0`으로 이 단계를 대체할 수 있습니다.

**Linux·WSL2 호환성** — `/bin/sh`가 `dash`이면 원장 시작 스크립트에서 Bash 배열을 처리하지 못해 서버 설정 생성이 중단됩니다. 시작 전에 선택한 원장의 로컬 `start.sh`에서 `easy-adoption-injector.sh`를 호출하는 마지막 줄을 아래 표의 명령으로 바꿉니다. 시작 스크립트의 다른 명령은 유지합니다.

| 파일 | 설정 생성 스크립트 호출 |
| --- | --- |
| `shells/LSS/start.sh` | `bash "$SCRIPT_DIR/easy-adoption-injector.sh" "$SERVER_IP"` |
| `shells/Besu/start.sh` | `bash easy-adoption-injector.sh "$SERVER_IP"` |

지갑, DID, 비밀번호, API Key와 DB 파일은 저장소에 추가하지 않습니다. 원장을 시작하면 설정 생성 스크립트가 5.3절의 7개 서버 설정 파일을 다시 만듭니다. 기존 환경을 다시 시작할 때는 사용자 설정을 먼저 백업하세요.

### 5.2. Orchestrator 시작

```bash
./gradlew bootRun
```

실행 후 `http://localhost:9001`에 접속합니다. 처음 접속하면 Hyperledger Besu 또는 Ledger Service(LSS)를 선택합니다. Configuration에서 서버 JAR 버전 3.0.0과 Proxy 포트 8097을 확인합니다. 화면 조작은 [Orchestrator 사용자 설명서](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/docs/manual/orchestrator_manual_ko.md)를 따릅니다.

### 5.3. PostgreSQL과 원장 시작

1. Dashboard의 Repositories에서 PostgreSQL(기본 `5430`)을 시작합니다. `tas`, `issuer`, `verifier`, `cas`, `wallet` DB와 LSS 사용 시 `lss` DB가 준비됐는지 확인합니다.
2. 선택한 원장을 시작합니다. LSS의 기본 포트는 `8098`입니다. `jars/` 아래 `TA`, `Issuer`, `Verifier`, `CA`, `Wallet`, `API`, `Demo`에 각각 `application.yml`이 생성되고 선택한 프로파일과 서버 주소가 반영됐는지 확인합니다. 파일이 없거나 비어 있으면 서비스 시작 전에 5.1절의 Bash 호출과 원장 로그를 확인합니다.
3. Proxy는 별도 설정 파일인 `jars/Proxy/application.yml`을 사용합니다. `issuer.url`의 기본값 `http://localhost:8091`을 Proxy에서 접근 가능한 Issuer 주소와 대조합니다. 7개 서버의 사용자 설정은 생성된 파일과 비교해 필요한 값만 다시 적용합니다.
4. LSS를 사용하면 [수동 설치 가이드 4.3절](./OpenDID_Installation_Guide-V3.0.0.0_ko.md#43-lss-api-key)에 따라 서버별 키를 설정한 뒤 검증을 켭니다. API Gateway 설정을 외부 파일로 지정할 경우 `jars/API/application.yml`의 `lss.api-key` 값도 확인합니다.

![Proxy가 실행 중인 Orchestrator 대시보드](./images/orchestrator-proxy-running-v3.jpg)

### 5.4. 엔티티 등록과 서비스 시작

[수동 설치 가이드 5.2절](./OpenDID_Installation_Guide-V3.0.0.0_ko.md#52-엔티티-등록-순서)에 따라 TA를 먼저 시작하고 등록합니다. API Gateway의 원장 연결을 확인한 뒤 Issuer, Verifier, CA, Wallet을 차례로 시작하고 등록합니다. 지갑과 DID Document는 필요한 엔티티에만 생성합니다. Proxy와 Demo는 일반 서비스로 시작합니다. `/entities` 응답에 Proxy가 없고 Proxy 화면에 지갑·DID 생성 버튼이 없는지 확인합니다. 상태와 로그에서 Issuer 연결을 확인합니다.

## 6. 어드민 설정

각 Admin Console에서 첫 로그인 시 비밀번호를 변경하고 엔티티 등록을 마칩니다. KYC, VC Schema, Issue Profile, OpenDID VP 정책은 [서버별 관리 문서](./OpenDID_Documentation_Hub_ko.md#서버-문서)를 따릅니다.

1. **Issuer**에서 발급자 Metadata, Credential Configurations, Client Settings를 설정합니다.
2. 사용자 주도 Webview 발급을 사용하면 **Issuer**에서 List Provider 등록을 요청한 뒤 **TA**에서 승인합니다.
3. mdoc을 검증하면 **TA**에서 Issuer의 공개 Metadata를 불러와 허용할 `docType`을 선택합니다.
4. **Verifier**에서 Configuration, DCQL Scope, Policy를 설정합니다.

화면 예시는 3.0 서버의 관리 문서와 2026-11-10에 신규 로컬 DB에서 촬영한 화면입니다. 8190·8191·8192는 캡처 환경의 포트입니다. 실제 환경에서는 각 서버와 지갑에서 접근할 수 있는 주소를 사용합니다. 등록과 설정을 마친 뒤 7절에서 실제 발급과 제출을 검증합니다.

### 6.1. Issuer Admin — OID4VCI 발급

엔티티 등록 후 Metadata → Credential Configurations → Client Settings 순서로 설정합니다. 사용자 주도 Webview 발급에만 List Provider 등록을 추가합니다. VC Schema와 Issue Profile은 [Issuer Admin 가이드](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/admin/OpenDID_IssuerAdmin_Operation_Guide_ko.md)를 따릅니다.

#### 6.1.1. Issuer Metadata

**EDIT**에서 Credential Issuer 기준 URL, Authorization Servers, 요청·응답 암호화 설정을 확인하고 변경 사항을 저장합니다. Credential Offer, Credential, Nonce, Revocation, Deferred, Notification Endpoint는 기준 URL에 따라 표시되는 **읽기 전용** 값입니다. 저장 후 `/.well-known/openid-credential-issuer`를 조회해 지갑에서 각 주소에 접근할 수 있는지 확인합니다.

| 화면 항목 | 설명 |
| --- | --- |
| Credential Issuer / Authorization Servers | 발급자 기준 URL과 인증·인가를 처리할 서버 URL입니다. |
| Credential Offer / Credential / Nonce Endpoint | 발급 제안, Credential 요청, 일회용 `c_nonce` 요청 주소입니다. |
| Revocation / Deferred / Notification Endpoint | 폐기, 지연 발급, 결과 알림 주소입니다. 폐기는 OpenDID 확장입니다. |
| Request / Response Encryption | 발급 요청·응답 암호화 지원 방식과 필수 여부입니다. |

<img src="./images/issuer-oid4vci-metadata.png" width="800" alt="Issuer OID4VCI Metadata 설정 예시"/>

- Issuer Metadata 설정 예시입니다. 발급자 주소와 공개 Endpoint를 확인합니다.

<img src="./images/issuer-oid4vci-metadata-live.jpg" width="800" alt="실제 Issuer Metadata 상단"/>

- 실제 Metadata 상단입니다. 캡처용 Issuer의 공개 주소와 기본 설정을 확인합니다.

<img src="./images/issuer-oid4vci-metadata-live-bottom.jpg" width="800" alt="실제 Issuer Metadata Endpoint 하단"/>

- 같은 화면의 하단입니다. Credential·Nonce 등 Endpoint가 8191을 가리킵니다.

#### 6.1.2. Credential Configurations

발급할 Credential의 형식과 Wallet에 노출할 Metadata를 등록합니다. 캡처 환경에서는 `CaptureMdocPID`를 `mso_mdoc-did` 형식과 `org.omnione.opendid.doc` doctype으로 저장했습니다. 등록한 Configuration은 공개 Issuer Metadata의 `credential_configurations_supported`에 조회 시 반영됩니다.

| 화면 항목 | 설명 |
| --- | --- |
| Configuration ID / Format | 발급 구성을 식별하는 값과 Credential 형식입니다. |
| Identifiers (SDK) | SDK가 Credential을 식별하는 값입니다. 캡처 예시는 `mDocPID`입니다. |
| Document type (doctype) / Display name | mdoc의 실제 문서 유형과 Wallet에 표시할 이름입니다. |
| Scope / Cryptographic binding methods | Scope로 요청할 때의 값과 키 바인딩 방식입니다. |
| Claims | Claim 경로, 표시 이름, 필수 여부, 값 형식을 정의합니다. |

<img src="./images/issuer-oid4vci-config-register-live.jpg" width="800" alt="실제 Credential Configuration 등록 폼 상단"/>

- 저장 전 등록 폼 상단입니다. Configuration ID, 형식, SDK Identifier를 입력합니다.

<img src="./images/issuer-oid4vci-config-register-live-bottom.jpg" width="800" alt="실제 Credential Configuration 등록 폼 하단"/>

- 같은 폼의 하단입니다. docType, 표시 이름, Claim을 설정하는 영역입니다.

<img src="./images/issuer-oid4vci-config-list-active-live.jpg" width="800" alt="실제 Issuer Credential Configuration 저장 목록"/>

- 저장된 Credential Configuration 목록입니다. CaptureMdocPID와 mdoc 형식을 확인합니다.

<img src="./images/issuer-oid4vci-config-active-live.jpg" width="800" alt="실제 Issuer mdoc Credential Configuration 상세 상단"/>

- 저장된 설정 상세 상단입니다. CaptureMdocPID, mso_mdoc-did, mDocPID가 표시됩니다.

<img src="./images/issuer-oid4vci-config-active-live-bottom.jpg" width="800" alt="실제 Issuer mdoc Credential Configuration 상세 하단"/>

- 저장된 설정 상세 하단입니다. `org.omnione.opendid.doc`과 given_name Claim을 확인합니다.

#### 6.1.3. Client Settings

OID4VCI 인가에 사용할 공통 및 플랫폼별 Client 값을 확인합니다. Redirect URI는 인가가 끝난 뒤 앱으로 돌아갈 주소이며, 실제 앱에 등록된 값과 일치해야 합니다. 캡처는 현재 설정값을 보여 주며 새 Client를 생성한 결과는 아닙니다.

| 화면 항목 | 설명 |
| --- | --- |
| Main Client Settings | 공통 Client ID, Secret, Redirect URI, Scope입니다. |
| Android / iOS Client | 각 모바일 앱에서 사용할 Client ID와 Redirect URI입니다. |
| Android / iOS OpenID Client | OpenID 방식 앱에서 사용할 별도 Client 설정입니다. |

<img src="./images/issuer-oid4vci-client-settings.png" width="800" alt="Issuer Client Settings 예시"/>

- 클라이언트 설정 예시입니다. 앱별 Client ID와 Redirect URI를 확인합니다.

<img src="./images/issuer-oid4vci-client-settings-live.jpg" width="800" alt="실제 Issuer Client Settings 상단"/>

- 클라이언트 설정 상단입니다. OID4VCI 인가와 Client 기본값을 확인합니다.

<img src="./images/issuer-oid4vci-client-settings-live-middle.jpg" width="800" alt="실제 Issuer Client Settings 중단"/>

- 클라이언트 설정 중단입니다. Android·iOS 앱의 Client ID와 Redirect URI를 보여 줍니다.

<img src="./images/issuer-oid4vci-client-settings-live-bottom.jpg" width="800" alt="실제 Issuer Client Settings 하단"/>

- 클라이언트 설정 하단입니다. OpenDID용 Android·iOS Client 값을 보여 줍니다.

#### 6.1.4. List Provider

사용자 주도 Webview 발급을 사용하는 경우에만 요청합니다. **List Provider URL**은 읽기 전용입니다. Issuer의 `src/main/resources/config/application.yml` 또는 외부 설정에서 `list.url`을 TA의 기준 URL로 지정합니다. Orchestrator로 실행할 때는 `jars/Issuer/application.yml`에서 재정의할 수 있습니다. 변경했다면 Issuer를 다시 시작하고 표시된 주소와 Metadata URI를 확인한 뒤 등록을 요청합니다.

| 화면 항목 | 설명 |
| --- | --- |
| List Provider URL | Issuer의 `list.url`에서 읽은 TA 주소입니다. 화면에서 직접 변경할 수 없습니다. |
| Credential Issuer | Issuer DID에서 불러온 발급자 식별자입니다. |
| Credential Issuer Metadata URI / User Initiation URI | 발급자 정보 조회 주소와 발급 시작 주소입니다. |
| Registration Status / Refresh | Issuer에 저장된 요청 시점의 상태와 등록 정보 재조회 기능입니다. |

<img src="./images/issuer-oid4vci-list-provider.png" width="800" alt="Issuer List Provider 등록 예시"/>

- List Provider 등록 예시입니다. TA 주소와 Issuer Metadata URI를 확인한 뒤 요청합니다.

<img src="./images/issuer-oid4vci-list-provider-live.jpg" width="800" alt="실제 Issuer List Provider 등록 전 폼"/>

- 등록 전 화면입니다. 기본 TA 주소는 `http://127.0.0.1:8090`이며 캡처 환경에서는 `list.url`에 포트 8190을 사용했습니다.

<img src="./images/issuer-oid4vci-list-provider-requested-live.jpg" width="800" alt="TA 승인 후에도 REQUESTED를 표시하는 실제 Issuer List Provider 화면"/>

- Issuer의 `REQUESTED`는 요청 시 저장한 상태입니다. TA 승인 후 현재 상태는 TA Admin의 OID4VCI Credential Issuers 상세에서 확인합니다.

### 6.2. TA Admin — 신뢰 목록

#### 6.2.1. OID4VCI Credential Issuers

사용자 주도 Webview 발급을 사용하면 Issuer가 List Provider 등록을 요청한 뒤 이 화면에 `REQUESTED` 항목이 나타납니다. TA 관리자는 Issuer Metadata URI와 발급 시작 URI를 확인한 뒤 `ACTIVE`로 승인합니다. 목록이 비어 있으면 [6.1.4절](#614-list-provider)의 요청과 TA 주소를 확인합니다.

| 화면 항목 | 설명 |
| --- | --- |
| Credential Issuer | 등록을 요청한 발급자 식별자입니다. 캡처 환경에서는 `did:omn:issuer`입니다. |
| Credential Issuer Metadata URI | Wallet과 List Provider가 발급자 정보를 조회할 주소입니다. |
| User Initiation URI | 사용자가 발급 절차를 시작할 주소입니다. |
| Current Status / Status History | 현재 승인 상태와 변경 이력을 확인합니다. |

<img src="./images/ta-oid4vci-issuer-detail.png" width="800" alt="TA OID4VCI 발급자 상태·이력 예시"/>

- OID4VCI 발급자 상세 예시입니다. 요청 상태와 변경 이력을 확인하는 위치를 보여 줍니다.

<img src="./images/ta-oid4vci-issuers-live.jpg" width="800" alt="실제 TA OID4VCI 발급자 목록 초기 상태"/>

- Issuer 요청 전의 목록입니다. 등록된 발급자가 없어 행이 비어 있습니다.

<img src="./images/ta-oid4vci-issuer-active-live.jpg" width="800" alt="실제 TA OID4VCI 발급자 ACTIVE 상세"/>

- TA가 Issuer 요청을 승인한 결과입니다. 현재 상태와 변경 이력이 ACTIVE로 표시됩니다.

#### 6.2.2. mDoc Trusted Issuers

mdoc을 검증할 때 등록된 Issuer를 선택합니다. [6.1.2절](#612-credential-configurations)에서 저장한 mdoc 구성이 공개 Metadata에 표시되는지 확인한 뒤 **Load docTypes**로 불러와 필요한 유형만 허용합니다. 캡처 환경에서는 `org.omnione.opendid.doc`을 허용했습니다.

| 화면 항목 | 설명 |
| --- | --- |
| Issuer / DID | 신뢰할 Issuer 엔티티와 DID입니다. |
| Issuer metadata URL / Load docTypes | Metadata URL에서 발급자가 선언한 mdoc 유형을 읽습니다. |
| docTypes / Current Status | 검증에 허용한 문서 유형과 등록 상태입니다. |

<img src="./images/ta-mdoc-edit-live.jpg" width="800" alt="TA mdoc 신뢰 발급자 docType 수정 화면"/>

- 등록된 Issuer의 Metadata에서 `org.omnione.opendid.doc`을 불러와 허용한 화면입니다.

<img src="./images/ta-mdoc-register-live.jpg" width="800" alt="실제 TA mdoc 신뢰 발급자 등록 폼 초기 상태"/>

- mdoc 신뢰 발급자 등록 전 화면입니다. Issuer와 docType을 지정하는 폼입니다.

<img src="./images/ta-mdoc-issuer-active-live.jpg" width="800" alt="실제 TA mdoc 신뢰 발급자 ACTIVE 상세"/>

- 등록된 mdoc 신뢰 발급자 상세입니다. 허용한 docType과 ACTIVE 상태를 확인합니다.

### 6.3. Verifier Admin — OID4VP 검증

Verifier 엔티티 등록 후 Configuration → DCQL Scope Management → Policy Management 순서로 설정합니다. 기존 OpenDID VP 정책은 [Verifier Admin 가이드](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/admin/OpenDID_VerifierAdmin_Operation_Guide_ko.md)를 따릅니다.

#### 6.3.1. Configuration

Wallet에 전달할 Verifier 정보, 세션 유효 시간, 암호화 옵션을 설정합니다. 이 설정은 Verifier 서버에 하나만 있으며 모든 OID4VP 요청에 적용됩니다. 캡처 환경에서는 Base URL을 `http://127.0.0.1:8192`로 저장했습니다.

| 화면 항목 | 설명 |
| --- | --- |
| Base URL / Client Name | Wallet이 접속할 Verifier 기준 주소와 사용자에게 표시할 이름입니다. |
| Client ID Scheme / Value | Verifier 식별 방식과 DID 또는 Redirect URI 값입니다. |
| Session TTL / Invocation Scheme | 검증 세션 유효 시간과 Wallet 호출 URI 스킴입니다. |
| Response Mode / JWE | `direct_post.jwt` 응답과 암호화 알고리즘입니다. |
| Enforce Claim Constraints / JSON Preview | DCQL Claim 조건 강제 여부와 저장될 설정 미리보기입니다. |

<img src="./images/verifier-oid4vp-config.png" width="800" alt="Verifier OID4VP Configuration 예시"/>

- OID4VP 설정 예시입니다. Verifier 주소, Client ID, 응답 암호화 값을 확인합니다.

<img src="./images/verifier-oid4vp-config-live.jpg" width="800" alt="실제 Verifier OID4VP Configuration 상단"/>

- 실제 Configuration 상단입니다. Base URL 8192와 Verifier DID를 확인합니다.

<img src="./images/verifier-oid4vp-config-live-bottom.jpg" width="800" alt="실제 Verifier OID4VP Configuration 하단"/>

- 같은 화면의 하단입니다. direct_post.jwt와 JWE 설정, JSON Preview를 확인합니다.

#### 6.3.2. DCQL Scope Management

Scope는 Wallet에 요청할 Credential과 Claim을 DCQL Query로 묶습니다. Policy는 이 Scope를 참조합니다. 캡처 예시는 `capture_pid_mdoc` Scope에서 `org.omnione.opendid.doc` mdoc의 `given_name` Claim을 요청합니다.

| 화면 항목 | 설명 |
| --- | --- |
| Scope / Description / Enabled | 요청 식별자, 용도 설명, 사용 여부입니다. |
| Credential ID / Format | DCQL 안에서 Credential을 구분하는 ID와 요청 형식입니다. |
| Meta `doctype_value` | mdoc에서 요구할 문서 유형입니다. |
| Claims / DCQL Query JSON Preview | 요청할 Namespace·Claim과 생성된 Query를 확인합니다. |

<img src="./images/verifier-oid4vp-scope-edit-live.jpg" width="800" alt="Verifier DCQL Scope 편집 화면 상단"/>

- 저장된 mdoc Scope의 식별자, 형식, doctype을 확인합니다.

<img src="./images/verifier-oid4vp-scope-edit-live-bottom.jpg" width="800" alt="Verifier DCQL Scope 편집 화면 하단"/>

- Claim Namespace와 DCQL Query에 `org.omnione.opendid.doc`이 반영된 화면입니다.

<img src="./images/verifier-oid4vp-scope-register-live.jpg" width="800" alt="실제 Verifier DCQL Scope 등록 폼 상단"/>

- 등록 전 DCQL Scope 폼 상단입니다. Scope와 Credential ID를 입력합니다.

<img src="./images/verifier-oid4vp-scope-register-live-bottom.jpg" width="800" alt="실제 Verifier DCQL Scope 등록 폼 하단"/>

- 같은 폼의 하단입니다. 형식별 Metadata와 JSON Preview를 확인합니다.

<img src="./images/verifier-oid4vp-scope-list-active-live.jpg" width="800" alt="실제 Verifier DCQL Scope 저장 목록"/>

- 저장된 Scope 목록입니다. capture_pid_mdoc가 활성 상태로 표시됩니다.

<img src="./images/verifier-oid4vp-scope-active-live.jpg" width="800" alt="실제 Verifier DCQL Scope 상세"/>

- 저장된 Scope 상세 상단입니다. Scope 이름과 DCQL Query의 앞부분을 확인합니다.

<img src="./images/verifier-oid4vp-scope-active-live-bottom.jpg" width="800" alt="실제 Verifier DCQL Scope 상세 하단"/>

- 같은 상세의 하단입니다. `org.omnione.opendid.doc`과 given_name Claim을 포함한 Query를 확인합니다.

#### 6.3.3. Policy Management

OID4VP Policy는 앞서 등록한 DCQL Scope 하나와 연결됩니다. 검증 요청을 시작할 때 Policy를 지정하면 연결된 Scope의 DCQL Query가 Wallet 요청에 사용됩니다. 캡처 환경에서는 `Capture PID mdoc policy`를 `capture_pid_mdoc`에 연결했습니다.

| 화면 항목 | 설명 |
| --- | --- |
| Policy Title | 검증 정책을 구분하는 제목입니다. |
| Scope | Policy가 사용할 DCQL Scope입니다. 등록 시 활성 Scope를 검색해 선택합니다. |
| Policy ID | 저장할 때 자동 부여되는 식별자입니다. |

<img src="./images/verifier-oid4vp-policy-register.png" width="800" alt="Verifier OID4VP Policy 등록 예시"/>

- OID4VP Policy 등록 예시입니다. 앞서 만든 DCQL Scope를 Policy에 연결합니다.

<img src="./images/verifier-oid4vp-policy-register-live.jpg" width="800" alt="실제 Verifier OID4VP Policy 등록 폼"/>

- 등록 전 Policy 폼입니다. 제목을 입력하고 DCQL Scope를 선택합니다.

<img src="./images/verifier-oid4vp-policy-list-active-live.jpg" width="800" alt="실제 Verifier OID4VP Policy 저장 목록"/>

- 저장된 Policy 목록입니다. Capture PID mdoc policy가 capture_pid_mdoc에 연결됐습니다.

<img src="./images/verifier-oid4vp-policy-active-live.jpg" width="800" alt="실제 Verifier OID4VP Policy 상세"/>

- Policy 상세입니다. 제목과 연결된 DCQL Scope를 확인합니다.

Demo의 서버 URL과 테스트 데이터는 [Demo 가이드](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide_ko.md)를 따릅니다. 실제 Credential 발급·Presentation 제출 결과는 [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md)에 별도로 기록합니다.

## 7. OpenDID 테스트 가이드

1. 선택한 서비스의 상태를 확인하고 Proxy에 지갑·DID 생성 버튼이 없는지 확인합니다.
2. Holder 등록 후 **Holder 앱 → Proxy → Issuer** 경로로 OpenDID VC를 발급합니다. 제안·프로파일·발급·완료 응답을 확인하고 이 발급 경로에서 TA가 중계하지 않는지 확인합니다.
3. Issuer의 OID4VCI 경로를 별도로 테스트합니다. Issuer Metadata와 Credential Offer를 조회하고, Pre-Authorized Code 또는 Authorization Code 흐름, Holder Proof, Credential 수령을 확인합니다. 호환 지갑과 [Demo 가이드](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide_ko.md)를 사용합니다.
4. Status List와 설정된 경우 OpenDID Holder 서명 기반 폐기 확장을 확인합니다. 잘못되거나 재사용한 Nonce·Proof 요청은 거절돼야 합니다.
5. Verifier에 OpenDID VP와 OID4VP Presentation을 각각 제출하고 SD-JWT VC·mdoc 지원 경로를 확인합니다.

결과는 [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md)에 기록합니다. Android·iOS 앱 설명은 별도로 갱신합니다.

![Proxy API 목록](./images/proxy-api-v3.jpg)
