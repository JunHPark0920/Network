# WLAN (Wireless Local Area Network)

![WLAN](./img/WLAN.png)

> **WLAN**: A local area network that allows devices to communicate wirelessly instead of using physical network cables.

> **Wireless Access Point**: A device that connects wireless clients to a local network.

> **Client**: A device connected to a wireless network.

A Wireless Access Point is not necessarily the same as a **Wi-Fi Router** or **Wireless Router**.

A typical wireless router used at home usually combines several functions, such as a router, switch, and wireless access point, into one device.

## Electromagnetic Wave

![Wave](./img/Wave.png)

> **Electromagnetic Wave**: A wave consisting of changing electric and magnetic fields that carries energy through space.

In WLANs, devices transmit data using electromagnetic waves, particularly radio waves.

The `2.4 GHz` and `5 GHz` frequency bands are commonly used for Wi-Fi.

Lower frequencies have longer wavelengths, while higher frequencies have shorter wavelengths.

In general, `2.4 GHz` signals can travel farther and penetrate obstacles more effectively than `5 GHz` signals.

On the other hand, `5 GHz` Wi-Fi usually provides more available spectrum and can use wider channels, which can allow higher throughput and experience less interference in many environments.

Therefore, the difference is not simply that `2.4 GHz = slow` and `5 GHz = fast`; network performance also depends on channel width, interference, signal strength, Wi-Fi standard, and network conditions.

![Band](./img/Band.png)

## Two Forms of WLAN

### Infrastructure

![Infra](./img/Infra.png)

In Infrastructure Mode, wireless clients communicate through a **Wireless Access Point**.

The access point provides connectivity between wireless clients and the rest of the network.

### Ad-Hoc

![Adhoc](./img/Adhoc.png)

In Ad-Hoc Mode, devices communicate directly with each other without using a wireless access point.

This method is generally suitable for small or temporary wireless networks.

## Wireless LAN Standards

Wireless LAN technology is standardised by the **IEEE (Institute of Electrical and Electronics Engineers)** under the IEEE 802.11 family of standards.

### Often Used Wireless LAN Standards

| Standard | Band | Maximum Theoretical Bit Rate | Advantage | Disadvantage |
|---|---|---:|---|---|
| 802.11a | 5 GHz | 54 Mbps | Less interference than the crowded 2.4 GHz band | Generally shorter range than 2.4 GHz |
| 802.11b | 2.4 GHz | 11 Mbps | Relatively good range | Low maximum bit rate |
| 802.11g | 2.4 GHz | 54 Mbps | Higher bit rate than 802.11b while using 2.4 GHz | More susceptible to interference in the crowded 2.4 GHz band |
| 802.11n | 2.4 GHz and 5 GHz | 600 Mbps | Supports higher throughput and both frequency bands | Performance can decrease in congested environments |
| 802.11ac | 5 GHz | About 7 Gbps | Very high theoretical throughput and wider channels | Generally shorter range than 2.4 GHz technologies |
| 802.11ax | 2.4 GHz, 5 GHz, and 6 GHz* | 9.6 Gbps | Improved efficiency and performance in dense environments | Performance still depends on distance, interference, and client capability |

As wireless technology develops, new standards are introduced and supported devices must use compatible standards.

Wireless clients commonly support multiple IEEE 802.11 standards for backward compatibility.

The Wireless Access Point and the client must support at least one compatible standard and frequency band in order to communicate.

## WLAN Communication

> **SSID (Service Set Identifier)**: A name used to identify a wireless network.

To connect to a WLAN, the client selects the SSID of the wireless network it wants to join.

The Wireless Access Point is configured with an SSID and advertises information about the wireless network to nearby clients.

### Process of Connection

1. The Wireless Access Point periodically transmits **Beacon Frames** to advertise information about the WLAN.

> **Beacon Frame**: A management frame periodically transmitted by an access point to announce the presence and information of a wireless network.

2. The client discovers available wireless networks through beacon frames or by actively searching for them.
3. The client selects the desired SSID and communicates with the corresponding access point.
4. The client and access point perform the required authentication process.
5. The client sends an association request to the access point.
6. The access point accepts the association if the connection requirements are satisfied.

## Channel

If multiple access points operate within a small area, radio interference can occur.

Wi-Fi frequency bands are divided into smaller frequency ranges called **channels**, allowing access points to operate on different portions of the available spectrum.

![Channel](./img/Channel.png)

As shown in the picture, neighbouring channels in the 2.4 GHz band have centre frequencies separated by 5 MHz.

However, each channel occupies approximately 22 MHz of frequency range in this example.

Therefore, neighbouring channels overlap with each other.

If two nearby access points use overlapping channels, signal interference can occur.

![Safe](./img/Safe.jpg)

If nearby access points use sufficiently separated channels, frequency overlap can be avoided or reduced.

However, even if two access points use different channel numbers, interference can still occur when their frequency ranges overlap.