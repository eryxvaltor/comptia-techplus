## Networks and Connections

A network connects computer systems together, whether within an office or to the global internet.

| Network | Details |
|---|---| 
| LAN (local area network) | Connects devices in the same building so they can talk to each other and to servers, printers, and other devices in the office |
| WAN (wide area network) | Connects offices in different locations and connects us to the internet; a LAN connected to a WAN becomes part of the global internet |

### Wired Connections

An Ethernet cable runs from the computer to a network jack in the wall. Behind the wall plate, more cables run back to switches and other network devices.

- RJ45 connector: industry standard plug on Ethernet cables; also called an 8 pin connector
- It has 8 copper pins, and the cable has 8 small wires inside, each connecting to one pin
- Crimpers: special tools that install RJ45 connectors onto cables
- Cable tester: specialized tool to check that a cable works properly
- SFP (small form factor pluggable) modules: connect fiber optic cables to network devices; plug into a network switch or router; for high-speed transmission over large distances or fast transfer rates copper can't handle
- Wired networks have very high speed, but need physical cables between devices

### Wireless Connections

| Technology | Details |
|---|---|
| Wi-Fi | Wireless LANs for smartphones, laptops, and other devices anywhere in a home or office; also called 802.11x networks (based on the 802.11x standard) |
| Bluetooth | Wireless headsets, phones to cars for hands-free; range about 30 ft or 10 m |
| NFC (near field communication) | Extremely short range, devices must be no more than a couple of inches apart; used for wireless payments and building access control |

Bluetooth and NFC are not general purpose networks, but are useful for short range applications.

### Client-Server Model

A centralized approach where a server provides resources and services to client devices. Clients (computers or mobile devices) request information or services, and the server responds. It is fundamental to much of the internet and many local networks (email, file sharing, web browsing).

Example, a website: the web server holds the content and answers requests (server); the user's web browser presents the data (client).

---

## Internet Connection Types

An internet connection is bought from an ISP (internet service provider). The connection type determines the speed. All connections today are broadband: always on and much faster than dial-up, but not all broadband is equal.

| Type | Details |
|---|---|
| Dial-up | Old modems placed phone calls over copper telephone lines and sent data as sounds; very slow; example: 300 bits per second is about 38 characters per second (8 bits = 1 byte = 1 character) |
| DSL (digital subscriber line) | Uses a DSL modem over copper telephone lines; always on, no dialing; speeds in megabits per second; found in homes and some small businesses; uses phone wires already installed |
| Cable | Uses coaxial cable (cable television lines); cable modem converts digital signals to analog signals for copper wires; very high speeds; service for homes and businesses |
| Fiber optic | Fastest; strands of glass; the modem contains a laser that converts the digital signal into pulses of light; potential speed approaches the speed of light; ISPs routinely offer multi-gigabit connections |
| Cellular | Best for mobile users; 5G up to 20 gigabits per second, available in most metropolitan areas; 4G about 14 megabits per second, more widely available; usually inexpensive through normal cellular providers |
| Fixed wireless | Home users in remote locations; point to point using RF (radio frequency); antenna on the building pointed directly at the ISP's antenna; area must offer the service |
| Satellite | Very remote locations, almost anywhere on the planet; once expensive and slow; Starlink offers about 100 megabits at a reasonable price; use expected to keep growing |

---

## TCP/IP

TCP/IP is the protocol that runs the internet and basically every LAN. It has two parts: Transmission Control Protocol (TCP) and Internet Protocol (IP).

### IP (Internet Protocol)

- Responsible for routing information over the network
- Used on the internet and on local area networks
- Assigns each computer its own IP address
- Breaks data into small pieces called packets, each a few kilobytes
- A large file becomes thousands of small packets

Why packets:

- Reliability: if one packet fails, only that small packet is re-sent, not the whole transmission
- Prevents clogging: many small cars flow smoothly on a city street, a mile-long freight train would block it
- IP breaks a file into packets and puts them back together at the other side

### TCP (Transmission Control Protocol)

- Sets up connections between systems
- Tracks the packets being sent
- If a packet is lost or damaged, requests that the sender transmit a replacement

Exam: no need to know more details of TCP/IP.

---

## Network Addressing

Each computer has two addresses: an IP address and a MAC address.

### IP Address

The internet needs an addressing scheme, like phone numbers or street addresses.

