# OpenDID System Requirements — v3.0.0.0

These requirements cover the development and integration environment. Production sizing depends on traffic and deployment topology.

## Components

- Services: TA, Issuer, Verifier, API Gateway, CA, Wallet, Proxy, Demo, and Ledger Service when selected.
- Infrastructure: PostgreSQL and Hyperledger Besu, or the Ledger Service alternative supported by the server configuration.
- Orchestrator: optional local service controller. Proxy runs as a service and needs no entity wallet or DID.

## Host Requirements

| Item | Minimum / baseline | Recommended for local integration |
| --- | --- | --- |
| Operating system | Linux, macOS, or WSL2 on Windows | Linux or macOS |
| CPU | 4 cores | 8 cores or more |
| Memory | 8 GB | 16 GB or more |
| Free disk space | 20 GB | 50 GB or more |
| Java | 21 | 21 |
| Gradle | Use each repository's wrapper | Use each repository's wrapper |
| Node.js and npm | The Orchestrator environment uses Node.js 22.12.0. Besu deployment requires npm and npx. | Follow each server’s Gradle settings for its frontend build. |
| Git | 2.30 or later | Current supported version |
| Docker and Compose | The PostgreSQL script calls `docker-compose` directly. | Check the Docker engine and run `docker-compose version`. |
| Bash | The LSS and Besu configuration scripts use Bash arrays. | Run the compatibility checks below on Linux and WSL2. |

The CPU, memory, and disk figures come from the v2 integration environment. A full v3 deployment has yet to be measured. Allow extra space for local builds and concurrent services.

### Before starting Orchestrator

```bash
docker info
docker-compose version
bash --version
```

If only `docker compose version` works, the PostgreSQL script will fail to find `docker-compose`. Make a compatible `docker-compose` executable available on the Orchestrator process’s `PATH`.

When `/bin/sh` runs `dash`, invoking `sh easy-adoption-injector.sh` fails even if Bash is installed. Follow [section 5.1 of the Orchestrator guide](./OpenDID_Installation_Guide-Orchestrator-V3.0.0.0.md#51-orchestrator-source-and-server-artifacts) to run the selected ledger’s configuration script with Bash. Leave the system `/bin/sh` link unchanged.

## Network Ports

The [Orchestrator configuration](https://github.com/OmniOneID/did-orchestrator-server/blob/40d6709730126832e1aa7bccb9c4da1951a702cf/source/did-orchestrator-server/configs/application.yml) assigns 9001 to Orchestrator, 8090–8095 to TA, Issuer, Verifier, API, CA, and Wallet, 8097 to Proxy, 8098 to Ledger Service, and 8099 to Demo. PostgreSQL is configured on 5430. Check local configuration before deployment.
