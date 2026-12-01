## Understanding Basic Network Concepts

Networking is about communicating. Computing devices can communicate across great distances if they have the right information and the communication is routed correctly.

### MAC Address

A number assigned by the manufacturer that is unique to the network interface card (NIC) of a device. It is a 12-digit hexadecimal number.

- View in a command prompt with ipconfig: shows MAC addresses and IP addresses for each ethernet adapter
- MAC address is listed as the physical address
- A virtual machine gets a virtual NIC with its own MAC address (example: VirtualBox)

### IP Address

Once a computer has a NIC, it can receive an IP (internet protocol) address. It works like a phone number for the computer. It is how every device connects to a network and communicates with other devices.

- Made up of four sets of numbers separated by dots
- Home devices usually have private IPs, which are addresses allocated for local networks

### Ports

An IP address gets information to the right device, but ports are also needed to communicate on. Ports can be virtual or physical connection points.

- Physical port: the actual jack where the cable plugs in (example: RJ45)
- Software port: tells the endpoint what specific service or process is being used
- Port 80 and port 443: web traffic coming into the browser
- 65,535 ports total
- Networking and cybersecurity jobs may need some memorized (53, 123, 80, 443)
- Exam: no need to memorize them

| Port Range | Type |
|---|---|
| 0-1023 | Assigned to specific services |
| 1024-65535 | Ephemeral ports, flexible and versatile, used for many things |

### Network Types

| Type | Details |
|---|---|
| P2P (peer-to-peer) | Type of LAN where each device is equal and shares resources; usually smaller, no server needed; likely your home network |
| LAN (local area network) | Small, local group of connected computers and devices (home, small business); technically no internet in that configuration |
| WAN (wide area network) | Communication with devices on different networks; example: company computers connecting from one country to another |
| Client-server | Type of network in a LAN environment; devices (clients) access resources and services from a central server in the same LAN; examples: file server, print server |

Proper routing of data to the right device is needed whether on a LAN or a WAN. It is done with networking devices: routers, switches, and modems.

---

## Understanding Network Hardware

### Cabling

The RJ45 cable connects devices together in a network. Current standards: Cat5, Cat6, Cat7 (with versions such as Cat5e). The only visible difference is the marking on the casing.

- Cat6 and Cat7: generally faster, more resistant to interference, support two-way communication
- Cat5: slower, supports only one-way communication
- Each new version usually brings better capabilities

### Making and Testing a Cable

Raw cable (example: a box of Cat5e) has no ends, so the length can be customized. This is useful when running new cable in an office.

- Equipment needed: crimpers and RJ45 ends
- Wires inside must be in the proper color order for communication to work: white/orange, orange, white/green, blue, white/blue, green, white/brown, brown
- No need to memorize the order
- Test the finished cable with a cable tester before running it through an office

### Main Networking Devices

| Device | Details |
|---|---|
| Modem | Modulator/demodulator; converts digital to analog and analog to digital; old dial-up modems connected one computer to the internet; used in home and corporate networks; connects the LAN to the WAN |
| Switch | Connects multiple devices on a LAN (computers, printers, servers); lets packets pass from device to device |
| Firewall | Deters bad network traffic like a wall deters fire; opens and closes specific ports to allow or disallow traffic in and out; uses an access control list (ACL) to define allowed traffic; big security feature, everyone should consider one; example: EdgeRouter X |
| Access point (AP) | Connects wifi devices to the wired network; carries the network to areas without cables |

---

## Going High Speed

### Internet Access Options

- Wired: plug the device into the wall, usually RJ-45
- Wireless: Wi-Fi, 802.11 spec
- Cellular: cell phone using the cellular telephone network

### Factors for Choosing a Connection

| Factor | Meaning |
|---|---|
| Mobility | How far you can travel and still access network resources |
| Availability | Probability that the system will be functional when you want it |
| Reliability | Quality of data received, plus error-checking and correcting capabilities |
| Throughput | Data transfer rate (how fast email downloads, how long a webpage takes to load) |
| Latency | Connection delay between a request and the response to it |
| Number of concurrent connections | Number of simultaneous users who can connect |
| Level of security | How resistant the connection is to internet-based attack |

Wired always beats wireless and cellular except for mobility, where cellular is king. Wired wins on availability, reliability, throughput, latency, number of connections, and security.

### SFP Connectors

RJ-45 connectors for Cat5 and Cat6 ethernet cable are only effective for a certain distance. SFP (small form factor pluggable) connectors are essential for going high speed.

- Connect fiber optic cabling to ethernet networks
- Span larger distances (example: one side of town to the other)
- Connect to the network switch and the fiber optic cable
- Make the transition from ethernet in the office to fiber going to the internet

### Scenarios

Downloading huge 4K video files at the same time: wired wins.

- Available: no signal loss or cloud cover
- Reliable: quality of data received
- Speed: up to 10 gigabits per second
- Lowest latency: no signal crossing the air that can be interfered with
- Scales up quickly: add another switch to connect more devices
- Secure: as long as no bad guy plugs into the network

Wireless (Wi-Fi) generally comes in second to wired, but the freedom to roam is nice.

Cellular: towers handle hundreds of users, mobility is the biggest benefit. Example: traveling to a gaming convention, cellular wins on the trip, Wi-Fi once you arrive.

---

## Practical (no notes needed)

- Wi-Fi setup
- Setting up and sharing printers