- Dotted quad notation: 4 numbers separated by periods
- Each number ranges from 0 to 255 because each is one byte (8 bits)
- The whole address is 4 bytes
- Uniquely identifies a system on the network
- Directly connected to the internet: the address must not be used by any other system in the world
- Private networks (home, office): use private IP addresses that can be reused on other networks; the router or firewall translates them to public IP addresses for internet communication
- Every communication uses two addresses: source (sender) and destination (receiver); they swap as systems send packets back and forth

| Assignment | Details |
|---|---|
| Static | Manually set in the system's settings; you must choose a unique address within the network's range |
| Dynamic (DHCP) | Dynamic host configuration protocol; configure a pool of IP addresses, and DHCP automatically assigns them to systems as they join the network |

Servers typically use static addresses. End user devices typically use dynamic addresses.

### MAC Address

Media Access Control address. It is how computers communicate with their immediate neighbors on a network. Directly connected systems use these addresses to transfer data.

- Assigned to the network interface by the manufacturer and generally never changes
- Moving to another network: the MAC address stays the same, the IP address changes
- Written in hexadecimal (digits 0-9 and letters A-F)
- 12 hexadecimal digits: first six identify the manufacturer, next six are a unique identifier assigned by the manufacturer
- Assigned to one device at the factory and should never be reused

### Network Ports

A port is a location on a system associated with a specific application. Apartment building analogy: the IP address is the street address of the building, the port is the apartment number that guides traffic to the right application.

- Port numbers range from 0 to 65,535

| Range | Name | Details |
|---|---|---|
| 0-1023 | Well-known ports | Reserved for common applications, assigned by internet authorities; example: web servers use port 80, secure web servers use port 443 |
| 1024-49,151 | Registered ports | Vendors register their applications; examples: Microsoft SQL Server uses 1433, Oracle uses 1521 |
| Above 49,151 | Dynamic ports | Used by applications on a temporary basis |

---

## Identifying Valid IP Addresses

Exam questions may ask which IP address is valid for a host. Use process of elimination with three rules.

| Rule | Details |
|---|---|
| No value above 255 | Any number greater than 255 makes the address invalid |
| First value is not 127 | 127.x.x.x is reserved for loopback addresses, which always reference the local system; most common is 127.0.0.1 (system talks to itself) |
| First value not higher than 223 | 224-239 are multicast addresses (send to many systems at once); 240-255 are reserved for experimental use; none should be assigned to individual systems |

Practice question: which is a valid host address? The option with 272 fails the first rule, the option starting with 127 fails the second, the option with a first value above 223 fails the third, leaving 183.103.222.2.

Read the question carefully: it may ask for the valid address or the invalid address.

---

## DNS (Domain Name System)

People can't memorize the IP address of every web server, so DNS lets them use recognizable names instead. DNS servers translate names (example: www.certmike.com) into IP addresses (example: 54.174.107.98).

How a lookup works:

- When you connect to a network, it gives your computer the IP address of a local DNS server
- You type a website name; your computer asks the local DNS server for the IP address
- If the server knows, it responds and the browser connects using the IP address
- If not, it contacts other DNS servers to find the answer, then responds to you

DNS is hierarchical. Organizations that own domain names designate DNS servers as the responsible source for their domain. A local DNS server asks a series of questions that lead to the definitive answer from the server responsible for the domain.

---

## Network Devices

| Device | Details |
|---|---|
| Switch | Connects all devices on a local area network; cables from wall jacks run to a switch in a nearby technology closet; uses MAC addresses to send traffic to the correct port, back through the right wire to the computer |
| Router | At the core of the network; all switches connect back to it; manages traffic headed to the organization's switches and to and from the internet; carries traffic between local networks and the internet using IP addresses |
| Firewall | Provides security; sits between two or more networks and monitors connection attempts crossing between them; rules describe allowed connections; anything not specifically allowed is blocked; most common example is a border firewall between the internal network and the internet |

---

## Wi-Fi Standards

Wi-Fi is a set of standards governed by the IEEE (Institute of Electrical and Electronics Engineers). A standard is essential so any Wi-Fi device works with any Wi-Fi network anywhere in the world.

- Wi-Fi replaces the wires of wired networks with radio transmitters and receivers
- Every Wi-Fi device has a radio transceiver (a small chip and an antenna)
- Wireless access point: connects the wireless network to a wired network; powerful antennas, transmitters, and receivers broadcast Wi-Fi over large areas; connected by cable to the wired network
- Wireless devices can then talk to each other and to wired devices and systems anywhere on the internet

