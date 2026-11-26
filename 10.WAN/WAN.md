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