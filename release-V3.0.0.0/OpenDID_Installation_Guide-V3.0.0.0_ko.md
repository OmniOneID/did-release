# OpenDID 설치 가이드 — 수동 설치 — v3.0.0.0

## 1. OpenDID 소개

이 문서는 OpenDID 3.0 서버를 개별적으로 설치하는 방법을 설명합니다. 통합 릴리스 버전은 3.0.0.0, 개별 서버 빌드 버전은 3.0.0입니다. Proxy는 Holder 앱과 Issuer 사이의 OpenDID VC 발급과 폐기를 중계합니다. Proxy에는 엔티티 등록이나 지갑·DID 생성이 필요하지 않습니다. OID4VCI 발급은 Issuer가 제공하는 별도 프로토콜 경로입니다.

## 2. 설치 개요

DB와 선택한 원장 백엔드를 준비한 뒤 TA와 API Gateway를 설치합니다. 이어 Issuer, Verifier, CA, Wallet, Proxy, Demo를 설정·실행합니다. 등록이 필요한 엔티티만 등록하고 관리자 설정을 마친 뒤 발급·제출 통합 테스트를 수행합니다.

## 3. 시스템 요구사항

[시스템 요구사항](./OpenDID_System_Requirements_ko.md)을 확인하세요. 수동 실행 시에도 Orchestrator 기본 포트를 참고할 수 있습니다. TA 8090, Issuer 8091, Verifier 8092, API 8093, CA 8094, Wallet 8095, Proxy 8097, Ledger Service 8098, Demo 8099. 포트와 백엔드 URL은 각 서버 설정에서 달라질 수 있습니다.

## 4. 사전 준비

Java 21, Git, PostgreSQL 도구를 준비합니다. 제공된 Docker 스크립트를 사용하면 [시스템 요구사항](./OpenDID_System_Requirements_ko.md)의 Compose와 Bash 점검도 진행합니다. 각 저장소의 Gradle wrapper를 사용합니다.

### 4.1. 소스와 버전 확인

