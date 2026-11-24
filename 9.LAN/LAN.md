# LAN

## Casting

Casting describes who receives a message.

### Four types of casting

- **Unicast**: One sender communicates with one specific receiver.

- **Multicast**: A sender transmits data to a selected group of receivers rather than to everyone.

- **Broadcast**: A sender sends a message intended for all devices within the broadcast domain.

- **Anycast**: A sender communicates with one of multiple servers providing the same service, usually based on the best route determined by the network.

Multiple servers can advertise the same IP address, and traffic is directed toward one of them according to routing conditions.

### Broadcast Domain

> **Broadcast Domain**: An area of a network in which all connected devices receive a broadcast generated within that area.

A broadcast domain is different from a collision domain.

A modern switch generally creates one collision domain per switch port, while all ports belong to the same broadcast domain unless VLANs are configured.

#### Broadcast domains by device

- Repeater, Hub, Switch: Normally extend the same broadcast domain.

- Routers separate broadcast domains.

  Each router interface can connect to a different network and therefore a different broadcast domain.

## Backbone Network

A backbone network connects multiple LANs or network segments together.

For example, different buildings at a university can have individual LANs that are interconnected through a backbone network.

### Requirements of Backbone Networks

**Speed**

Backbone networks should provide sufficient bandwidth and minimise bottlenecks and unnecessary delays.

**Hierarchical structure**

A hierarchical network structure can make the network easier to:

- scale
- manage
- apply policies
- provide redundancy
- support load balancing

### Three-Layer Network Hierarchy

![3Layer](./img/3Layer.png)

#### Access Layer

The Access Layer is where end devices connect to the network.

This layer commonly uses access switches, which often operate primarily at OSI Layer 2.

#### Distribution Layer

The Distribution Layer connects and organises different portions of the Access Layer.

It can also provide functions such as routing, filtering, and policy control between network segments.

#### Core Layer

The Core Layer provides high-speed connectivity between major parts of the network.

Routers or Layer 3 switches can be used at this layer.

### Layer 3 Switch

A traditional switch primarily operates at Layer 2.

However, a Layer 3 switch also provides Layer 3 functionality such as IP routing.

Therefore, it can forward frames using MAC addresses and route packets between different IP networks or VLANs.

Layer 3 switches commonly provide high-speed switching and routing with many Ethernet interfaces, although they can be more expensive than basic Layer 2 switches.

### Switched Backbone

[Photo]

A switched backbone primarily operates at OSI Layer 2.

In this structure, different network portions are interconnected using switches.

If no VLAN or Layer 3 segmentation is configured, the network can effectively behave as one large Layer 2 LAN.

#### Advantages of Switched Backbone

- Cheaper

  Switches generally provide many ports and can reduce the amount of routing equipment required.

- Easy to configure

  Less Layer 3 configuration may be required.

- Works well for small networks

  If the network is relatively small, this design can operate effectively.

#### Limitations of Switched Backbone

Layer 2 switches do not normally separate broadcast domains unless VLANs are used.

If multiple switches are connected together within the same VLAN, a broadcast can propagate throughout the switched network.

Therefore, a large switched backbone can create a large broadcast domain.

### Routed Backbone

A routed backbone operates at OSI Layer 3.

Instead of connecting network segments only through Layer 2 switches, routers or Layer 3 devices connect different IP networks.

Therefore, each segment can operate as a separate network.

#### Advantages of Routed Backbone

- Breaks broadcast domains

  A Layer 2 broadcast in one subnet is not normally forwarded into another subnet by a router.

  This reduces unnecessary broadcast traffic and improves network segmentation.

- Network segmentation

  The network can be divided into smaller and more manageable network segments.

#### Limitations of Routed Backbone

- Harder to configure

  Routers require interface IP addresses and appropriate routing information.

  Without a valid route to the destination network, packets cannot be forwarded correctly.

- Additional processing

  Layer 3 devices must examine IP information and make routing decisions before forwarding packets.

  However, modern routers and Layer 3 switches can perform this process at very high speeds.

## VLAN (Virtual Local Area Network)

> **VLAN**: A technology that allows devices to be logically grouped into separate Layer 2 networks regardless of their physical location.

**Example**

![VALN](./img/VLAN.png)

