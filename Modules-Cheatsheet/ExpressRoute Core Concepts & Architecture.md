# AZ-700 Exam Cheatsheet: Design and Implement Azure ExpressRoute

## 1. ExpressRoute Core Concepts & Architecture
ExpressRoute lets you create private connections between Azure datacenters and infrastructure on your premises or in a colocation environment. ExpressRoute connections do **not** go over the public internet.

* **Connectivity Providers:** Provided via connectivity providers (ExpressRoute partners) using MPLS, Ethernet, or cloud exchange.
* **ExpressRoute Circuit:** Represents a logical connection between your on-premises infrastructure and Azure through a connectivity provider. It replaces a standard VPN.
* **SKUs & Bandwidth:**
  * **Metered Data:** You pay for an hourly port fee and outgoing data transfer.
  * **Unlimited Data:** You pay for an hourly port fee, and data transfer is unlimited.
  * **SKU Tiers:** 
    * **Standard:** Access to virtual networks within the same geopolitical region.
    * **Premium:** Expands global VNet connectivity, supports increased route limits up to 10,000 routes.
* **Key Add-ons & Features:**
  * **ExpressRoute Global Reach:** Links circuits together to make a private network between your on-premises networks across Microsoft's global network.
  * **ExpressRoute FastPath:** Improves data path performance between your on-premises network and your virtual network by bypassing the virtual network gateway.

---

## 2. Routing Domains (Peerings)
An ExpressRoute circuit is associated with routing domains, referred to as **ExpressRoute Peerings**. You can configure any or all of these peerings on a single circuit.

| Peering Type | Description | Use Case |
| :--- | :--- | :--- |
| **Azure Private Peering** | Connects to services deployed inside Azure Virtual Networks (VMs, internal load balancers, etc.). | Traffic to private IP spaces in Azure. |
| **Microsoft Peering** | Connects to Microsoft Cloud services (Microsoft 365, PaaS, and SaaS services). Public IP addresses are required. | Accessing M365 or Azure PaaS services securely. |
| **Public Peering** *(Deprecated)* | Historically used for Azure public IP-based services. | Replaced by Microsoft Peering. |

---

## 3. ExpressRoute Connection Models
* **Cloud Exchange Colocation:** If your datacenter is co-located at a cloud exchange, you can order virtual cross-connections to Azure through your provider's Ethernet exchange.
* **Point-to-Point Ethernet Connections (Any-to-Any):** Connect your WAN/datacenters to Azure through point-to-point Ethernet links (Layer 2 or Layer 3 VPNs).
* **Any-to-Any (IPVPN):** Integrate your WAN (MPLS VPN) with Azure by partnering with a network provider.
* **ExpressRoute Direct:** Provides direct connectivity into Microsoft’s global network at peering locations globally. Supports **10 Gbps** and **100 Gbps** ports, supporting Active-Active connectivity at scale.

---

## 4. Security, Encryption, & High Availability
* **MACsec (Media Access Control Security):** Provides point-to-point encryption of Ethernet data between network devices and Microsoft network devices. Available natively on ExpressRoute Direct ports.
* **IPsec over ExpressRoute:** You can run IPsec tunnels over private peering for application-layer end-to-end encryption.
* **High Availability Requirements:**
  * Microsoft requires **redundant circuits** (typically two circuits connected to separate enterprise edge routers via separate providers/paths) mapped to an active-active ExpressRoute gateway setup.

---

## 5. ExpressRoute Gateways (Virtual Network Gateways)
* To connect a VNet to an ExpressRoute circuit, you must provision an **ExpressRoute gateway** (using gateway type `ExpressRoute`).
* **Gateway Subnet:** Must be named `GatewaySubnet` and sized appropriately (minimum `/27` or larger recommended for enterprise scale).
* **Gateway SKUs:** Standard, HighPerformance, UltraPerformance, and ErGwScale (ErGw1AZ, ErGw2AZ, ErGw3AZ) which support Availability Zones.

---

## 6. High-Frequency Exam Tips
* **Private Peering vs. VPN:** Remember that Private Peering does *not* use public IPs; it relies on BGP (Border Gateway Protocol) routing.
* **BGP Autonomous System Numbers (ASNs):** You can use Public ASNs or Private ASNs (64512 to 65534) to exchange routes between Azure and your edge router, but ensure there are no ASN overlapping issues.
* **Route Limits:** Standard SKU supports up to 4,000 routes for private peering, whereas Premium SKU supports up to 10,000 routes.