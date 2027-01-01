# IntraDev | Linux infrastructure on AWS

I built a five-server environment for a fictional web development company as my Linux server administration capstone. The company needed a public website, a private quoting tool and a place for employees to share code, files and documentation.

I used one internet-facing gateway for HTTPS traffic and a separate NetBird access policy for administration. The most important design constraint was keeping the Python application behind its authentication check.

## Architecture

```mermaid
flowchart TD
    B[Web browser] -->|HTTPS| C
    D[Approved device] -->|VPN| N
    subgraph VPC[AWS VPC]
      subgraph P[Gateway · PORTAIL]
        C[Caddy]
        N[NetBird routing peer]
      end
      C -->|Public site| W[WEB01 · Nginx]
      C -->|Authorized requests| Q[WEB02 · Python]
      C -->|Access check| A
      C -->|Application traffic| F
      subgraph S[APPS01 · Docker Compose]
        A[Authentik]
        F[Forgejo]
        K[BookStack and Nextcloud]
      end
      C --> K
      F -->|Issue attachments| G[VM_S3 · Garage]
      N -.->|Policy permits SSH| R[Private host interfaces]
    end
```

Cloudflare DNS pointed the web hostnames at the gateway's Elastic IP. The dashed path represents access to the existing hosts. SSH to the gateway itself used its NetBird address.

## What I tested

| Question | Result |
| --- | --- |
| What happens if object storage goes offline? | A Forgejo issue attachment became unreadable while Garage was stopped. The same file opened again after recovery. |
| Why did the quoting tool return HTTP 502? | Nothing was listening on WEB02 port 8000. I enabled a systemd service, verified HTTP 200 locally and reopened the dashboard through Caddy. |
| Could an administrator reach every server through the VPN? | An authorized test profile reached all five hosts through SSH. I checked the hostname, login identity and sudo access on each one. |
| Could the gateway detect failed web logins? | The Fail2ban filter matched a real HTTP 401. I tested firewall actions separately with simulated addresses. |

## Explore the project

- [Network design and access boundaries](docs/network.md) covers the five host roles, permitted traffic and remaining risks.
- [Validation and incident notes](docs/validation.md) explain how I isolated the storage and web failures.
- [Administrator runbook](docs/operations.md) covers startup checks, access changes and recovery.
- [Employee onboarding](docs/onboarding.md) walks through the first login, file sharing and Git workflow.
- [Configuration excerpts](examples/README.md) show the proxy, web server and object storage settings.

## Scope

I configured the AWS infrastructure, Linux services, identity integrations and access policies. The course supplied the website and Python application. This repository documents my integration work using example hostnames and reconstructed configuration excerpts. It excludes application source, credentials and deployment data.

The lab used a single gateway and a single storage node. My next steps would be to automate the network build, verify the developer access matrix and rehearse a restore on separate infrastructure.
