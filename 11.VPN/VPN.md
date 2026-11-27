# VPN

> **VPN (Virtual Private Network)**: A technology that creates a protected communication path for private traffic across a public network such as the Internet.

A VPN allows devices or networks to communicate through an encrypted or protected connection even when the underlying network is public.

## Tunneling

Many lecturers explain tunneling by comparing it to a tunnel built through a public road.

However, this description can be quite ambiguous.

When a device uses a VPN, the original packet is encapsulated inside another packet whose destination is the VPN endpoint.

Depending on the VPN technology being used, the original data can also be encrypted.

From the perspective of intermediary devices such as ISPs, the visible destination is generally the VPN endpoint rather than the final destination of the original traffic.

Therefore, intermediary devices can usually see that the user is communicating with a VPN server, but they cannot normally inspect the encrypted contents of the VPN tunnel.

After the traffic reaches the VPN server, the VPN server processes the encapsulated traffic and forwards it toward the original destination.

This process is called **tunneling** because the original traffic is carried inside another protected communication path across the public network.

## Two Types of VPN

| Type | IPSec VPN | SSL/TLS VPN |
|---|---|---|
| Main Layer | Primarily Layer 3 | Primarily higher layers |
| Protection | Protects IP packets | Protects application or transport traffic using TLS |
| Common Method | VPN client or network gateway | VPN client or web browser, depending on implementation |
| Common Use | Site-to-site VPN, remote-access VPN | Remote-access VPN, application access |