[QA 계획서](./QA-PLAN-V3.0.0.0_ko.md#검증-대상과-버전)의 버전 표를 기준으로 소스를 받습니다. TA, Issuer, Verifier, CA, Wallet, Demo, Ledger Service는 `V3.0.0` 태그를 사용합니다. API Gateway와 Proxy는 5.1절의 각 문서 링크에 지정된 QA 커밋을 사용합니다. 아래는 TA와 Proxy의 예입니다.

```bash
git clone --branch V3.0.0 https://github.com/OmniOneID/did-ta-server.git
git clone --branch release/QA-v3.0.0 https://github.com/OmniOneID/did-proxy-server.git
git -C did-proxy-server checkout --detach 8654bcde597325aa1268a461d6f18844cfc5c987
```

QA 브랜치가 삭제된 경우 `--branch release/QA-v3.0.0` 없이 복제하고, 해당 저장소에서 `git fetch origin <커밋 SHA>` 후 `git checkout --detach <커밋 SHA>`를 실행합니다. 기존 작업 폴더에 변경이 있다면 새 폴더에서 진행합니다. 각 프로젝트의 `build.gradle`에서 `version = '3.0.0'`을 확인하고 `git rev-parse HEAD` 값을 QA 기록에 남깁니다.

### 4.2. 데이터베이스·원장·설정

PostgreSQL에 서버별 DB와 접근 계정을 준비합니다. 아래는 `dev` 프로파일에서 사용하는 `src/main/resources/config/` 하위 파일과 기본 DB 이름입니다. 연결 URL과 계정은 해당 파일의 `spring.datasource` 또는 배포 환경의 외부 설정에서 지정합니다. `*-sample.yml`은 예제용입니다.

| 서버 | 설정 파일 | DB |
| --- | --- | --- |
| TA | `application-databases.yml` | `tas` |
| Issuer | `application-database.yml` | `issuer` |
| Verifier | `application.yml` → `spring.datasource` | `verifier` |
| CA | `application-database.yml` | `cas` |
| Wallet | `application-database.yml` | `wallet` |
| Ledger Service | `application-database.yml` | `lss` |

기본 PostgreSQL 포트는 `5430`입니다. 마이그레이션은 5.1절의 서버별 문서를 따릅니다. Verifier는 `application.yml`에 DB 설정이 있으므로 `application-databases-sample.yml`을 수정해도 `dev` 연결이 바뀌지 않습니다.

- **Besu**를 선택하면 [Besu Contract](https://github.com/OmniOneID/did-besu-contract/blob/V2.0.0/README_ko.md)의 네트워크와 컨트랙트를 준비하고 각 서버의 블록체인 설정을 확인합니다.
- **Ledger Service(LSS)**를 선택하면 [LSS 설치 가이드](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide_ko.md)에 따라 `lss` DB와 서버를 먼저 준비합니다. TA, Issuer, Verifier, CA, Wallet, API Gateway에서 `application-lss.yml`의 `lss.url`을 실제 주소로 설정하고 `dev,lss` 프로파일로 실행합니다. LSS 서버 자체는 `dev`로 실행합니다.

서버별 포트, TA 및 연동 서버 URL, 지갑 경로를 확인합니다. Proxy의 `issuer.url`은 실제 Issuer 주소로 바꿉니다. 컨테이너에서 `localhost`는 해당 컨테이너를 가리킵니다.

### 4.3. LSS API Key

LSS에서 API Key 검증을 사용할 때 다음 순서로 설정합니다. 이미 검증이 켜져 있으면 각 서버가 원장을 처음 호출하기 전에 키를 등록합니다.

1. LSS Admin의 **API Key Management**에서 호출 서버마다 키를 발급합니다. TA는 `TAS`, Issuer는 `ISSUER`, 조회 전용 서버는 `READ` 역할을 선택합니다. 발급된 키는 한 번만 표시되며 소스와 QA 기록에 남기지 않습니다.
2. TA, Issuer, Verifier, CA, Wallet의 관리자 화면에서 **Server Configuration → Ledger Service Server**에 키를 저장합니다(`API_KEY_LSS`). API Gateway는 `application-lss.yml`의 `lss.api-key` 값을 외부 설정으로 주입합니다.
3. 호출 서버 설정을 마친 뒤 LSS Admin의 **Server Configuration → API Key Validation**을 켜고 **Update**를 누릅니다. 즉시 적용됩니다.
4. 각 서버에서 허용된 원장 작업을 확인합니다. `X-API-Key`가 없거나 키가 유효하지 않으면 `401`, 역할이 부족하면 `403`이 반환됩니다. 자세한 절차는 [LSS 설치 가이드 8장](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide_ko.md#81-api-key-개요)을 참고하세요.

## 5. 설치 및 등록

### 5.1. 서버별 빌드와 실행

아래는 Besu를 사용하는 TA의 예입니다. 각 서버의 실행 순서는 5.2절을 따릅니다. Orchestrator용 JAR만 준비한다면 `ls`까지 실행합니다. 관리 화면을 사용하는 서버는 프런트엔드도 함께 빌드합니다.

```bash
cd did-ta-server/source/did-ta-server
./gradlew clean build
ls build/libs/*3.0.0*.jar
java -jar build/libs/did-ta-server-3.0.0.jar --spring.profiles.active=dev
```

다른 서버는 아래 표에 따라 경로와 실행 JAR 이름을 변경합니다. `*-plain.jar`는 제외합니다. 4.2절의 LSS 호출 서버는 마지막 옵션을 `--spring.profiles.active=dev,lss`로 바꿉니다. 각 서버를 별도 터미널에서 실행하고 시작 로그에서 DB·원장 연결을 확인합니다. 상태 확인 API가 제공되면 `http://127.0.0.1:<포트>/actuator/health`도 확인합니다.

| 서버 저장소 | Gradle 프로젝트 | 상세 설치 문서 |
| --- | --- | --- |
| `did-ledger-service-server` | `source/did-ledger-service-server` | [Ledger Service](https://github.com/OmniOneID/did-ledger-service-server/blob/V3.0.0/docs/installation/OpenDID_LedgerService_InstallationAndOperation_Guide_ko.md) |
| `did-ta-server` | `source/did-ta-server` | [TA](https://github.com/OmniOneID/did-ta-server/blob/V3.0.0/docs/installation/OpenDID_TAServer_Installation_Guide_ko.md) |
| `did-api-server` | `source/did-api-server` | [API Gateway](https://github.com/OmniOneID/did-api-server/blob/a6d9affeb7dbd747915b5ff7858d1c8597b2e541/docs/installation/OpenDID_APIGatewayServer_InstallationAndOperation_Guide_ko.md) |
| `did-issuer-server` | `source/did-issuer-server` | [Issuer](https://github.com/OmniOneID/did-issuer-server/blob/V3.0.0/docs/installation/OpenDID_IssuerServer_Installation_Guide_ko.md) |
| `did-verifier-server` | `source/did-verifier-server` | [Verifier](https://github.com/OmniOneID/did-verifier-server/blob/V3.0.0/docs/installation/OpenDID_VerifierServer_Installation_Guide_ko.md) |
| `did-ca-server` | `source/did-ca-server` | [CA](https://github.com/OmniOneID/did-ca-server/blob/V3.0.0/docs/installation/OpenDID_CAServer_Installation_Guide_ko.md) |
| `did-wallet-server` | `source/did-wallet-server` | [Wallet](https://github.com/OmniOneID/did-wallet-server/blob/V3.0.0/docs/installation/OpenDID_WalletServer_Installation_Guide_ko.md) |
| `did-proxy-server` | `source/did-proxy-server` | [Proxy API](https://github.com/OmniOneID/did-proxy-server/blob/8654bcde597325aa1268a461d6f18844cfc5c987/docs/api/Proxy_API_ko.md) |
| `did-demo-server` | `source/did-demo-server` | [Demo](https://github.com/OmniOneID/did-demo-server/blob/V3.0.0/docs/installation/OpenDID_DemoServer_InstallationAndOperation_Guide_ko.md) |

### 5.2. 엔티티 등록 순서

1. TA Admin Console에서 서버 비밀번호, 기본 정보, DID 생성, 원장 등록, 가입 증명서 발급을 완료합니다. TA를 먼저 등록해야 다른 엔티티의 요청을 승인할 수 있습니다.
2. API Gateway는 선택한 원장 백엔드 연결을 확인합니다. TA 엔티티 등록 대상은 아닙니다.
3. Issuer → Verifier → CA → Wallet 관리자 화면에서 각각 DID Document를 생성하고 TA 등록을 요청합니다. TA 관리자에서 요청을 승인하고 원장에 등록한 다음, 해당 서버 관리자 화면에서 가입 증명서 발급을 마칩니다.
4. Proxy의 `issuer.url`을 확인한 뒤 실행합니다. Proxy에는 지갑·DID·TA 등록 단계가 없습니다.
5. Demo에 실행 중인 서버 URL과 테스트 데이터를 입력합니다. Demo도 TA 등록 대상이 아닙니다.

등록 화면별 입력값과 상세 동작은 [서버별 관리 문서](./OpenDID_Documentation_Hub_ko.md#서버-문서) 및 [관리 화면 캡처](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md#6-어드민-설정)를 따릅니다. Android·iOS 클라이언트 설치는 각각 별도로 진행합니다.

| 순서 | 구성 요소 | 작업 |
| --- | --- | --- |
| 1 | PostgreSQL 및 Besu 또는 Ledger Service | DB와 선택한 원장 백엔드를 시작하고 서버별 URL·인증 정보를 설정합니다. |
| 2 | TA | 빌드·시작·등록한 뒤 초기 관리자 설정을 완료합니다. |
| 3 | API Gateway | 빌드·시작하고 원장 백엔드 연결을 설정합니다. |
| 4 | Issuer | 빌드·시작 후 엔티티를 등록하고 가입 증명서를 발급받습니다. |
| 5 | Verifier | 빌드·시작 후 엔티티를 등록하고 가입 증명서를 발급받습니다. |
| 6 | CA 및 Wallet | 빌드·시작하고 필요한 엔티티 등록과 설정을 완료합니다. |
| 7 | Proxy | 빌드·시작하고 Issuer 연결을 설정합니다. Proxy 지갑·DID·TA 엔티티 등록 단계는 없습니다. |
| 8 | Demo | 빌드·시작하고 통합 테스트용 서버 URL을 설정합니다. |

각 서버의 정확한 빌드 명령, 실행 Profile, DB 마이그레이션 및 설정 방법은 [서버별 설치 가이드](./OpenDID_Documentation_Hub_ko.md)를 따릅니다. 생성된 3.0.0 JAR의 상태를 확인한 뒤 다음 단계로 진행하세요. 2.0.0 JAR의 파일명만 3.0.0으로 바꿔 사용하면 안 됩니다.

Proxy 실행 후 Swagger 화면에서 API 목록을 확인할 수 있습니다.

![Proxy API 목록](./images/proxy-api-v3.jpg)

## 6. 어드민 설정

각 관리자 화면에서 최초 로그인과 엔티티 등록을 마친 뒤 아래 순서로 설정합니다. [Orchestrator 설치 가이드 6장](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md#6-어드민-설정)에 같은 화면의 예시가 있습니다.

1. **Issuer**에서 Metadata → Credential Configurations → Client Settings를 설정합니다. 공개 Metadata에 발급할 형식이 표시되는지 확인합니다.
2. 사용자 주도 Webview 발급을 사용하면 **Issuer**에서 `list.url`을 확인하고 List Provider 등록을 요청합니다. **TA**의 OID4VCI Credential Issuers에서 요청을 검토하고 `REQUESTED`를 `ACTIVE`로 승인합니다.
3. mdoc을 검증하면 **TA**의 mDoc Trusted Issuers에서 Issuer Metadata를 읽고 허용할 `docType`을 등록합니다.
4. **Verifier**에서 OID4VP Configuration → DCQL Scope → Policy 순서로 설정합니다.

Demo에는 실행 중인 서버 URL과 발급·제출 테스트 데이터를 입력합니다. API·관리 문서는 [문서 허브](./OpenDID_Documentation_Hub_ko.md)를 참고하세요. Android·iOS 클라이언트 설명은 별도로 갱신합니다.

## 7. OpenDID 테스트 가이드

1. Holder 등록을 완료하고 서버 상태와 원장 모드를 확인합니다.
2. Holder 앱 → Proxy → Issuer 경로로 OpenDID VC를 발급합니다. 제안·프로파일·발급·완료 응답과 Proxy의 비엔티티 역할을 확인합니다.
3. OID4VCI는 Issuer Metadata와 호환 지갑을 사용해 별도로 테스트합니다. Credential Offer, Pre-Authorized Code 또는 Authorization Code, Token, Proof, Credential, Status List를 확인합니다. 활성화된 경우 Holder 서명 기반 폐기 확장과 Nonce 재사용 거절도 확인합니다.
4. Verifier에 OpenDID VP와 OID4VP Presentation을 제출하고 Credential 형식과 상태 검사를 확인합니다.

결과는 [QA 계획서](./QA-PLAN-V3.0.0.0_ko.md)에 기록합니다.
