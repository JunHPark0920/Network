# WAN

## Routing

There are two main routing strategies.

- Static Routing
- Dynamic Routing

### Static Routing

> **Static Routing**: A routing method in which an administrator manually configures routes in a router's routing table.

**Characteristics**

- Manually configured
- Manually updated
- Higher management overhead
- Higher chance of configuration mistakes
- Does not automatically adapt to network changes
- Does not scale well in large networks

If a link fails, the router will not automatically discover an alternative route unless another route or failover mechanism has already been configured.

#### Cases of Static Routing

- **Small Networks**

  If there are only a few routers or networks, manual configuration can be manageable.

- **Specific Preferred Route**

  Static routing can be used when traffic is intentionally required to follow a specific path.

- **Backup Route**

  A static route can also be configured as a backup path if the primary route becomes unavailable.

- **Default Route**

  If there is no more specific route to a destination, traffic can be forwarded using a default route.

### Dynamic Routing

Dynamic routing uses routing protocols.

In this strategy, routers exchange routing information and update their routing tables automatically.

**Characteristics**

- Routing tables are updated dynamically
- More adaptable to network changes
- Better suited for larger networks
- Can react to link or route failures
- Reduces manual configuration compared with static routing

Routers exchange routing information with neighbouring routers according to the routing protocol being used.

Each router gradually develops its own view of reachable networks and installs appropriate routes in its routing table.

**Example**

![Dynamic](./img/Dynamic.png)

In this example, traffic normally uses:

`A → B → D`

However, if the B-D link fails, a dynamic routing protocol may discover an alternative route:

`A → C → D`

The routers then update their routing information until the network reaches a consistent routing state again.

## Geographical Scales of Network

Networks can be classified according to the geographical area they cover.

A simplified comparison is:

`WAN → MAN → LAN`

A backbone network is slightly different because it describes the part of a network that connects other network segments together rather than a strict geographical size.

### WAN (Wide Area Network)

A WAN covers a large geographical area.

It can connect LANs, backbone networks, and other regional networks.

A WAN can span cities, countries, or even continents.

### MAN (Metropolitan Area Network)

A MAN covers a larger geographical area than a LAN but a smaller area than a typical WAN.

A MAN can connect multiple LANs or organisations across a city or metropolitan area.

### Backbone

A backbone network provides high-capacity connectivity between multiple LANs or network segments.

Its geographical size can vary depending on the network design.

### LAN (Local Area Network)

A LAN covers a relatively small geographical area such as a home, office, building, or campus area.

A LAN is usually managed by a single person or organisation.

## MPLS (Multi-Protocol Label Switching)

Routers normally make forwarding decisions using Layer 3 information such as destination IP addresses and routing tables.

However, MPLS-enabled routers can also make forwarding decisions using **labels**.

### MPLS Labels

An MPLS-enabled router maintains information in a **label forwarding table**.

Instead of making each forwarding decision only from the destination IP address, the router can use the MPLS label to determine how the packet should be forwarded.

**Example**

When a packet with MPLS label `25` arrives at a router, the router checks the label and compares it with its label forwarding information.

The router then determines the next hop and may replace the existing label with another label before forwarding the packet.

### Layer 2.5

An MPLS header can be considered as sitting between the Layer 3 IP header and the Layer 2 Data-Link header.

Because MPLS operates conceptually between Layers 2 and 3, it is sometimes described as **Layer 2.5**.

## SD-WAN (Software-Defined WAN)

Its full name is **Software-Defined Wide Area Network**.

SD-WAN uses software-based control to manage WAN connectivity and forwarding decisions instead of relying only on individually configured hardware routers.

### Advantage of SD-WAN

- Faster and more flexible path selection
- Easier redundancy
- Potentially lower cost
- More flexible network management
- Software can continuously monitor available paths

The main concept is that software can monitor network conditions and determine which available path is more appropriate for particular traffic.

**Example**

Suppose `Path A` and `Path B` are both available.

If `Path A` currently provides better network conditions, traffic may be directed through `Path A`.

Later, if `Path B` becomes more suitable because of conditions such as latency, packet loss, or congestion, new traffic can be directed through `Path B`.

Software can continuously monitor network conditions and adjust forwarding decisions according to configured policies.

## Structure of The Internet

### ISP Tiers

![Tier](./img/Tier.png)

ISP tiers are an informal way of describing the relationships between Internet service providers and how they obtain global Internet connectivity.

#### Tier 1 ISP

A Tier 1 ISP operates a large global backbone and can reach the rest of the Internet without purchasing IP transit from another provider.

Tier 1 networks commonly exchange traffic with other major backbone networks through settlement-free peering.

They can provide connectivity to lower-tier ISPs, large organisations, and other customers.

**Example**

- Verizon
- NTT

#### Tier 2 ISP

A Tier 2 ISP usually obtains some Internet connectivity by purchasing transit from upstream providers while also maintaining peering relationships with other networks.

They may provide connectivity to organisations, end users, or smaller ISPs.

**Example**

- Many national and regional ISPs can operate in this role depending on their transit and peering relationships.

#### Tier 3 ISP

A Tier 3 ISP is typically focused on providing Internet access to end users or local organisations.

These providers generally purchase upstream connectivity from larger providers.

**Example**

- Local and smaller access ISPs

### How about Korea?

Korea has several large domestic network operators, including KT, SK Broadband, and LG U+.

These operators maintain large domestic backbone networks and also have international connectivity.

However, the traditional Tier 1 / Tier 2 / Tier 3 model does not map perfectly onto modern Korean ISPs.

For example, KT operates a global network and provides international IP transit services, but it should not automatically be classified as a traditional global Tier 1 network simply because it has a large backbone.

Large Korean ISPs can provide both backbone connectivity and direct Internet access to end users, so they may perform roles that would traditionally be associated with multiple ISP tiers.