# OpenDID 시스템 요구사항 — v3.0.0.0

아래 사양은 개발·통합 테스트 환경 기준입니다. 운영 환경의 자원은 트래픽과 배포 구조에 맞춰 별도로 산정해야 합니다.

## 구성 요소

- 서비스: TA, Issuer, Verifier, API Gateway, CA, Wallet, Proxy, Demo, 선택적으로 Ledger Service.
- 인프라: PostgreSQL과 Hyperledger Besu 또는 서버 설정에서 지원하는 Ledger Service 대안.
- Orchestrator: 로컬 서비스 관리에 사용합니다. Proxy는 서비스이며 엔티티 지갑·DID가 필요하지 않습니다.

## 호스트 요구사항

| 항목 | 최소·기준 | 로컬 통합 테스트 권장 |
| --- | --- | --- |
| 운영체제 | Linux, macOS 또는 Windows의 WSL2 | Linux 또는 macOS |
| CPU | 4코어 | 8코어 이상 |
| 메모리 | 8GB | 16GB 이상 |
| 여유 디스크 | 20GB | 50GB 이상 |
| Java | 21 | 21 |
| Gradle | 각 저장소의 wrapper 사용 | 각 저장소의 wrapper 사용 |
| Node.js 및 npm | Orchestrator 환경은 Node.js 22.12.0 기준입니다. Besu 배포에는 npm과 npx가 필요합니다. | 각 서버의 프런트엔드 빌드는 해당 Gradle 설정을 따릅니다. |
| Git | 2.30 이상 | 지원되는 최신 버전 |
| Docker 및 Compose | 제공된 PostgreSQL 스크립트는 `docker-compose` 명령을 직접 호출합니다. | Docker 엔진과 `docker-compose version` 실행을 확인합니다. |
| Bash | LSS와 Besu 설정 생성 스크립트는 Bash 배열을 사용합니다. | Linux·WSL2에서는 아래 호환성 점검을 먼저 진행합니다. |

CPU·메모리·디스크 수치는 V2 통합 환경 기준을 이어받은 것으로, 전체 V3 배포에서 성능 검증된 수치는 아닙니다. 로컬 JAR 빌드와 동시 실행에 필요한 여유 자원을 확보하세요.

### Orchestrator 실행 전 점검

```bash
docker info
docker-compose version
bash --version
```

`docker compose version`만 동작하면 PostgreSQL 시작 스크립트에서 `docker-compose`를 찾지 못합니다. Orchestrator 프로세스의 `PATH`에서 `docker-compose`를 실행할 수 있도록 Compose 호환 명령을 준비하세요.

`/bin/sh`가 `dash`인 환경에서는 Bash가 설치되어 있어도 `sh easy-adoption-injector.sh`가 실패합니다. [Orchestrator 설치 가이드 5.1절](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0_ko.md#51-orchestrator-소스와-서버-아티팩트)에 따라 선택한 원장의 설정 생성 스크립트를 Bash로 호출하세요. 시스템의 `/bin/sh` 링크는 그대로 둡니다.

## 네트워크 포트

[Orchestrator 설정](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/source/did-orchestrator-server/configs/application.yml)은 Orchestrator 9001, TA·Issuer·Verifier·API·CA·Wallet 8090–8095, Proxy 8097, Ledger Service 8098, Demo 8099, PostgreSQL 5430을 사용합니다. 배포 전 실제 배포 환경의 설정을 확인하세요.
