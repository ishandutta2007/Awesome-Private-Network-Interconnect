# Awesome-Private-Network-Interconnect 🚀

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Private-Network-Interconnect?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Private-Network-Interconnect?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Private-Network-Interconnect?style=flat-square&color=green" alt="License" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Private-Network-Interconnect?style=flat-square&color=orange" alt="Last Commit" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Private Network Interconnect** market is estimated at **$15–20B ARR (2025)**, growing at ~18% CAGR driven by multi-cloud adoption, data sovereignty regulations, and egress cost optimization. The sector is **moderately concentrated** at the infrastructure layer (Equinix, Megaport, cloud provider on-ramps dominate physical capacity) but **highly fragmented** at the software/orchestration layer where NaaS platforms (Aviatrix, Alkira, Console Connect) and open-source routing (SONiC, FRR, Cilium) compete. No single winner-take-all dynamic exists—enterprises typically mix 2–3 providers for redundancy and cloud coverage.

---

## ☁️ SaaS/Hosted Platforms

| Company | Product | Pricing (Specific Starting Tier) | Free Tier / Trial | Company Size (Market Cap / Valuation) |
|---------|---------|----------------------------------|-------------------|----------------------------------------|
| **Microsoft** ☁️ | [Azure ExpressRoute](https://azure.microsoft.com/en-us/products/expressroute) | **$55/mo** (50 Mbps Local) · **$8,880/mo** (100 Gbps Unlimited) · Standard: $0.025/GB outbound · Premium: $0.045/GB · Gateway: $40–$1,270/mo | **No free tier** · 30-day free trial for new Azure subscriptions (includes $200 credit, ExpressRoute port fees not covered) | **~$3.0T** (Market Cap) |
| **Amazon (AWS)** ☁️ | [AWS Direct Connect](https://aws.amazon.com/directconnect/pricing/) | **$0.2961/hr** (1 Gbps Dedicated) · **$2.2204/hr** (10 Gbps) · **$22.20/hr** (100 Gbps) · DTO: $0.02/GB (US) · Flat-rate 10G: **$10.96/hr** (eligible DTO included) | **No free tier** · AWS Free Tier: 100 GB/mo data transfer out (first 12 months) — applies to public internet, **not Direct Connect** | **~$1.8T** (Market Cap) |
| **Alphabet (Google)** ☁️ | [Google Cloud Interconnect](https://cloud.google.com/interconnect) | Dedicated: **$2.25/hr** (10 Gbps) · **$18.00/hr** (100 Gbps) · Partner: $0.04–$0.085/GB (peering) · **Price increase May 2026**: NA $0.04→$0.08/GB | **No free tier** · Google Cloud Free Tier: $300 credit (90 days) — applies to partner interconnect usage | **~$2.0T** (Market Cap) |
| **Equinix** 🏢 | [Equinix Fabric](https://www.equinix.com/) | Fabric Cloud Router: **$1,700/mo** (Basic 4×1Gbps, 1-mo) · **$1,565/mo** (1-yr) · **$1,475/mo** (3-yr) · Standard: $2,300/mo · Advanced: $5,000/mo (4×10Gbps) | **No free tier** · 30-day trial for Fabric Cloud Router (limited to Basic tier, 1 Gbps) | **~$70B** (Market Cap) |
| **Cloudflare** 🛡️ | [Cloudflare Interconnect](https://www.cloudflare.com/network-interconnect/) | **Custom pricing** (individually determined) · Listed as **starting from $5/mo** on Cloudflare Polish pricing page · Bandwidth Alliance: reduced/waived egress with partners | **No free tier** · Cloudflare Free Plan: does not include Interconnect | **~$30B** (Market Cap) |
| **Megaport** 🔗 | [Megaport](https://www.megaport.com/) | Metro VXC: **$50/mo** (100 Mbps) · **$200/mo** (1 Gbps) · Zone/Interzone: +$0.50–$2.00/Mbps · 12–60 mo terms (12-mo default) · Cloud on-ramp surcharges apply | **No free tier** · 14-day trial for new accounts (1 VXC, Metro, up to 1 Gbps) | **~$1.5B** (Market Cap) |
| **Aviatrix** 🛩️ | [Aviatrix](https://aviatrix.com/) | Workload-based (from May 2027): **$12/workload/mo** (Outbound Containment, first 15 free) · **$6/workload/mo** (Lateral Containment) · **$18/workload/mo** (both) · Cloud gateway: ~$78/VPC/mo (AWS) | **No free tier** · 30-day trial (full platform, up to 50 workloads) | **~$2B+** (Valuation, private) |
| **PCCW (Console Connect)** 🌐 | [Console Connect](https://www.consoleconnect.com/) | IP Transit + IO-D: **$5,000/yr** (AWS Marketplace) · Pay-as-you-go, no commitments · Burstable bandwidth optional | **No free tier** · 30-day trial (limited circuits, up to 1 Gbps) | **~$30B** (PCCW Market Cap) |
| **PacketFabric** 📦 | [PacketFabric](https://www.packetfabric.com/) | Metro: **$0** (free, any capacity) · Longhaul Usage: **$0.02/GB** · Longhaul Dedicated: 25% off at 12 mo, deeper at 24/36 mo · Hourly backbone only | **Free Metro circuits forever** (any capacity, no expiry) · No trial needed for Metro | **~$100M+** (Valuation, private) |
| **Alkira** 🔄 | [Alkira](https://www.alkira.com/) | Cloud Services Exchange (CSX): **$0.01/unit** (metered) · No fixed monthly costs · Unit = GB-hour equivalent | **No free tier** · 30-day trial (full CSX access, up to 10 TB) | **~$100M+** (Valuation, private) |

> **Sorting**: By company size (market cap/valuation) descending. Cloud providers dominate; neutral fabrics and NaaS platforms follow.

---

## 🔓 Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| [![Istio](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers) **Istio** | 38,589 ⭐ | Service mesh with ambient mesh, zero-trust networking, multi-cluster gateway — enables secure cross-cloud connectivity without traditional interconnect hardware. |
| [![OpenWrt](https://img.shields.io/github/stars/openwrt/openwrt?style=social&color=white)](https://github.com/openwrt/openwrt/stargazers) **OpenWrt** | 29,662 ⭐ | Linux-based OS for embedded devices; widely used for DIY SD-WAN, VPN concentrator, and edge router builds in home/branch interconnect scenarios. |
| [![Cilium](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) **Cilium** | 26,009 ⭐ | eBPF-based CNI for Kubernetes; provides L3/L4/L7 network policy, load balancing, and multi-cluster mesh — replaces overlay interconnect for container workloads. |
| [![Calico](https://img.shields.io/github/stars/projectcalico/calico?style=social&color=white)](https://github.com/projectcalico/calico/stargazers) **Calico** | 7,449 ⭐ | Kubernetes networking and network policy; supports BGP peering, eBPF dataplane, and multi-cluster federation for hybrid cloud interconnect. |
| [![FRRouting](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) **FRRouting (FRR)** | 4,422 ⭐ | Open-source IP routing suite (BGP, OSPF, IS-IS, SRv6, EVPN); building block for custom interconnect routing, used by SONiC, Maeto, and many NOSes. |
| [![SONiC](https://img.shields.io/github/stars/sonic-net/SONiC?style=social&color=white)](https://github.com/sonic-net/SONiC/stargazers) **SONiC** | 2,993 ⭐ | Open network OS (Apache-2.0) running as virtual router across multi-cloud; documented ~30% cost savings vs. managed interconnect hub routers. |
| [![VPP](https://img.shields.io/github/stars/FDio/vpp?style=social&color=white)](https://github.com/FDio/vpp/stargazers) **VPP (Vector Packet Processing)** | 1,605 ⭐ | High-performance packet processing framework; data plane for SONiC VPP, Contiv, and custom SD-WAN/interconnect fast-paths. |
| [![gNMI](https://img.shields.io/github/stars/openconfig/gnmi?style=social&color=white)](https://github.com/openconfig/gnmi/stargazers) **gNMI (OpenConfig)** | 621 ⭐ | gRPC Network Management Interface; standardized telemetry/config for multi-vendor interconnect device management. |
| [![OpenConfig Reference](https://img.shields.io/github/stars/openconfig/reference?style=social&color=white)](https://github.com/openconfig/reference/stargazers) **OpenConfig Reference Models** | 162 ⭐ | YANG models for interfaces, BGP, routing policy, telemetry — foundation for vendor-agnostic interconnect automation. |
| [![kube-network-policies](https://img.shields.io/github/stars/kubernetes-sigs/kube-network-policies?style=social&color=white)](https://github.com/kubernetes-sigs/kube-network-policies/stargazers) **Kube Network Policies** | 85 ⭐ | SIG-Network reference implementation for Kubernetes NetworkPolicy API; baseline for cross-cluster policy enforcement. |
| [![Maeto](https://img.shields.io/github/stars/saphalpdyl/Maeto?style=social&color=white)](https://github.com/saphalpdyl/Maeto/stargazers) **Maeto** | 10 ⭐ | Early-stage SRv6-based SD-WAN platform with PCE controller, FRR isisd, CPE agents; explores traffic-engineered paths for interconnect. |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.
>
> **Note**: No open-source project provides physical interconnect fabric (fiber, cross-connects, cloud on-ramps). The open-source layer addresses **routing, orchestration, and policy** — SONiC/VPP for virtual router replacement, FRR for protocol stack, Cilium/Calico for Kubernetes mesh, OpenConfig/gNMI for automation.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing table format).
3. **Include**: name, link, 1–2 sentence description, pricing specifics, free tier details, company size, and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No open-source project provides a physical interconnect fabric. **SONiC VPP** can replace managed interconnect hub *routing*, and **Maeto** explores SRv6-based traffic engineering, but the fiber, cross-connects, and cloud on-ramps remain commercial services. Open-source gives you routing software, not private network infrastructure.
- **Pricing models vary dramatically**: AWS Direct Connect bills port hours + DTO (flat-rate breakeven at ~300 TB/mo); Azure ExpressRoute port fees $55–$8,880/mo with hidden dual-circuit/gateway costs making fully-loaded 2–3× list; PacketFabric metro circuits are **free**; Megaport prices by distance/rate/term; Google Cloud Interconnect rates increasing May 2026. Model total cost against your actual traffic patterns.
- **Google Cloud Interconnect price increase**: Announced Jan 2026, effective May 1, 2026 — NA peering data transfer doubles from $0.04 to $0.08/GB. Verify current pricing before committing.
- **Azure ExpressRoute SLA requires dual circuits**: Single circuit = no SLA and double the port fee. Budget for redundancy.
- **Aviatrix pricing is workload-based, not connectivity-based**: Charges per covered workload for network security controls, not for transit or VPC-to-VPC connectivity — and explicitly excludes data-center/office connections and third-party firewall insertion. It is not a traditional interconnect fabric.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Private-Network-Interconnect&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Private-Network-Interconnect&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Private-Network-Interconnect&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Private-Network-Interconnect&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing! 🙏

---

<p align="center">
  <strong>Made for network architects, cloud infrastructure teams, and engineers evaluating private interconnect and multi-cloud routing options.</strong><br>
  Let's be honest about where open-source routing ends and physical interconnect begins. 🛣️
</p>