If three departments share the same office and their devices are connected to the same switch, they may normally belong to the same Layer 2 network and broadcast domain.

However, allowing every department to share the same broadcast environment may be inefficient or undesirable.

Creating completely separate physical networks can also be expensive and inconvenient.

Therefore, VLANs can be used to create separate logical networks on the same physical infrastructure.

**Logical and Physical Grouping with VLANs**

![Comparing](./img/Comparing.png)

Even though devices are physically connected to the same switch, they can behave as members of different logical LANs.

Additionally, devices connected to different switches can belong to the same VLAN if the VLAN is extended between those switches.

**Example**

If:

- Management Team 1 (on the first floor) → VLAN 10
- Management Team 2 (on the second floor) → VLAN 10

They can logically belong to the same Layer 2 network even though they are physically located on different floors.

### Broadcast Domains with VLANs

A switch without VLAN segmentation normally operates as one broadcast domain.

However, each VLAN creates a separate logical Layer 2 network.

Therefore, each VLAN forms a separate broadcast domain.

### Benefits of VLANs

- Logical organisation

  Group users according to factors such as department rather than physical location.

- Traffic separation

  Traffic belonging to one VLAN can remain separated from traffic in another VLAN.

- Broadcast control

  Broadcast traffic remains within its VLAN.

- Security

  Separating groups into different VLANs prevents direct Layer 2 communication between them unless Layer 3 communication is intentionally configured.

### Communication between VLANs

By default, devices in different VLANs cannot communicate through ordinary Layer 2 switching.

To communicate between VLANs, Layer 3 functionality is required.

This process is called **Inter-VLAN Routing**.

[Photo]

### Types of VLAN

There are several methods of assigning VLAN membership:

- Port-based
- MAC-based
- IP subnet-based
- Protocol-based
- Application-based

However, this repository will only cover port-based VLANs and MAC-based VLANs.

#### Port-Based VLAN

VLAN membership is determined by the physical switch port.

**Example**

- `Fa0/1` → VLAN 10
- `Fa0/2` → VLAN 20
- `Fa0/3` → VLAN 30

In this example, a device connected to `Fa0/1` becomes part of VLAN 10.

Port-based VLANs are considered static because VLAN membership is manually assigned to switch ports.

To change the VLAN to which a device belongs:

- change the VLAN configuration of the switch port

  or

- physically connect the device to a port assigned to another VLAN

#### MAC-Based VLAN

VLAN membership is determined using the device's MAC address.

`MAC AA:AA:AA...` → VLAN 10

Therefore, the device can remain assigned to the same VLAN even if it is connected to a different physical port, provided that the switch supports and is configured for MAC-based VLAN assignment.

This type of VLAN assignment can be implemented dynamically.

### Access Port

An access port normally belongs to one VLAN at a time.

It carries traffic for a single access VLAN rather than carrying traffic for multiple VLANs simultaneously.

#### Access Ports Connect End Devices

Access ports normally connect end devices.

**Example**

- PCs
- Laptops
- Printers
- Servers

Conceptually, devices are connected like:

`PC ── ACCESS PORT ── Switch`

Traffic on an access port is normally transmitted without an IEEE 802.1Q VLAN tag.

Because the port is already assigned to a specific VLAN, the switch knows which VLAN incoming traffic belongs to.

### Trunking

If VLANs need to extend across multiple switches, the connection between the switches must be able to carry traffic for those VLANs.

Without trunking, separate physical links could be required to carry different VLANs between switches.

To avoid this, we can use **trunking**.

#### Trunk Port

A trunk port can carry traffic for multiple VLANs over a single physical link.

![trunk](./img/Trunk.png)

**Access vs Trunk**

Access Port → One VLAN

Trunk Port → Multiple VLANs

#### VLAN Tagging

When one trunk carries traffic from multiple VLANs, the receiving switch needs to identify which VLAN each frame belongs to.

Therefore, trunk links commonly use **IEEE 802.1Q VLAN tagging**.

**Example**

![Tag](./img/Tag.png)

The VLAN tag identifies which VLAN the frame belongs to.

Trunk links are commonly used between switches and can also be used between a switch and a router or another Layer 3 device.

If a VLAN needs to extend across multiple switches, that VLAN must be configured and permitted on the relevant switches and trunk links.