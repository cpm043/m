# Manufacturing Network & Cybersecurity Design

![Project type](https://img.shields.io/badge/Project-Network%20Design-2563eb) ![Focus](https://img.shields.io/badge/Focus-Cybersecurity-334155) ![Status](https://img.shields.io/badge/Status-Conceptual%20Design-orange)

A conceptual enterprise network design for a manufacturing company operating an office and a factory. The project explores secure connectivity, IT/OT segmentation, infrastructure planning and risk-based security controls.

## Project overview

The office supports 30–40 workers and the factory supports 25–75 workers. The proposed architecture connects employee workstations, production machinery, local servers and IP surveillance cameras through a centralized network, with cloud-hosted email and website services.

### Objectives

- Separate office, production and surveillance traffic using VLANs.
- Protect engineering designs, financial records and machinery control systems.
- Identify cybersecurity risks and map recommended controls to NIST CSF 2.0 and the ACSC Essential Eight.
- Plan for reliable operations, recovery and future expansion.

## Network architecture

![Original manufacturing network topology](assets/network-topology.png)

*Original conceptual topology. Additional server and personal-device VLANs, monitoring and resilience controls are proposed extensions, not shown in this diagram.*

| VLAN | Network | Subnet | Design status |
|---|---|---|---|
| 10 | Office | `192.168.10.0/24` | Baseline |
| 20 | Factory | `192.168.20.0/24` | Baseline |
| 30 | Surveillance | `192.168.30.0/24` | Baseline |
| 40 | Servers | `192.168.40.0/24` | Proposed extension |
| 50 | Personal devices | `192.168.50.0/24` | Proposed extension |

## Security strategy

The qualitative risk assessment identifies unauthorized machinery access, ransomware and engineering data theft as the highest-scoring risks (20/25 each). Recommended mitigations include firewall-enforced segmentation, role-based access control, MFA, vendor-approved patching, isolated backups, encryption and network monitoring.

## Documentation

| Document | Description |
|---|---|
| [Project requirements](docs/project-requirements.md) | Scope, assumptions and proposed technology stack |
| [Network architecture](docs/network-architecture.md) | Topology, addressing and design rationale |
| [Security risk assessment](docs/security-risk-assessment.md) | Risk register and recommended controls |
| [Cloud and architecture options](docs/cloud-and-architecture.md) | Hosting decisions and proposed alternatives |
| [Validation plan](docs/validation-plan.md) | Planned security and connectivity checks |

## Project status and next steps

This repository documents a design, not a deployed or tested network. No simulation files, device configurations or test results were supplied. Future work includes building a network simulation, validating firewall policies, testing backup restoration and documenting incident response procedures.

## Skills demonstrated through design documentation

Network topology planning · IPv4 subnetting · VLAN segmentation · IT/OT security · Risk assessment · Defense in depth · Cloud and on-premises architecture
