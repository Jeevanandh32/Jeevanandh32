<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Jeevanandh Ravi: Network Engineer, cloud networking and automation. Featured projects: CloudBridge (36.4 s failover with Route 53 down), FabricPilot (canary, health gate, rollback), TradeHunt (18 of 18 blind diagnoses), EdgeLock (zero-trust access, QUIC outage cut from 176 s to 25 s)">
</p>

<p align="center">
  <a href="https://jeevanandh32.github.io"><b>🌐 Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/jeevanandhravi/"><b>💼 LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://jeevanandh32.github.io/#edgelock"><b>▶ EdgeLock demo</b></a> &nbsp;·&nbsp;
  <a href="https://jeevanandh32.github.io/cloudbridge-demo.html"><b>▶ CloudBridge demo</b></a> &nbsp;·&nbsp;
  <a href="https://jeevanandh32.github.io/tradehunt-demo.html"><b>▶ TradeHunt demo</b></a>
</p>

**Most labs stop once the config works. Mine start there.** I break the network the way production breaks, measure what users actually see, and build the fix. Every number below is measured, not estimated.

<p align="center"><img src="assets/sections/how-i-work.svg" width="100%" alt="How I work: build everything as code; break it with real failures (14 in EdgeLock, 6 in TradeHunt); measure what users feel (0.5 s probes, 304 of 304 DNS lookups); fix it with a tool (QUIC outage 176 s to 25 s); guard against mistakes (bad Access policy flagged within 2 s)"></p>

### 🐛 Five debugging stories I'd love to walk you through

<sub>Click one for the short version. Each is measured in my own lab.</sub>

<details>
<summary><b>The 502 that lied:</b> a crashed tunnel blamed the app &nbsp;<code>EdgeLock</code></summary>

