# Data Flow

## Data Flow Outline in Network

![Topology](./img/Topology.png)

The network topology below will be used as an example to explain how data packets travel across a network.

![Dataflow](./img/DataFlow.png)

As we learned in `2.Protocol`, when data is transmitted, it moves down from Layer 7 to Layer 1 while additional protocol information is added at each layer.

In contrast, when data is received, it moves up from Layer 1 to Layer 7 while the relevant headers are processed and removed at each layer. 

## When PC 1 Sends Data to PC 3

![Sender](./img/Sender.png)

At the Application Layer, data is created and prepared for transmission.

If TCP is being used, PC1 and PC3 establish a connection through the **3-Way Handshake** before application data is transmitted.

The data then moves down to the Transport Layer, where source and destination port numbers are added.

Ports `0–1023` are Well-Known Ports, while client applications commonly use temporary **ephemeral ports**, often from the dynamic/private range `49152–65535`.

As the data moves through the Transport Layer and additional header information is added, it becomes a **segment**.

In the same way, the segment becomes a **packet**, **frame**, and finally **bits** as it moves down through the other layers and receives additional information such as IP and MAC addresses.

At the Network Layer, the packet contains the source IP address and destination IP address.

However, at the Data Link Layer, the frame contains the sender's MAC address and the MAC address of the **next hop**.

![MAC](./img/MAC.png)

If PC3 is located on a different network, PC1 does not send the frame directly to PC3's MAC address. Instead, PC1 sends the frame to the MAC address of its **default gateway**.

Finally, the frame is represented as bits and transmitted as physical signals.

## When Data Travels over Devices

![Flow1](./img/Flow1.png)

As shown in the picture, different network devices process the data at different layers.

![1](./img/1.png)

When the frame passes through a switch, the switch checks the **destination MAC address** and uses its MAC address table to forward the frame toward the appropriate port.

If the destination is on another network, this normally forwards the frame toward the router acting as the next hop.

When the frame arrives at the router, the router checks the destination MAC address.

If the frame is addressed to the router's network interface, the router processes the frame and passes the contained IP packet up to the Network Layer.

---

### Normal Forwarding

When the packet is processed at the Network Layer, the router can forward it toward the destination without changing the source or destination IP addresses.

This is normal IP forwarding.

**For Example**

Communication between different subnets can use normal forwarding when valid routes exist between them.

In this case, the source and destination IP addresses generally remain unchanged as the packet passes through routers.

Communication between hosts using globally routable public IP addresses can also use normal forwarding without NAT.

### NAT (Network Address Translation)



> **NAT**: A function that modifies source or destination IP address information in packets according to configured translation rules.

NAT is commonly used when devices using private IPv4 addresses communicate with the Internet.

NAT can also be used for incoming connections, such as **port forwarding**, where traffic sent to a public IP address and specific port is translated toward an internal private host.

If address translation is required, the router performs routing and NAT as part of processing the packet.

---

During normal forwarding, the router checks its routing table and determines the next hop.

The router removes the received Data Link Layer frame and creates a new frame for the next network segment.

![./2_1](./img/2_1.png)

The new frame normally contains:

- Source MAC → the MAC address of the router's outgoing interface
- Destination MAC → the MAC address of the next-hop device

The IP source and destination addresses normally remain unchanged.

![2_2](./img/2_2.png)

If NAT is also performed, the router may additionally modify an IP address or transport-layer port according to its NAT configuration.

For example, when a device using a private IP address accesses the Internet, the sender-side NAT router commonly translates:

- Source private IP → Public IP

The router then creates a new Layer 2 frame and forwards the packet toward the next hop.

![Flow2](./img/Flow2.png)

When the packet reaches the router connected to the receiver's network, the router processes the received frame and examines the destination IP address.

The router checks its routing table and determines that the destination network is reachable through one of its interfaces.

If the destination host is directly connected, the router determines the receiver's MAC address, for example through ARP in IPv4.

![3_1](./img/3_1.png)

It then creates a new frame:

- Source MAC → the router's outgoing interface MAC
- Destination MAC → the receiver's MAC

The packet is then transmitted to the receiver.

*If Destination NAT or port forwarding is configured on the receiver-side router, the destination IP address may be translated from the router's public IP address to the private IP address of an internal server. In ordinary routed communication without such NAT configuration, the router does not change the source IP address to its own private IP address.*

## When PC3 Receives Data

![Receiver](./img/Receiver.png)

When the data reaches PC3, it is decapsulated as it moves up through each network layer.

Each layer processes and removes its relevant header information until the original application data is delivered to the receiving application.

If a response is required, PC3 creates new data and performs the same encapsulation process in the opposite direction.