### Frequency Ranges

| Frequency | Details |
|---|---|
| 2.4 GHz | Longer range, slower speeds |
| 5 GHz | Higher speeds, reduced range |
| 6 GHz | Even higher speeds, less prone to interference, similar or slightly reduced coverage compared to 5 GHz |

Choosing a frequency is a trade-off between speed and range. 5 or 6 GHz needs more access points since each covers a smaller area.

### 802.11 Versions

| Version | Details |
|---|---|
| 802.11 (1997) | Up to 2 Mbps, 2.4 GHz |
| 802.11n (2009) | 600 Mbps; uses MIMO (multiple input, multiple output) antennas; 2.4 and 5 GHz |
| 802.11ac | Over 1 Gbps; 5 GHz |
| 802.11ax | Up to 5.4 Gbps; 5 and 6 GHz; Wi-Fi 6 when run on 5 GHz, Wi-Fi 6E when run on 6 GHz |

Exam: know the maximum speeds and frequency ranges.

Wi-Fi signals are radio transmissions that anyone with a suitable antenna and receiver can pick up. They travel in many directions, so administrators must protect against eavesdropping attacks.

---

## Wireless Signal Propagation

Building materials, antenna placement, power levels, and other characteristics change how wireless signals travel.

- Attenuation: weakening of radio signals by office conditions; limits the range of wireless networks

### Antennas

| Type | Details |
|---|---|
| Omnidirectional | Transmits in a spherical, doughnut-shaped pattern; the short stubby antennas on access points (rubber ducks) |
| Directional | Points the signal in one direction, such as a point to point network between two buildings; focuses power to greatly increase range |
| Beam forming | New technology in 802.11ac; access point with multiple antennas detects a device's location and steers the signal toward it; works like a virtual directional antenna |

### Placement and Troubleshooting

- Placing antennas and access points is a specialized area of networking
- Goal: prevent dead spots while keeping adjacent access points from interfering with each other
- Site survey: specialized hardware and software measure signal strength to place access points for best coverage
- Heat map: graphic showing areas of strong coverage and areas needing improvement; may also show areas where electromagnetic interference disrupts the network
- Channels: different radio frequencies supported by Wi-Fi; change channels to avoid overlapping with nearby businesses
- EMI (electromagnetic interference) sources: radio transmitters, baby monitors, microwave ovens; track down and eliminate them while troubleshooting
- Power levels: adjust the power each access point transmits to tweak coverage and prevent interference; manually or automatically by wireless controllers

---

## Application Protocols

TCP and IP combine with protocols specific to the activity the user is doing.

| Protocol | Purpose | Details |
|---|---|---|
| HTTP | Websites | Browser opens a TCP/IP connection to the web server; server sends all the page elements; not secure, information is unencrypted |
| HTTPS | Secure websites | Adds encryption to web connections to prevent eavesdropping |
| SMTP | Sending email | Simple Mail Transfer Protocol; transfers messages from one server to another; clients also use it to send messages to their mail server; secure version: SMTPS |
| POP3 | Receiving email | Post Office Protocol; older; downloads new messages to your computer and deletes them from the server, so email lives only on your computer; secure version: POP3 over TLS |
| IMAP | Receiving email | Internet Message Access Protocol; modern; emails stay on the server and the client accesses them each connection, so you can reach email from any device; secure version: IMAPS |
| FTP | File transfer | File Transfer Protocol; original file transfer protocol; no security features |
| SFTP | Secure file transfer | Secure File Transfer Protocol; adds encryption |
| FTPS | Secure file transfer | File Transfer Protocol Secure; adds encryption |
| SSH | Remote administration | Secure Shell; protocol and tool for an administrative connection to a remote server using a command line interface; built in to most common operating systems |

### How Email Works

- You send a message from your computer to your email server
- The server checks whether the recipient has an account on it; if yes, it places the message in the inbox
- If not, it looks up the correct email server for the address and transfers the message there
- Web-based client (example: Gmail): HTTPS for both sending and receiving
- Traditional client (example: Microsoft Outlook): POP3 or IMAP to receive, SMTP to send

All the email protocols have secure and insecure versions. The secure versions add encryption.

Exam: be familiar with all of these protocols and their purposes.
