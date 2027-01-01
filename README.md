<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust Branch Security — SASE, SD-Branch Microsegmentation & Open-Source Labs Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust Branch Security

## 🌐 Top Zero Trust Branch Security, SASE & SD-Branch Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Branch Microsegmentation, SD-Branch Convergence & Self-Hosted SASE Labs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Branch Security**. These platforms reimagine the branch network by decoupling connectivity from trust—eliminating uncontrolled peer-to-peer communication, reducing lateral movement, and enforcing identity-based policies without agents, ACLs, or LAN redesign .

**Examples** include Zscaler Zero Trust Branch, Cato Networks, Palo Alto Prisma SASE, Cisco Unified Branch, Fortinet Secure SD-Branch, Versa SASE, Cloudflare Magic WAN, HPE Aruba, Juniper Mist, Silver Peak, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the SASE lab and overlay layers**, though **purpose-built global backbones and converged SD-Branch appliances remain commercial**. **OpenSASE-Lab** is the most complete open-source artifact surfaced—a fully reproducible SASE security lab implementing **SD-WAN (FlexiWAN), ZTNA (OpenZiti), IPS (Suricata), and SIEM (Wazuh)** all running locally via Docker Compose . **OpenZiti** provides the cryptographic identity and dark-by-default connectivity that branch overlays can build on. The gap versus SaaS is **purpose-built global private backbones and converged branch appliances**—Zscaler's Zero Trust Branch connects every device through the Zero Trust Exchange with zero-touch provisioning , while Cato's 75+ PoPs deliver single-pass security enforcement across every location .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Zero Trust Branch Security and SASE market is valued at **$15B–$20B+ annually** (growing at >20% CAGR as enterprises replace legacy MPLS and branch firewalls with cloud-delivered architectures). The market is **moderately fragmented**, led by large networking and cybersecurity incumbents (Cisco, Palo Alto Networks, HPE, Fortinet) alongside fast-growing cloud-native SASE challengers (Zscaler, Cato Networks, Cloudflare, Versa), with no single winner-take-all vendor.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Capabilities | Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- | --- |
| **[Cisco Unified Branch](https://www.cisco.com/)** | Consolidates routing, NGFW, switching, and APs under Meraki cloud dashboard; Auto VPN SD-WAN overlay, 802.1x, SGT tags, and Cisco Secure Access SIA. | Cisco/Meraki-centric orgs wanting an integrated branch stack (Catalyst switches in cloud mode). | From ~$150/device/yr (Enterprise) to ~$300+/device/yr (Advanced Security) | 90-day free hardware & license trial via Cisco/Meraki partners | $53.8B annual rev (Cisco) |
| **[HPE Aruba Networking SD-WAN](https://www.hpe.com/)** | Unified WLAN, LAN, and SD-WAN with dynamic policy enforcement; identity-based IDS/IPS inspecting east-west LAN and north-south WAN traffic via ClearPass & Central. | Orgs wanting role-based segmentation without static VLANs. | From ~$250/gateway/yr (Foundation tier, 1–5 yr terms) | Evaluation/PoC licenses for virtual & physical gateways via HPE partners | $30.1B annual rev (HPE) |
| **[Silver Peak Unity EdgeConnect](https://www.silverpeak.com/)** | Centralized SD-WAN segmentation with secure zones and drag-and-drop service chaining to Check Point, Fortinet, Zscaler, Palo Alto, and OPAQ. | Orgs wanting SD-WAN with centralized segmentation and flexible 3rd-party security chaining. | From ~$250/gateway/yr (EdgeConnect subscription) | Evaluation/PoC licenses for virtual & physical gateways via HPE Aruba partners | $30.1B annual rev (HPE) |
| **[Palo Alto Prisma SASE](https://www.paloaltonetworks.com/prisma/sase)** | Converged SD-WAN & SSE via Strata Cloud Manager; inspects lateral east-west branch traffic, granular microsegmentation, and non-human identity (NHI) visibility. | Enterprises wanting defense-in-depth with unified branch and cloud management. | From ~$150/user/yr (Prisma Access & SD-WAN bundles) | Up to 30-day guided PoC / Ultimate Test Drive via partners | $11.48B annual rev |
| **[Fortinet Secure SD-Branch](https://www.fortinet.com/)** | Next-gen security with 5G and SD-WAN; FortiGate 50G with SP5 ASIC, FortiGuard AI-Powered Security Services, and FortiManager centralized policy. | Orgs wanting high-performance branch security with 5G integration. | From $1,148 hardware + ~$530/yr (1-yr UTP bundle $1,678) | Virtual FortiGate-VM PoC & live sandbox demos via partners | $5.9B annual rev |
| **[Juniper Mist SD-WAN](https://www.juniper.net/)** | Mist AI-driven SD-WAN with Session Smart Routers, WAN Assurance, and bundled URL filtering + IDS/IPS to eliminate extra branch appliances. | Juniper/Mist-centric orgs wanting AI-driven ops with essential branch security. | From ~$150–$300/device/yr (Mist WAN Assurance) | 90-day Wi-Fi Assurance trial; guided SD-WAN PoC labs | $5.1B annual rev |
| **[Zscaler Zero Trust Branch (ZTB)](https://www.zscaler.com/)** | Decouples connectivity from trust via Zero Trust Exchange; every device is a "network-of-one" (/32 IoT/OT segments), zero-touch provisioning, no inbound connections. | Enterprises eliminating branch firewalls while enforcing identity-based least privilege. | From ~$100–$150/user/yr (or per-branch throughput/device) | Guided enterprise PoC via Zscaler sales/partners (no self-serve tier) | $3.8B ARR |
| **[Cloudflare Magic WAN](https://www.cloudflare.com/)** | Cloud-delivered any-to-any network via Magic WAN Connector; built-in DDoS, network firewall, SSE, and Zero Trust on Cloudflare's global network. | Teams replacing MPLS/SD-WAN with Cloudflare's global network. | From ~$200/site/mo (custom enterprise WAN + Cloudflare One) | Free tier for DNS/CDN only; enterprise PoC for Magic WAN | $2.17B annual rev |
| **[Cato Networks](https://www.catonetworks.com/)** | AI-native SASE with 75+ PoPs and tier-1 backbone; Cato Socket SD-WAN + SSE 360 (SWG, CASB, DLP, ZTNA, FWaaS) in a single-pass engine. | Orgs wanting a purpose-built global backbone with single-pass inspection. | From ~$120/user/yr (SaaS subscription by bandwidth, sites & users) | Guided PoC trial with Cato Socket & SASE Cloud via sales | $4.8B valuation ($400M+ ARR) |
| **[Versa SASE](https://versa-networks.com/)** | Universal SASE (VersaONE) with one OS, one policy engine, one data lake; Secure SD-LAN for east-west AI agent traffic and Sovereign SASE. | Orgs wanting a universal SASE platform extending to campus LAN and sovereign deployments. | From ~$100/user/yr (Unified SASE per-user & per-site) | Free 90-day SASE / Secure Access trial via Versa sales/partners | $411M valuation |

## 🔓 Open-Source GitHub Projects

- **[Tailscale](https://github.com/tailscale/tailscale)** [![GitHub stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  **Zero-config WireGuard-based mesh VPN**—provides identity-based access control, subnet routing for branch offices, and exit nodes without opening inbound firewall ports. **Best for**: teams wanting fast, identity-aware branch-to-branch and remote access overlays.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  **Open-source zero-trust networking platform**—combines WireGuard with SSO/MFA identity providers, granular access policies, and network routing for self-hosted branch and site-to-site connectivity. **Best for**: organizations wanting a self-hosted zero-trust overlay with centralized policy management.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  **Open-source SIEM/XDR**—centralized security visibility, log analysis, and alerting for branch and SASE lab environments. **Best for**: teams wanting open-source security monitoring for SASE lab or branch environments.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  **Open-source IPS/IDS engine**—inline inspection with ET Open rules and EVE JSON logging for branch edge threat detection. **Best for**: teams wanting open-source threat detection at the branch edge.

- **[OPNsense](https://github.com/opnsense/core)** [![GitHub stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers)  
  **Open-source FreeBSD-based firewall and routing platform**—supports WireGuard, IPsec, Suricata IDS/IPS, and VLAN microsegmentation for branch appliances. **Best for**: teams building custom open-source branch security gateways.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  **Open-source zero-trust networking fabric** (Apache 2.0)—cryptographic identity for every participant, "dark services" that never listen publicly, three deployment models (network, host, embedded SDK), and real-time policy revocation . **Used in OpenSASE-Lab** for ZTNA—provides mTLS everywhere and identity-based access without exposing public ports . **Best for**: teams wanting a fully self-hosted zero-trust fabric for branch or overlay connectivity—accepting that you operate the controller, routers, and identity management yourself .

- **[FlexiWAN](https://github.com/flexiwan/flexiwan)** [![GitHub stars](https://img.shields.io/github/stars/flexiwan/flexiwan?style=social&color=white)](https://github.com/flexiwan/flexiwan/stargazers)  
  **Open-source SD-WAN controller and edge**—WireGuard-based overlay networking with a self-hosted controller (free signup required). **Best for**: teams wanting open-source SD-WAN for labs or small deployments—accepting that it is not a turnkey enterprise platform.

- **[OpenSASE-Lab](https://github.com/abiolaogu/SASE-SDWAN)** [![GitHub stars](https://img.shields.io/github/stars/abiolaogu/SASE-SDWAN?style=social&color=white)](https://github.com/abiolaogu/SASE-SDWAN/stargazers)  
  **Fully reproducible SASE security lab**—implements enterprise-grade **SD-WAN, ZTNA, IPS, and SIEM** all running locally via **Docker Compose** . **Components**: **SD-WAN** (FlexiWAN—WireGuard-based overlay networking with 3 branch sites), **Security PoP** (Suricata + Unbound—IPS/IDS and secure DNS with policy enforcement), **ZTNA** (OpenZiti—Zero Trust access to private apps with no public ports), **SIEM** (Wazuh—centralized security visibility and alerting) . **Best for**: teams wanting a hands-on, reproducible SASE lab for learning or validating branch security designs—accepting that it is a lab, not a production platform .

**Frameworks for building custom systems**: For **a fully reproducible SASE lab with SD-WAN, ZTNA, IPS, and SIEM**, **OpenSASE-Lab** provides FlexiWAN, OpenZiti, Suricata, and Wazuh orchestrated via Docker Compose—accepting that it is a lab, not a production platform . For **a fully self-hosted zero-trust fabric for branch connectivity**, **OpenZiti** provides cryptographic identity for every participant and dark-by-default services—used in OpenSASE-Lab for ZTNA . For **open-source SD-WAN**, **FlexiWAN** provides a WireGuard-based overlay with a self-hosted controller. For **open-source IPS/IDS**, **Suricata** provides inline inspection with ET Open rules. **No open-source project matches Zscaler's Zero Trust Branch architecture** (every device a network-of-one, sessions brokered by the Exchange) or **Cato's purpose-built global backbone with 75+ PoPs and single-pass security**—those are commercial platform capabilities .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Zero Trust Branch is an architectural reset, not just SD-WAN plus security**: Zscaler's ZTB **decouples connectivity from trust**—devices are "networks-of-one," sessions between sites are brokered by the Zero Trust Exchange, and no traditional inbound connections exist . Traditional SASE often combines SD-WAN with cloud security but retains routing overlays, full meshes, and firewall-centric segmentation . These are architecturally different approaches.
- **OpenSASE-Lab is a lab, not a production platform**: It implements SD-WAN (FlexiWAN), ZTNA (OpenZiti), IPS (Suricata), and SIEM (Wazuh) via Docker Compose—useful for learning and validating designs . **Known limitations**: OPNsense is not Docker-native (Alpine + Suricata substitute); FlexiWAN requires a free account signup for the self-hosted controller .
- **Zscaler ZTB's "network-of-one" eliminates peer-to-peer communication**: Devices cannot directly see or communicate with each other—nothing is trusted by default . **IoT/OT devices are segmented into individual /32 segments** to eliminate Layer 2/3 lateral movement . **Zero-touch provisioning**: branch devices are powered on and automatically configured through Zscaler cloud .
- **Cato's single-pass engine eliminates traffic hairpinning**: Full-stack security policies—SWG, CASB, DLP, ZTNA, FWaaS—enforced in one pass at the PoP . **Fiskars Group removed three to four devices per site** and replaced them with a single Cato Socket—same solution everywhere from small shops to large factories .
- **Prisma SASE inspects lateral traffic within the branch**: Unlike traditional branch designs that only inspect WAN-bound traffic, Prisma SASE inspects **east-west traffic** between users, devices, and applications within the branch . **Granular microsegmentation** at the branch edge and port level isolates individual hosts .
- **Silver Peak does not provide security software itself**: It partners with **Check Point, Fortinet, Zscaler, Palo Alto Networks, and OPAQ** for security services—EdgeConnect orchestrates and chains traffic to partner services . **One box**: EdgeConnect enforces security policies end-to-end while chaining to third-party security .
- **Cisco Unified Branch Phase I is Meraki-based**: MX routers, Catalyst switches (cloud mode only), and access points managed from the Meraki dashboard; **Auto VPN** for SD-WAN overlay . **Catalyst switches must run in cloud mode**—not device mode—meaning they are managed and configured only from the Meraki dashboard .

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Branch-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Branch-Security&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Zero Trust Branch Security**! If this curated guide to Zero Trust Branch, SASE, and SD-WAN platforms helped you, please **star, fork, and share** the repository with your network.

- ☕ [Sponsor / Buy me a coffee on GitHub](https://github.com/sponsors/ishandutta2007)

---

**Made for network engineers, security architects, and platform teams evaluating Zero Trust Branch Security and SASE infrastructure.**  
Let's make branch security choices more open, architecture-aware, and honestly scoped.
