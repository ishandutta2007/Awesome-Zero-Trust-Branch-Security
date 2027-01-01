# Awesome-Zero-Trust-Branch-Security

## Top Zero Trust Branch Security Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Branch Microsegmentation, SD-Branch Convergence & Self-Hosted SASE Labs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Branch Security**. These platforms reimagine the branch network by decoupling connectivity from trust—eliminating uncontrolled peer-to-peer communication, reducing lateral movement, and enforcing identity-based policies without agents, ACLs, or LAN redesign .

**Examples** include Zscaler Zero Trust Branch, Cato Networks, Palo Alto Prisma SASE, Cisco Unified Branch, Fortinet Secure SD-Branch, Versa SASE, Cloudflare Magic WAN, HPE Aruba, Juniper Mist, Silver Peak, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the SASE lab and overlay layers**, though **purpose-built global backbones and converged SD-Branch appliances remain commercial**. **OpenSASE-Lab** is the most complete open-source artifact surfaced—a fully reproducible SASE security lab implementing **SD-WAN (FlexiWAN), ZTNA (OpenZiti), IPS (Suricata), and SIEM (Wazuh)** all running locally via Docker Compose . **OpenZiti** provides the cryptographic identity and dark-by-default connectivity that branch overlays can build on. The gap versus SaaS is **purpose-built global private backbones and converged branch appliances**—Zscaler's Zero Trust Branch connects every device through the Zero Trust Exchange with zero-touch provisioning , while Cato's 75+ PoPs deliver single-pass security enforcement across every location .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Zscaler Zero Trust Branch (ZTB)](https://www.zscaler.com/)**  
  **Architectural reset that decouples connectivity from trust**—instead of extending the corporate network to the branch, it connects users, devices, and apps through the **Zero Trust Exchange** . **Every device is a "network-of-one"**: devices cannot directly see or communicate with each other—nothing is trusted by default . **Sessions between sites are authenticated and brokered** by the Exchange—eliminating uncontrolled peer-to-peer communication and dramatically reducing lateral movement . **No traditional inbound connections**—minimizes external attack surface . **Automatic discovery and fingerprinting** of devices (end-user, servers, IoT/OT)—enforces policies based on identity and behavior, not spoofable MAC addresses or static IPs . **Zero-touch provisioning**: branch devices are powered on and automatically configured through Zscaler cloud . **Flexible deployment modes**: gateway mode (NAT, DHCP, VLAN support, load balancing) for small branches; one-arm mode for seamless integration with existing infrastructure . **IoT/OT microsegmentation**: built-in AppConnector provides secure clientless access (SSH, RDP, VNC); IoT/OT devices segmented into individual **/32 segments** to eliminate Layer 2/3 lateral movement . **Best for**: enterprises wanting to eliminate branch firewalls and point products while enforcing identity-based least privilege everywhere—accepting that it requires Zscaler's Zero Trust Exchange as the broker .

- **[Cato Networks](https://www.catonetworks.com/)**  
  **AI-native SASE with modular adoption and a purpose-built global backbone**—**75+ PoPs** connected by multiple tier-1 carriers with **no hyperscaler dependency** . **Cato Socket**: edge SD-WAN device that extends the SASE Cloud to locations—prioritized and resilient connectivity over multiple last-mile links; automatically links to the nearest PoP . **Cato SSE 360**: converges **SWG, CASB, DLP, ZTNA, and FWaaS** with Advanced Threat Protection—enforces granular corporate access policies on all applications on-premises and in the cloud . **Single-pass engine**: full-stack security policies enforced in one pass—no traffic hairpinning . **Zero-touch deployment**: branch locations connected by installing a simple Socket appliance . **Real-world result**: Fiskars Group removed **three to four different devices on a site** and replaced them with a single Cato box—same solution everywhere from small shops to large factories . **Best for**: organizations wanting a purpose-built global backbone with single-pass inspection and modular adoption—accepting that "modular" is a positioning claim, not a guarantee of zero integration effort .

- **[Palo Alto Prisma SASE](https://www.paloaltonetworks.com/prisma/sase)**  
  **Converged SD-WAN and security with a single pane of glass**—**Strata Cloud Manager** provides unified visibility and control across branch SD-WAN, SSE, and datacenter NGFW infrastructure . **Secure SD-Branch**: integrates Wi-Fi, LAN, SD-WAN, and SSE under one management platform—**inspects lateral traffic** within the branch, not just WAN-bound traffic . **Granular microsegmentation** at the branch edge and port level—isolates individual hosts to prevent lateral threat movement . **Non-human identities (NHIs)**: treats IoT sensors and AI agents as first-class citizens—visibility and least-privilege access at the branch access layer . **Continuous inspection**: threat prevention, DNS Security, and URL Filtering applied to all permitted traffic regardless of user location . **Best for**: enterprises wanting defense-in-depth with unified branch and cloud management—accepting that full value requires the Palo Alto ecosystem .

- **[Cisco Unified Branch](https://www.cisco.com/)**  
  **Integrated full-stack branch solution**—consolidates routing, next-generation firewall, switching, and access points under a **single Meraki cloud dashboard** . **Phase I design**: Meraki-based—MX routers, Catalyst switches (cloud mode), and access points managed from the dashboard; **Auto VPN** for the SD-WAN overlay . **Security as a core component**: next-gen firewall, identity services (802.1x with RADIUS and MAB), and **zero trust segmentation** (SGT tags propagated across Auto VPN) . **Cisco Secure Access SIA**: internet-bound traffic tunnels through Cisco Secure Access for secure internet access . **Best for**: Cisco/Meraki-centric organizations wanting a validated, integrated branch stack—accepting that Phase I is Meraki-based and Catalyst switches must run in cloud mode .

- **[Fortinet Secure SD-Branch](https://www.fortinet.com/)**  
  **Next-generation security integrated with 5G and SD-WAN**—**FortiGate 50G** delivers **more than double the threat protection** of the industry average, **4× firewall throughput**, and **nearly 7× IPSec VPN throughput** . **SP5 ASIC** and **FortiGuard AI-Powered Security Services** enable real-time threat detection and prevention . **FortiManager** unifies policy enforcement, centralized visibility, and seamless scalability across branch locations . **Best for**: organizations wanting high-performance branch security with 5G integration—accepting that Fortinet's strength is security-first, not networking-first .

- **[Versa SASE](https://versa-networks.com/)**  
  **Universal SASE with one OS, one policy engine, one data lake**—**VersaONE** unifies Unified SASE, Secure SD-WAN, SSE, and Secure SD-LAN with built-in AI for operations . **Secure SD-LAN**: brings Zero Trust inside the branch and campus, including **east-west traffic between AI agents** . **Sovereign SASE**: keeps traffic, policy, logs, and admin access in-region under local control and local law—can run as cloud service, in your data center, or as operator-owned deployment . **Best for**: organizations wanting a universal SASE platform that extends to campus LAN and supports sovereign deployments—accepting that Versa's fabric approach requires SD-WAN expertise .

- **[Cloudflare Magic WAN](https://www.cloudflare.com/)**  
  **Cloud-delivered enterprise network for any-to-any connectivity**—connects branches, retail locations, and data centers through Cloudflare's global network . **Magic WAN Connector**: physical or virtual appliance that connects and routes traffic to Cloudflare's network—applies Cloudflare One security policies and delivers traffic to other sites, internet, and cloud apps . **Built-in security**: cloud-native DDoS protection, network firewall, SSE, and Zero Trust—all deeply integrated and delivered as a service . **Zero-touch configuration**: inbound traffic provisioned in minutes . **Cost reduction**: minimizes branch footprint and migrates network functions to the cloud—reduces dependence on expensive MPLS or SD-WAN deployments . **Best for**: teams wanting to replace MPLS/SD-WAN with Cloudflare's global network—accepting that Magic WAN is connectivity-first, with security as an integrated layer .

- **[HPE Aruba Networking SD-WAN](https://www.hpe.com/)**  
  **Unified WLAN, LAN, and SD-WAN with dynamic policy enforcement**—applies fine-grained security policies dynamically at device onboarding based on user, device, app, and location context—not preconfigured static VLANs . **Identity-based IDS/IPS**: inspects **LAN (east-west) traffic** and **SD-WAN (north-south) traffic** with signature and pattern-based inspection—embedded in-store network security . **ClearPass Policy Manager**: unifies policy management across the branch—consistent network policies at every location . **HPE Aruba Networking Central**: unified interface for SD-WAN, WLAN, and LAN—reduces IT operations effort end-to-end . **Best for**: organizations wanting role-based segmentation without static VLANs—accepting that full policy orchestration requires ClearPass .

- **[Juniper Mist SD-WAN](https://www.juniper.net/)**  
  **Fully Mist-ified SD-WAN with branch security add-on**—**URL filtering and IDS/IPS** functionality in a bundle—eliminates additional security appliances at the branch . **Juniper's estimate**: for **~80% of SD-WAN customers**, IDS/IPS and URL filtering are **more than enough** to get the job done—without leaving the Mist ecosystem . **Best for**: Juniper/Mist-centric organizations wanting AI-driven operations with essential branch security—accepting that advanced security features may require additional Juniper portfolio components .

- **[Silver Peak Unity EdgeConnect](https://www.silverpeak.com/)**  
  **SD-WAN with centralized segmentation and service chaining**—centrally define and orchestrate security policies; create **secure zones** across any segment of users, application groups, and virtual overlays; push security configurations to sites . **Branch office segmentation**: different user groups are fully segmented from each other and cannot talk—segmentation maintained to the data center . **Service chaining**: drag-and-drop interface to chain application traffic to third-party security services—partners include **Check Point, Fortinet, Zscaler, Palo Alto Networks, and OPAQ** . **One box**: EdgeConnect enforces security policies end-to-end while chaining to partner security services . **Best for**: organizations wanting SD-WAN with centralized segmentation and flexible security service chaining—accepting that Silver Peak does not provide the security software itself .

## Open-Source GitHub Projects

- **[OpenSASE-Lab](https://github.com/abiolaogu/SASE-SDWAN)**  
  **Fully reproducible SASE security lab**—implements enterprise-grade **SD-WAN, ZTNA, IPS, and SIEM** all running locally via **Docker Compose** . **Components**: **SD-WAN** (FlexiWAN—WireGuard-based overlay networking with 3 branch sites), **Security PoP** (Suricata + Unbound—IPS/IDS and secure DNS with policy enforcement), **ZTNA** (OpenZiti—Zero Trust access to private apps with no public ports), **SIEM** (Wazuh—centralized security visibility and alerting) . **Architecture**: Security PoP (Hub) with FlexiWAN Controller, OpenZiti Controller, Suricata IPS, and Wazuh Manager; Branch A/B/C connected via WireGuard + Ziti Fabric . **Zero Trust (OpenZiti)**: **mTLS everywhere**, identity-based access tied to enrolled identities, posture checks for device health . **IPS/IDS (Suricata)**: inline IPS mode with ET Open rules, custom lab rules, EVE JSON logging to Wazuh, automatic rule updates . **Smoke tests**: SD-WAN overlay ping between sites . **Known limitations**: OPNsense not Docker-native (Alpine + Suricata substitute); FlexiWAN requires free account signup for self-hosted controller . **Best for**: teams wanting a hands-on, reproducible SASE lab for learning or validating branch security designs—accepting that it is a lab, not a production platform .

- **[OpenZiti](https://github.com/openziti/ziti)**  
  **Open-source zero-trust networking fabric** (Apache 2.0)—cryptographic identity for every participant, "dark services" that never listen publicly, three deployment models (network, host, embedded SDK), and real-time policy revocation . **Used in OpenSASE-Lab** for ZTNA—provides mTLS everywhere and identity-based access without exposing public ports . **Best for**: teams wanting a fully self-hosted zero-trust fabric for branch or overlay connectivity—accepting that you operate the controller, routers, and identity management yourself .

### Additional Strong Open-Source Options

- **FlexiWAN** — Open-source SD-WAN controller and edge—WireGuard-based overlay networking with a self-hosted controller (free signup required). **Best for**: teams wanting open-source SD-WAN for labs or small deployments—accepting that it is not a turnkey enterprise platform.
- **Suricata** — Open-source IPS/IDS engine—inline inspection with ET Open rules and EVE JSON logging. **Best for**: teams wanting open-source threat detection at the branch edge.
- **Wazuh** — Open-source SIEM/XDR—centralized security visibility and alerting. **Best for**: teams wanting open-source security monitoring for SASE lab or branch environments.

**Frameworks for building custom systems**: For **a fully reproducible SASE lab with SD-WAN, ZTNA, IPS, and SIEM**, **OpenSASE-Lab** provides FlexiWAN, OpenZiti, Suricata, and Wazuh orchestrated via Docker Compose—accepting that it is a lab, not a production platform . For **a fully self-hosted zero-trust fabric for branch connectivity**, **OpenZiti** provides cryptographic identity for every participant and dark-by-default services—used in OpenSASE-Lab for ZTNA . For **open-source SD-WAN**, **FlexiWAN** provides a WireGuard-based overlay with a self-hosted controller. For **open-source IPS/IDS**, **Suricata** provides inline inspection with ET Open rules. **No open-source project matches Zscaler's Zero Trust Branch architecture** (every device a network-of-one, sessions brokered by the Exchange) or **Cato's purpose-built global backbone with 75+ PoPs and single-pass security**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Zero Trust Branch is an architectural reset, not just SD-WAN plus security**: Zscaler's ZTB **decouples connectivity from trust**—devices are "networks-of-one," sessions between sites are brokered by the Zero Trust Exchange, and no traditional inbound connections exist . Traditional SASE often combines SD-WAN with cloud security but retains routing overlays, full meshes, and firewall-centric segmentation . These are architecturally different approaches.
- **OpenSASE-Lab is a lab, not a production platform**: It implements SD-WAN (FlexiWAN), ZTNA (OpenZiti), IPS (Suricata), and SIEM (Wazuh) via Docker Compose—useful for learning and validating designs . **Known limitations**: OPNsense is not Docker-native (Alpine + Suricata substitute); FlexiWAN requires a free account signup for the self-hosted controller .
- **Zscaler ZTB's "network-of-one" eliminates peer-to-peer communication**: Devices cannot directly see or communicate with each other—nothing is trusted by default . **IoT/OT devices are segmented into individual /32 segments** to eliminate Layer 2/3 lateral movement . **Zero-touch provisioning**: branch devices are powered on and automatically configured through Zscaler cloud .
- **Cato's single-pass engine eliminates traffic hairpinning**: Full-stack security policies—SWG, CASB, DLP, ZTNA, FWaaS—enforced in one pass at the PoP . **Fiskars Group removed three to four devices per site** and replaced them with a single Cato Socket—same solution everywhere from small shops to large factories .
- **Prisma SASE inspects lateral traffic within the branch**: Unlike traditional branch designs that only inspect WAN-bound traffic, Prisma SASE inspects **east-west traffic** between users, devices, and applications within the branch . **Granular microsegmentation** at the branch edge and port level isolates individual hosts .
- **Silver Peak does not provide security software itself**: It partners with **Check Point, Fortinet, Zscaler, Palo Alto Networks, and OPAQ** for security services—EdgeConnect orchestrates and chains traffic to partner services . **One box**: EdgeConnect enforces security policies end-to-end while chaining to third-party security .
- **Cisco Unified Branch Phase I is Meraki-based**: MX routers, Catalyst switches (cloud mode only), and access points managed from the Meraki dashboard; **Auto VPN** for SD-WAN overlay . **Catalyst switches must run in cloud mode**—not device mode—meaning they are managed and configured only from the Meraki dashboard .

---

**Made for network engineers, security architects, and platform teams evaluating Zero Trust Branch Security and SASE infrastructure.**  
Let's make branch security choices more open, architecture-aware, and honestly scoped.