A clean stop unregisters the connector, so Cloudflare answers **530 / error 1033**: no connector. A crash leaves dead connections that the edge keeps sending requests into until they time out, so users see **502**, which normally means "the app is down". The error code points at the wrong layer for seconds to about a minute, so I check the connector log before trusting a 502. [Failure analysis →](https://github.com/Jeevanandh32/EdgeLock/blob/main/docs/failure-analysis.md)
</details>

<details>
<summary><b>176 s → 25 s:</b> beating QUIC's slow fallback with my own watchdog &nbsp;<code>EdgeLock</code></summary>

When a firewall silently drops UDP, cloudflared only falls back to HTTP/2 after repeated QUIC dial failures, spaced out by exponential backoff: **176 s** of outage. My watchdog acts on a diagnosis instead: it sends a real QUIC packet and opens a TCP connection to the edge. UDP ✗ + TCP ✓ means QUIC is blocked, so it pins HTTP/2. Users were back in **25.2 s**, it switched back to QUIC on its own, and it raised 0 false alarms during a full network outage. [EdgeLock →](https://github.com/Jeevanandh32/EdgeLock)
</details>

<details>
<summary><b>Every health check green, EVPN still broken</b> between Cisco and Juniper &nbsp;<code>FabricPilot</code></summary>

The BGP and VXLAN health checks all passed, but NX-OS was silently dropping the EVPN routes Junos advertised because of an **Ethernet Tag mismatch**. I traced it across both vendors and fixed it in the Junos template, so every future render is correct. [FabricPilot →](https://github.com/Jeevanandh32/FabricPilot)
</details>

<details>
<summary><b>Free IPs, but no room for pods:</b> how /28 fragmentation stalled EKS &nbsp;<code>CloudBridge</code></summary>

Pods were getting addresses in **/28 blocks**. The subnet still had free IPs, but no free contiguous /28, so new nodes couldn't get pod addresses and the rollout stalled. Watching free IPs would have missed it; free /28 blocks is the number that matters. Custom networking took pods from **18 to 204**. [CloudBridge →](https://github.com/Jeevanandh32/CloudBridge)
</details>

<details>
<summary><b>The millisecond the average hides:</b> 2.3× bursts in a real Nasdaq feed &nbsp;<code>TradeHunt</code></summary>

On the real Nasdaq open at full speed, the busiest **1 ms** ran at 47,000 packets/s per feed: **2.3×** the busiest second. Per-second averages hide that burst, so a consumer that keeps up with the busiest second still needs about **1 MB of socket buffer** to avoid drops. My capture analyzer, feedscope, measures it from any MoldUDP64 capture. [TradeHunt →](https://github.com/Jeevanandh32/TradeHunt)
</details>

<p align="center">
  <img src="assets/career-traceroute.svg" width="100%" alt="traceroute of my career: 1 northeastern.edu, MS Telecom Networks and TA; 2 global-partners.wan, 890+ retail sites, 300+ incidents, 88% same-day; 3 cloudbridge.aws-azure, 4 IPsec/eBGP tunnels, 36.4 s DNS failover with Route 53 down; 4 fabricpilot.evpn, canary rollout and auto-rollback, 54 tests; 5 tradehunt.multicast, 18/18 blind diagnoses; 6 edgelock.zero-trust, no VPN and no open ports, 0 of 14 fail-open, QUIC outage 176 s to 25 s; 7 your team: network, network security and cloud engineer roles">
</p>

## 🚀 Projects

<table>
  <tr>
    <td width="50%"><a href="https://github.com/Jeevanandh32/CloudBridge"><img src="assets/cards/cloudbridge.svg" width="100%" alt="CloudBridge: multi-cloud hub-and-spoke on AWS and Azure; 36.4 s failover with Route 53 unreachable"></a></td>
    <td width="50%"><a href="https://github.com/Jeevanandh32/FabricPilot"><img src="assets/cards/fabricpilot.svg" width="100%" alt="FabricPilot: Cisco and Juniper EVPN-VXLAN automation; 54 tests; canary, health gate, auto-rollback"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Jeevanandh32/TradeHunt"><img src="assets/cards/tradehunt.svg" width="100%" alt="TradeHunt: A/B multicast feeds on Arista with real Nasdaq data, plus feedscope, a capture analyzer; 18 of 18 blind diagnoses correct; capture loss count within 0.05% of the feed handler"></a></td>
    <td width="50%"><a href="https://github.com/Jeevanandh32/EdgeLock"><img src="assets/cards/edgelock.svg" width="100%" alt="EdgeLock: VPN-free zero-trust access with Cloudflare Tunnel and Access; QUIC-block outage cut from 176 s to 25 s by my watchdog; 0 of 14 fault injections failed open"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Jeevanandh32/sophos-firewall-site-to-site-vpn-lab"><img src="assets/cards/sophos.svg" width="100%" alt="Sophos site-to-site VPN lab on AWS; 14 of 14 validation tests passed"></a></td>
    <td width="50%"><a href="https://github.com/Jeevanandh32/ProbePulse"><img src="assets/cards/probepulse.svg" width="100%" alt="ProbePulse: container network observability; 36.95 s median alert detection, 351 ms recovery"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Jeevanandh32/Multi-Location-Network-Design-and-Implementation-using-Cisco-Packet-Tracer"><img src="assets/cards/multisite.svg" width="100%" alt="HA multi-site network: 5 sites, 8 routers, 11 switches; OSPF, EIGRP, GRE, HSRP"></a></td>
    <td width="50%"><a href="https://github.com/Jeevanandh32/Advanced-Network-Configuration-Troubleshooting"><img src="assets/cards/mpls.svg" width="100%" alt="Multi-AS BGP and MPLS L3VPN lab: AS 100 core, AS 65001 and 65002 customers"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/Jeevanandh32/Adhoc-Network-Infrastructure-using-Linux"><img src="assets/cards/linux.svg" width="100%" alt="Linux network infrastructure: BIND9 DNS, strongSwan IPsec, automated backups"></a></td>
    <td width="50%"><a href="https://github.com/Jeevanandh32/AWS-S3-Connectivity-Tester"><img src="assets/cards/awss3.svg" width="100%" alt="AWS S3 diagnostic automation with Python and boto3, JSON report"></a></td>
  </tr>
</table>

<p align="center">▶ Demos: <a href="https://jeevanandh32.github.io/#edgelock"><b>EdgeLock</b></a> · <a href="https://jeevanandh32.github.io/cloudbridge-demo.html"><b>CloudBridge</b></a> · <a href="https://github.com/Jeevanandh32/FabricPilot/blob/main/docs/fabricpilot-short.mp4"><b>FabricPilot</b></a> · <a href="https://jeevanandh32.github.io/tradehunt-demo.html"><b>TradeHunt</b></a> · <a href="https://github.com/Jeevanandh32/sophos-firewall-site-to-site-vpn-lab/blob/main/docs/sophos-s2s-vpn-demo.mp4"><b>Sophos VPN</b></a></p>

<details>
<summary><b>📖 Featured project details: CloudBridge, FabricPilot, TradeHunt, EdgeLock</b></summary>

### [CloudBridge: Multi-Cloud Hub-and-Spoke Network on AWS + Azure](https://github.com/Jeevanandh32/CloudBridge)

[![CloudBridge](https://github.com/Jeevanandh32/CloudBridge/raw/main/docs/cover.png)](https://jeevanandh32.github.io/cloudbridge-demo.html)

An active-passive network across AWS and Azure, built in Terraform:
- **AWS:** a Transit Gateway hub with inspection firewalls.
- **Azure:** a hub VNet with a firewall VM and a peered AKS spoke.
- **Between them:** a 4-tunnel active-active IPsec/eBGP VPN with ECMP.
- **DNS:** served by both Route 53 and Azure DNS/Traffic Manager.

Six controlled failure tests, each measured ([results](https://github.com/Jeevanandh32/CloudBridge#results)):

- **DNS:** with every Route 53 name server unreachable, Azure DNS answered 304 of 304 lookups and users failed over in 36.4 s.
- **Region loss:** with the app and all four tunnels cut, users reached Azure in 41.7 s (102 s in the earlier single-provider build).
- **BGP:** a configuration break on one tunnel dropped no packets across 16 test flows. A VPN gateway instance reset paused 38% of flows for 22–31 s, with no full outage.
- **Failures that look healthy, found and fixed:**
  - a missing Transit Gateway route that blackholed traffic;
  - /28 fragmentation that stalled an EKS rollout (custom networking then took pods from 18 to 204);
  - an AKS inbound path dropped by the node security group.
- **MindBridge AI:** a read-only Python tool I built that checks Terraform plans before apply and warned 9–14 minutes before an injected packet-loss ramp crossed 5 %, with no false alarms.
- `Terraform` `AWS Transit Gateway` `Site-to-Site VPN` `Azure VPN Gateway` `IPsec/IKEv2` `BGP/ECMP` `EKS` `AKS/Cilium` `Route 53` `Azure DNS` `Traffic Manager` `nftables` `Python`

▶️ [Watch the 2-minute demo](https://jeevanandh32.github.io/cloudbridge-demo.html)

### [FabricPilot: Multivendor EVPN-VXLAN Fabric Automation](https://github.com/Jeevanandh32/FabricPilot)

[![FabricPilot demo](https://github.com/Jeevanandh32/FabricPilot/raw/main/docs/demo-poster.png)](https://github.com/Jeevanandh32/FabricPilot/blob/main/docs/fabricpilot-short.mp4)

One source of truth (NetBox/YAML) drives Cisco NX-OS and Juniper Junos configs. Every change goes through a pipeline: **validate → render → plan → canary/batch rollout → health gate → verify → email report**.

- Canary-to-batch deployments with BGP/VXLAN health checks and automatic rollback (Junos `commit confirmed`, NX-OS checkpoints)
- Exercised on Nexus 9000v and vJunos-switch images in a containerlab fabric on Google Cloud; 54 local tests cover validation, rendering, rollout logic, and driver parsing
- Resolved documented Cisco/Juniper EVPN interoperability and CLI-handling issues; recorded cross-vendor Layer 2 and Layer 3 connectivity checks
- Ansible check mode reported no proposed changes on three Cisco switches; the README records matching configs after a NetBox inventory round trip
- [Validation scope](https://github.com/Jeevanandh32/FabricPilot#validation-scope): separate evidence for a six-device control-plane check, a 9/16 host ping matrix, and a later halted canary run
- `Python` `Jinja2` `Netmiko` `Ansible` `NetBox` `containerlab` `Google Cloud` `BGP EVPN` `VXLAN`

▶️ [Watch the 2-minute demo](https://github.com/Jeevanandh32/FabricPilot/blob/main/docs/fabricpilot-short.mp4)

### [TradeHunt: Market-Data Feed Troubleshooting on Redundant Multicast](https://github.com/Jeevanandh32/TradeHunt)

[![TradeHunt](https://github.com/Jeevanandh32/TradeHunt/raw/main/docs/cover.png)](https://jeevanandh32.github.io/tradehunt-demo.html)

Rebuilds how exchanges deliver market data:
- **Feeds:** redundant A/B multicast feeds over four Arista cEOS switches.
- **Data:** real Nasdaq TotalView-ITCH data, replayed at 1/10 speed.
- **Incidents:** each failure is diagnosed the way a market-data support engineer would.

Six injected incidents, a silent-feed alert in 6.1–7.0 s, and a diagnostic tool that was correct in 18 of 18 blind runs ([results](https://github.com/Jeevanandh32/TradeHunt/blob/main/RESULTS.md)).

**feedscope**, a feed-quality and microburst analyzer for any MoldUDP64 packet capture:
- **Microbursts:** on the real Nasdaq open at full speed, the busiest 1 ms ran at 47,000 packets/s per feed, 2.3× the busiest second. A consumer that keeps up with the busiest second still needs about 1 MB of buffer per socket.
- **Accuracy:** found injected loss exactly, even with packets reordered. On a real lab capture, its feed A loss count matched the feed handler's own count within 0.05%.

- `Arista EOS` `PIM-SSM` `IGMPv3` `OSPF` `MoldUDP64` `Python` `Prometheus` `Grafana` `tcpdump`

▶️ [Watch the 2-minute demo](https://jeevanandh32.github.io/tradehunt-demo.html)

### [EdgeLock: Zero-Trust Remote Access, Broken on Purpose](https://github.com/Jeevanandh32/EdgeLock)

[![EdgeLock](assets/edgelock.png)](https://jeevanandh32.github.io/#edgelock)

An internal app published through **Cloudflare Tunnel** with no VPN and no open inbound ports, behind **Cloudflare Access** with per-path identity policies. I broke it 14 times with a probe every 0.5 s, then built two tools for the gaps ([failure analysis](https://github.com/Jeevanandh32/EdgeLock/blob/main/docs/failure-analysis.md)):

- **Fails closed:** connector crash, origin loss, network drop, replica failover and a pf firewall blocking UDP gave 0 of 14 fail-open results. Every failure was an outage or a login page, never exposure.
- **QUIC watchdog:** a firewall silently dropping QUIC caused a 176 s outage, because the HTTP/2 fallback waits out exponential backoff. My watchdog probes the path with a real QUIC packet and pins HTTP/2 itself: users back in **25.2 s (−86 %)**, auto-revert to QUIC, 0 false alarms during a full network outage.
- **Fail-closed guard:** checks the app from an attacker's view every 2 s (path tricks, forged tokens and headers, IPv6, DNS). A Bypass policy attached on purpose was flagged in the first round, while `/admin` stayed protected by its own Access app.
- `Cloudflare Tunnel` `Cloudflare Access` `QUIC / HTTP/2` `macOS pf` `Python` `DNS`

▶️ [Watch the 45-second demo](https://jeevanandh32.github.io/#edgelock)

</details>

<details>
<summary><b>📂 More project details</b></summary>

### [Sophos Firewall Site-to-Site VPN Lab on AWS](https://github.com/Jeevanandh32/sophos-firewall-site-to-site-vpn-lab)

[![Sophos site-to-site VPN demo](assets/sophos-s2s-vpn.png)](https://github.com/Jeevanandh32/sophos-firewall-site-to-site-vpn-lab/blob/main/docs/sophos-s2s-vpn-demo.mp4)

Two Sophos Firewalls (SFOS v22) in separate AWS VPCs, each protecting an Ubuntu host, built with Terraform and joined by an IKEv2 IPsec tunnel. Each layer was configured and checked in turn: **build → firewall rules → NAT → web filter → IPsec → tests → backup/restore**.

- IKEv2 IPsec through AWS 1:1 NAT: NAT-T on UDP 4500, Elastic IP identities, AES-256 with Curve25519
- Ordered deny/allow rules with logging, masquerade NAT and category web filtering; 14 of 14 validation tests passed from both sites, confirmed with tcpdump and the IPsec SA
- Found and fixed real issues on the live firewalls (IPsec blocked from the WAN zone, an API-created tunnel left inactive, backups needing a secure storage master key)
- Took an encrypted config backup, made a change, restored it, and confirmed the change was reverted after the reboot
- `Sophos Firewall` `IPsec/IKEv2` `NAT` `Web filtering` `Terraform` `CloudFormation` `AWS VPC/EC2` `tcpdump`

▶️ [Watch the 1-minute walkthrough](https://github.com/Jeevanandh32/sophos-firewall-site-to-site-vpn-lab/blob/main/docs/sophos-s2s-vpn-demo.mp4)

### [ProbePulse: Container Network Observability & Recovery](https://github.com/Jeevanandh32/ProbePulse)

[![ProbePulse](assets/probepulse.png)](https://github.com/Jeevanandh32/ProbePulse)

Docker Compose lab for HTTP, connection, and DNS diagnostics with tcpdump. Five local stopped-container tests recorded 36.95 s median Grafana alert detection and 351 ms median post-approval recovery to HTTP 200; all five recoveries succeeded. Detection excludes email-delivery time, and the recovery script handles a stopped target container.
`Docker Compose` `Prometheus` `Blackbox Exporter` `Grafana` `tcpdump` `Bash` `Python`

### [High-Availability Multi-Site Network Design](https://github.com/Jeevanandh32/Multi-Location-Network-Design-and-Implementation-using-Cisco-Packet-Tracer)

[![High-Availability Multi-Site Network Design](assets/ha-multi-site.png)](https://github.com/Jeevanandh32/Multi-Location-Network-Design-and-Implementation-using-Cisco-Packet-Tracer)

Five-site Cisco Packet Tracer lab with 8 routers and 11 switches. The project documents multi-area OSPF, EIGRP, GRE, VLAN segmentation, gateway redundancy, and connectivity checks. Redundancy configuration is separate from a measured failover-time or zero-loss guarantee.
`Cisco Packet Tracer` `Multi-area OSPF` `EIGRP` `GRE` `HSRP` `Rapid PVST+` `LACP` `ACLs`

### [Multi-AS BGP & MPLS L3VPN Lab](https://github.com/Jeevanandh32/Advanced-Network-Configuration-Troubleshooting)

[![Multi-AS BGP & MPLS L3VPN Lab](assets/mpls-l3vpn.png)](https://github.com/Jeevanandh32/Advanced-Network-Configuration-Troubleshooting)

A provider core (AS 100) carrying customer VRFs between customer sites in AS 65001 and AS 65002. Customer routes are kept apart in VRFs and label-switched across the core, then broken and fixed on purpose to practice troubleshooting.
`Cisco IOS` `BGP` `MPLS` `LDP` `OSPF` `VRF` `route-maps` `L3VPN`

### [Linux Network Infrastructure & Monitoring](https://github.com/Jeevanandh32/Adhoc-Network-Infrastructure-using-Linux)

[![Linux Network Infrastructure & Monitoring](assets/linux-infrastructure.png)](https://github.com/Jeevanandh32/Adhoc-Network-Infrastructure-using-Linux)

Ubuntu lab examples for primary IPv4 BIND9 DNS zones, strongSwan IPsec/IKEv2, and archive/SCP backup automation. The repository includes configuration, diagnostic samples, and the limits of its current reproducibility.
`Ubuntu` `BIND9` `strongSwan` `IPsec/IKEv2` `Bash` `cron` `SCP`

### [AWS S3 Storage Diagnostic Automation](https://github.com/Jeevanandh32/AWS-S3-Connectivity-Tester)

[![AWS S3 Storage Diagnostic Automation](assets/aws-s3-diagnostic.png)](https://github.com/Jeevanandh32/AWS-S3-Connectivity-Tester)

Python/boto3 tool for credential validation and S3 bucket, object, multipart-upload, and versioning checks, with JSON reporting and separate SDK error-handling examples. Cleanup failures are reported; no measured diagnostic-time improvement is claimed.
`Python` `boto3` `AWS S3` `IAM` `JSON`

<details>
<summary>Earlier projects</summary>

- [Secure Communication Using RSA Encryption](https://github.com/Jeevanandh32/Secure-Communication-Using-RSA-Encryption): Python RSA key exchange and encrypted client-server chat
- [Socket Programming in Python](https://github.com/Jeevanandh32/SOCKET-PROGRAMMING-IN-PYTHON)

</details>

</details>

## 🧠 AI skills (used in my projects)

<p align="center"><img src="assets/sections/ai-workflow.svg" width="100%" alt="How I use AI: 1 the agent drafts code, configs and tests; 2 the lab runs it on Cisco, Juniper, Arista and cloud; 3 tests and metrics; 4 I review; 5 ship or roll back. Failed checks go back to the agent. Evidence: MindBridge AI blocked 2 bad Terraform changes before apply; FabricPilot 54 tests and canary auto-rollback; ProbePulse operator-approved recovery"></p>

| Skill | Where I used it |
|---|---|
| **Building with AI coding agents** | Built FabricPilot (Python, Jinja2, Ansible, 54 tests) and ProbePulse by directing an AI agent through design, code, tests and docs |
| **Verifying AI output** | Checked generated configuration and code against virtual Cisco/Juniper lab output, automated tests, and recorded measurements |
| **AI-assisted troubleshooting** | Used AI to analyze device output and logs while investigating documented CLI and Cisco/Juniper EVPN interoperability issues |
| **Human-in-the-loop automation** | Kept people in control: operator-approved remediation in ProbePulse; changes, commits and deployments approved by me first |
| **Predicting network failures** | MindBridge AI in CloudBridge: checks Terraform plans before apply, runs single-failure what-if sweeps, and warned 9–14 min before an injected loss ramp, with 0 false alarms; models corrected from measured tests |

## 🛠️ Skills

<p align="center"><img src="assets/sections/skill-stack.svg" width="100%" alt="Skill stack: cloud (Transit Gateway, Site-to-Site VPN, PrivateLink, Route 53, EKS, Azure VPN Gateway, Azure DNS, Traffic Manager, AKS, GCP); automation (Python, Ansible, Terraform, NetBox, Netmiko, Jinja2, Bash, REST APIs, Git); routing and switching (OSPF, BGP, ECMP, EVPN-VXLAN, MPLS L3VPN, VLANs, STP, PIM-SSM, IGMPv3, QUIC); security (zero trust, Cloudflare Tunnel and Access, IPsec, NAT, nftables, Sophos, ACLs); platforms (Cisco IOS, NX-OS, Meraki, Junos, Arista EOS, Ubuntu, Docker, containerlab); observability (Prometheus, Grafana, SolarWinds, SNMP, Wireshark, tcpdump, ServiceNow)"></p>

<details>
<summary><b>Full skills list</b></summary>

| Area | Tools and technologies |
|---|---|
| **Security** | Zero-trust access (Cloudflare Tunnel, Cloudflare Access, identity policies, service tokens), IPsec/IKEv2 site-to-site VPN, Sophos Firewall, nftables, macOS pf, ACLs, Kubernetes NetworkPolicy, fail-open / fail-closed testing |
| **Networking** | TCP/IP, IPv4/IPv6 subnetting, VLANs, 802.1Q, STP/RSTP, OSPF, BGP, ECMP, DHCP, DNS, NAT/PAT, MPLS, EVPN-VXLAN, IPsec/IKEv2 site-to-site VPN, multicast (PIM-SSM, IGMPv3), QUIC / HTTP/2 |
| **Network platforms** | Cisco IOS/IOS XE, Cisco NX-OS, Cisco Meraki Dashboard, Junos OS, Arista EOS, Sophos Firewall (SFOS), Linux nftables firewalls, Cloudflare Zero Trust |
| **Automation** | Python, Bash, Ansible, Terraform, Netmiko, NetBox, Jinja2, FastAPI, YAML, REST APIs, JSON, Git, Bitbucket |
| **Systems** | Ubuntu Linux, macOS (launchd, pf), VMware, Docker, Docker Compose, containerlab, Kubernetes (EKS, AKS) |
| **Monitoring & troubleshooting** | SolarWinds Orion, SNMP, Prometheus, Grafana, ServiceNow, Wireshark, tcpdump, synthetic probes, fault injection |
| **AI-assisted engineering** | AI coding agents, AI-assisted debugging and testing, human-in-the-loop automation |
| **Cloud** | AWS (VPC, Transit Gateway, Site-to-Site VPN, PrivateLink, EKS, Route 53, S3, IAM, EC2, CloudFormation, boto3), Azure (VNet peering, VPN Gateway, Private Endpoint, Azure DNS, Traffic Manager, AKS, Monitor), Google Cloud (Compute Engine, Cloud Storage), Cloudflare (DNS, Tunnel, Access) |

</details>

## 📜 Certifications

<p>
  <a href="https://www.credly.com/badges/e5376b58-1848-4cb8-8b9a-ee32a6ad1a65/public_url"><img src="assets/jncia-junos-badge.png" alt="HPE JNCIA-Junos Certified Associate" width="110"></a>
  &nbsp;&nbsp;
  <a href="https://www.credly.com/badges/108ebacc-e498-498b-83f1-58f7ebb84bac/public_url"><img src="assets/terraform-associate-badge.png" alt="HashiCorp Certified: Terraform Associate (004)" width="110"></a>
  &nbsp;&nbsp;
  <a href="https://www.credly.com/badges/75b9c09d-8ff1-4e77-b0ec-b56a134a1db6/public_url"><img src="assets/amd-rocm-badge.png" alt="AMD ROCm Certified Associate" width="110"></a>
  &nbsp;&nbsp;
  <a href="https://www.credly.com/badges/03a6de74-6eb8-4782-a961-c115e34026ed/public_url"><img src="assets/aws-application-networking-badge.png" alt="AWS Application Networking Demonstrated microcredential" width="110"></a>
</p>

- **Juniper Networks Certified Associate, Junos (JNCIA-Junos)**, Oct 2026 – Oct 2029 · [Verify](https://www.credly.com/badges/e5376b58-1848-4cb8-8b9a-ee32a6ad1a65/public_url)
- **HashiCorp Certified: Terraform Associate (004)**, Nov 2026 – Nov 2028 · [Verify](https://www.credly.com/badges/108ebacc-e498-498b-83f1-58f7ebb84bac/public_url)
- **AMD ROCm Certified Associate**, Oct 2026 – Oct 2028 · [Verify](https://www.credly.com/badges/75b9c09d-8ff1-4e77-b0ec-b56a134a1db6/public_url)
- **AWS Application Networking Demonstrated** (microcredential, AWS Training and Certification), Nov 2026 – Nov 2027 · [Verify](https://www.credly.com/badges/03a6de74-6eb8-4782-a961-c115e34026ed/public_url)
- Master Network Automation with Python for Network Engineers (Udemy)

## 💼 Experience

<p align="center"><img src="assets/sections/experience.svg" width="100%" alt="Experience timeline: R&D Intern at boAt, Jan to May 2024; Network Engineer co-op at Global Partners, Jan to Jun 2026, 300+ incidents across 890+ retail sites, 88% same-day; Graduate Teaching Assistant at Northeastern, Sep 2026 to present; MS Telecom Networks, Dec 2026"></p>

- **Network Engineer (Co-op), Global Partners** · *Jan – Jun 2026*: kept an 890+ site retail network running (300+ incidents, 0.89-day MTTR, 90% without reassignment) on Cisco ISR, Meraki and DMVPN
- **Graduate Teaching Assistant, Linux for Network Engineers, Northeastern** · *Sep 2026 – present*: hands-on Linux labs for 25+ graduate students
- **R&D Intern, boAt** · *Jan – May 2024*: C firmware for an earbud charging case (MCU + OLED over I2C)

Full details: [portfolio → experience](https://jeevanandh32.github.io/#experience)

## 📫 Contact

<p align="center">
  <a href="https://jeevanandh32.github.io"><img src="assets/sections/contact-portfolio.svg" width="32%" alt="Portfolio: jeevanandh32.github.io"></a>
  <a href="https://www.linkedin.com/in/jeevanandhravi/"><img src="assets/sections/contact-linkedin.svg" width="32%" alt="LinkedIn: in/jeevanandhravi"></a>
  <a href="mailto:jeevanandhravi@gmail.com"><img src="assets/sections/contact-email.svg" width="32%" alt="Email: jeevanandhravi@gmail.com"></a>
</p>

<p align="center"><sub>✉️ jeevanandhravi@gmail.com · Boston, MA · open to relocation</sub></p>
