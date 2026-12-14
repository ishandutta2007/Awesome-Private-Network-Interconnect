# Awesome-Private-Network-Interconnect

# Top Private Network Interconnect Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud On-Ramps, Interconnect Fabrics & Self-Hosted Routing Alternatives*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Private Network Interconnect**. These tools provide private, high-throughput connectivity between your infrastructure and cloud providers—bypassing the public internet for predictable latency, security, and egress economics. The category spans cloud-native interconnects (AWS Direct Connect, Azure ExpressRoute, Google Cloud Interconnect), neutral fabric providers (Equinix Fabric, Megaport, PacketFabric), and software-defined alternatives that let you build interconnect routing yourself.

**Examples** include Cloudflare Interconnect, Megaport, Equinix Fabric, PacketFabric, AWS Direct Connect, Azure ExpressRoute, Google Cloud Interconnect, Console Connect, Alkira, Aviatrix, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has **no direct open-source equivalent to a physical interconnect fabric**—running fiber into an Equinix or Megaport facility is a real-estate and carrier relationship, not a software problem. The open-source options that exist address the **routing and orchestration layer**: **SONiC** can serve as a virtual router across multi-cloud environments, with one use case claiming ~30% cost savings versus managed interconnect hub routers . **Maeto** is an early-stage SRv6-based SD-WAN platform with a controller and CPE agents for traffic-engineered paths . The gap is fundamental: open-source gives you routing software, not private fiber or cloud on-ramps.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[AWS Direct Connect](https://aws.amazon.com/directconnect/pricing/)**  
  Private connectivity from your network to AWS. **Pricing has three components**: port hours (dedicated: €0.2961/hr for 1Gbps, €2.2204/hr for 10Gbps, €22.2043/hr for 100Gbps), data transfer out (DTO) per GB depending on region and location, and capacity . **New in 2026**: flat-rate pricing for eligible 10Gbps and 100Gbps Dedicated Connections—a 10G US Tier 1 path costs $10.96/hr with eligible DTO included, breaking even against metered pricing (~$2.25/hr port + $0.02/GB DTO) at roughly **314,000 GB (300+ TB) per month** . **Best for**: AWS-centric workloads needing predictable egress economics at scale.

- **[Azure ExpressRoute](https://azure.microsoft.com/en-us/products/expressroute)**  
  Private connectivity to Azure. **Port fees range from $55/month (50 Mbps Local) to $8,880/month (100 Gbps unlimited)** . **Tiers**: Local (single region), Standard (cross-region within geopolitical boundary, metered at $0.025/GB outbound), Premium (global, $0.045/GB). **Hidden costs are substantial**: Microsoft requires **dual circuits at different peering locations for the SLA**—single circuit means no SLA and double the port fee. ExpressRoute Gateway adds $40–$1,270/month. Fully-loaded cost is often **2–3× the port fee list price** . **Metered vs. unlimited breakeven**: above ~3 TB/month, unlimited becomes materially cheaper . **Best for**: Microsoft-centric enterprises needing global private connectivity.

- **[Google Cloud Interconnect](https://cloud.google.com/interconnect)**  
  Dedicated Interconnect and Partner Interconnect for private connectivity to GCP. **Price increase announced January 2026**: peering data transfer rates will rise on May 1, 2026—North America doubles from **$0.04/GB to $0.08/GB**, Europe from $0.05 to $0.08, Asia from $0.06 to $0.085 . Covers CDN Interconnect, Direct Peering, and Carrier Peering. Google recommends migrating Direct/Carrier Peering customers to "Verified Peering Providers" . **Best for**: GCP workloads; verify current pricing before committing due to the announced increase.

- **[Megaport](https://www.megaport.com/)**  
  Neutral interconnect fabric with Virtual Cross Connects (VXCs) priced by **distance (Metro/Zone/Interzone), rate limit, and term** . Metro VXCs are flat-fee by bandwidth tier; Zone/Interzone add per-Mbps rates. **Longer terms carry discounts** (12–60 months); default is 12 months, auto-rolling to month-to-month at standard rates . **Cloud on-ramp surcharges apply** for AWS, Azure, Google, Oracle, and others . Megaport also enables **AWS Direct Connect flat-rate egress**—the 10G example above flows through Megaport connectivity . **Best for**: multi-cloud connectivity without committing to a single provider's on-ramp.

- **[Equinix Fabric](https://www.equinix.com/)**  
  Neutral interconnect fabric with **Fabric Cloud Router** plans for multi-cloud routing. **Published pricing** (Microsoft Marketplace): Basic 4×1Gbps VC at **$1,700/month** (1-month), $1,565/month (1-year), $1,475/month (3-year); Standard 4×1Gbps at $2,300/month; Advanced 4×10Gbps at $5,000/month . **Best for**: enterprises colocated in Equinix facilities wanting managed multi-cloud routing.

- **[PacketFabric](https://www.packetfabric.com/)**  
  Network-as-a-service platform with **virtual circuit billing by type**: Metro circuits are **free ($0)** regardless of capacity; Longhaul Usage-based at **$0.02/GB**; Longhaul Dedicated flat-rate with **25% discount at 12 months** and deeper discounts at 24/36 months; Longhaul Hourly for backbone circuits only . **Best for**: teams wanting metro connectivity at zero circuit cost and flexible longhaul options.

- **[Console Connect](https://www.consoleconnect.com/)**  
  Tier 1 global network (AS3491) with **Internet On-Demand (IO-D)** IP transit direct to AWS via private peering. **Pay-as-you-go with no long-term commitments**, optional burstable bandwidth. Available on AWS Marketplace at **$5,000/year** for IP Transit with Internet-on-Demand . **Best for**: teams wanting on-demand private AWS peering without fabric contracts.

- **[Cloudflare Interconnect](https://www.cloudflare.com/network-interconnect/)**  
  Direct connection to Cloudflare's network for reliability and security beyond public internet. **Pricing is custom ("individually determined")**, but listed as **starting from $5/month** on Cloudflare's Polish pricing page . **Note**: Cloudflare also leads the **Bandwidth Alliance**—a group of providers (Microsoft, IBM, DigitalOcean, Backblaze, Linode, Scaleway, and others) working to reduce or eliminate private interconnect data transfer fees. AWS and Google are notably absent . **Best for**: Cloudflare-centric architectures; Bandwidth Alliance membership can reduce egress costs.

- **[Alkira](https://www.alkira.com/)**  
  Cloud Services Exchange (CSX) with **metered plan at $0.01 per unit** and **no fixed monthly costs** . Positioned as a network-as-a-service alternative to hardware-based interconnect.

- **[Aviatrix](https://aviatrix.com/)**  
  Cloud networking platform with **workload-based pricing from May 1, 2027**: Outbound Containment at **$12/workload/month** (first 15 free), Lateral Containment at **$6/workload/month**, both on one workload at **$18/month** . **No platform fee, no per-VPC fee, no traffic volume charge**. Cloud provider bills gateways separately (~$78/VPC/month on AWS). **Best for**: teams wanting cloud-native network security and connectivity without transit charges.

## Open-Source GitHub Projects

- **[SONiC (Software for Open Networking in the Cloud)](https://github.com/sonic-net/SONiC)**  
  Open-source network operating system (Apache-2.0) that can run as a **virtual router across multi-cloud environments**. A documented use case built an automated multi-cloud topology connecting two hypervisor clouds and an on-premises OpenStack cluster using **SONiC VPP on a virtual machine**—replacing a managed interconnect hub virtual router and claiming **~30% cost savings** . The solution used Terraform for provisioning and Ansible for configuration, automating IPsec tunnels, BGP, VPN gateways, VLANs, and sub-interfaces . **Limitation**: This is a routing software layer, not a physical interconnect—you still need the underlying connectivity (fabric ports, cloud on-ramps, or transit). **Best for**: teams wanting to self-manage multi-cloud routing instead of paying for managed interconnect hub routers.

- **[Maeto](https://github.com/saphalpdyl/Maeto)**  
  Early-stage **SRv6-based SD-WAN platform** (read-only mirror) with a centralized controller, provider agents, and CPE edge daemons . Features include **PCE (Path Computation Element)** with weighted multi-cost objectives (latency, jitter, loss) and bandwidth constraints, FRR `isisd` with SRv6 extensions for reachability, and egress fast reroute using draft-ietf-rtgwg-srv6-egress-protection . **Limitations**: Path computation assumes unsplittable flows with bang-bang reroutes (no drain-and-switch), lacks SRLG/affinity/hop-count constraints, and VPP backend compatibility is a TODO . **Best for**: researchers and network engineers exploring SRv6-based traffic engineering; not production-ready.

### Additional Strong Open-Source Options

- **FRRouting (FRR)** — Open-source IP routing suite (GPL-2.0) providing BGP, OSPF, IS-IS, and SRv6 extensions. Maeto builds on FRR's `isisd` for reachability . Useful as a routing protocol stack when building custom interconnect routing, not an interconnect product itself.
- **VPP (Vector Packet Processing)** — High-performance packet processing framework underlying SONiC VPP . A data-plane building block, not an interconnect solution.

**Frameworks for building custom systems**: There is **no open-source interconnect fabric**. The realistic open-source path is **SONiC VPP as a virtual router** to replace managed interconnect hub routing—claiming ~30% cost savings in a documented multi-cloud use case . **Maeto** demonstrates SRv6-based traffic engineering but is early-stage . **FRR** provides the routing protocol stack if you build custom logic. The physical layer—fiber into Equinix/Megaport, cloud on-ramps, cross-connects—remains a commercial relationship. Open-source gives you the routing brain, not the private network.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No open-source project provides a physical interconnect fabric. **SONiC VPP** can replace managed interconnect hub *routing* , and **Maeto** explores SRv6-based traffic engineering , but the fiber, cross-connects, and cloud on-ramps remain commercial services. Open-source gives you routing software, not private network infrastructure.
- **Pricing models vary dramatically**: AWS Direct Connect bills port hours + DTO (with flat-rate option breaking even at ~300 TB/month) ; Azure ExpressRoute port fees range $55–$8,880/month with hidden dual-circuit and gateway costs making fully-loaded cost 2–3× list ; PacketFabric metro circuits are free ; Megaport prices by distance/rate/term ; Google Cloud Interconnect rates are increasing May 2026 . Model total cost against your actual traffic patterns.
- **Google Cloud Interconnect price increase**: Announced January 2026, effective May 1, 2026—North America peering data transfer doubles from $0.04 to $0.08/GB . Verify current pricing before committing.
- **Azure ExpressRoute SLA requires dual circuits**: Single circuit = no SLA and double the port fee . Budget for redundancy.
- **Aviatrix pricing is workload-based, not connectivity-based**: It charges per covered workload for network security controls, not for transit or VPC-to-VPC connectivity—and explicitly excludes data-center/office connections and third-party firewall insertion . It is not a traditional interconnect fabric.

---

**Made for network architects, cloud infrastructure teams, and engineers evaluating private interconnect and multi-cloud routing options.**  
Let's be honest about where open-source routing ends and physical interconnect begins.
