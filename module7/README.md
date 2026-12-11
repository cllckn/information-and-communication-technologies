# Module 7: Computer Networks

<!-- TOC -->
* [Module 7: Computer Networks](#module-7-computer-networks)
* [Network Basics](#network-basics)
* [Network Protocol & Layered Architecture](#network-protocol--layered-architecture)
  * [Peer-to-Peer Communication](#peer-to-peer-communication)
* [OSI & TCP/IP Models](#osi--tcpip-models)
  * [OSI Model (7 Layers)](#osi-model-7-layers)
  * [TCP/IP Model (4 Layers)](#tcpip-model-4-layers)
  * [OSI Model and Common Networking Protocols and Technologies](#osi-model-and-common-networking-protocols-and-technologies)
    * [Layer 7 – Application](#layer-7--application)
    * [Layer 6 – Presentation](#layer-6--presentation)
    * [Layer 5 – Session](#layer-5--session)
    * [Layer 4 – Transport](#layer-4--transport)
    * [Layer 3 – Network](#layer-3--network)
    * [Layer 2 – Data Link](#layer-2--data-link)
    * [Layer 1 – Physical](#layer-1--physical)
* [Packet Switching in the TCP/IP Protocol](#packet-switching-in-the-tcpip-protocol)
* [Encapsulation of Data in the TCP/IP Model (Data → Segment → Packet → Frame)](#encapsulation-of-data-in-the-tcpip-model-data--segment--packet--frame)
* [IP Addressing, DNS, Ports, and Sockets](#ip-addressing-dns-ports-and-sockets)
* [Client-Server Architecture](#client-server-architecture)
* [Network Devices & Services in a Typical Network Infrastructure](#network-devices--services-in-a-typical-network-infrastructure)
  * [Firewall](#firewall)
  * [**NAT (Network Address Translation)**](#nat-network-address-translation)
  * [**IPS / IDS (Intrusion Prevention / Detection System)**](#ips--ids-intrusion-prevention--detection-system)
  * [**Router**](#router)
  * [**Switch**](#switch)
  * [**Wireless Controller (WLC)**](#wireless-controller-wlc)
  * [**Access Point (AP)**](#access-point-ap)
  * [Reverse Proxy / Load Balancer](#reverse-proxy--load-balancer)
  * [Web Server (DMZ Zone)](#web-server-dmz-zone)
  * [Application Server (Secure/Internal Zone)](#application-server-secureinternal-zone)
  * [Database Server (Secure/Internal Zone)](#database-server-secureinternal-zone)
  * [Network Zones](#network-zones)
* [Common Networking Tools](#common-networking-tools)
* [Hands-on Exercises 1](#hands-on-exercises-1)
<!-- TOC -->


# Network Basics

A computer network is a collection of interconnected devices that **communicate and share resources**.

These resources include **data, applications**, and **hardware** such as printers, storage, and servers.

![Network Basics](../resources/images/network-basics.png)

**Types of Networks:**

- **LAN (Local Area Network):**  
  Covers a small geographic area such as a home, school, or office.

- **WAN (Wide Area Network):**  
  Covers large geographic areas, often connecting multiple LANs together.

- **Internet:**  
  The global system of interconnected private, public, academic, and government networks that communicate using the Internet Protocol Suite (TCP/IP).

---

# Network Protocol & Layered Architecture

In data communication, **a protocol is a set of rules that governs data exchange between devices** in a network.

It defines what, when, and how information is exchanged.

Data communication involves various functions, such as connection establishment, error detection and recovery, routing, flow control, and synchronization. These functions are handled by different protocols operating at different layers of the network architecture.

Layered architecture breaks network communication down into smaller, well-defined layers. Each layer can be designed, implemented, and maintained independently, provided its interfaces remain compatible.

A network protocol architecture is organized as a stack of layers. Each layer performs specific functions, provides services to the layer above it, and uses services provided by the layer below it.

The lower layer provides services to the upper layer.

For example, in the OSI model, Layer 3 (Network Layer) provides services to Layer 4 (Transport Layer), including logical addressing and routing, enabling data to be delivered across interconnected networks.

## Peer-to-Peer Communication

On both the sender and receiver sides, each layer communicates logically with its corresponding (peer) layer on the remote device using a common protocol.

Although peer layers communicate logically, actual data transmission takes place through the lower layers of the protocol stack.

When mapping the TCP/IP protocol suite to the OSI model, the following protocols provide examples of peer-layer communication:

- **Transport ↔ Transport:** TCP / UDP
- **Internet ↔ Internet:** IP
- **Network Access ↔ Network Access:** Ethernet / Wi-Fi (MAC addressing and media access)
- **Physical transmission:** Electrical, optical, or wireless signals

**Note:** Transport-layer and Internet-layer communication operate end-to-end, whereas data-link communication generally takes place over individual network links (hop by hop).

---

# OSI & TCP/IP Models

The **OSI (Open Systems Interconnection) model** is a conceptual reference model used to understand, describe, and design network architectures.

It provides a standardized framework for organizing network communication into layers, independent of the underlying hardware and software implementations.

The OSI model consists of seven distinct but related layers, each responsible for specific communication tasks.

Peer layers on the sender and receiver sides use the same protocol to exchange data logically.

## OSI Model (7 Layers)

1. **Application** – Provides network services to application programs (e.g., HTTP, FTP).
2. **Presentation** – Handles data format translation, encryption and decryption, and data compression.
3. **Session** – Establishes, manages, and terminates communication sessions between systems.
4. **Transport** – Provides end-to-end communication between applications running on different hosts. Supports reliable delivery (TCP) or connectionless, best-effort delivery (UDP), as well as flow control where supported.
5. **Network** – Handles logical addressing and routing of packets (e.g., IP).
6. **Data Link** – Manages framing, physical addressing (MAC), and error detection (e.g., Ethernet).
7. **Physical** – Transmits raw bits over the physical medium (cables, fiber, radio signals).

## TCP/IP Model (4 Layers)

The **TCP/IP model** describes the architecture of the Internet Protocol Suite, which is the foundation of Internet communication.

1. **Application** – Corresponds to the OSI **Application, Presentation, and Session** layers. Provides network services and application-level communication.
2. **Transport** – Corresponds to the OSI **Transport** layer. Provides process-to-process communication using port numbers and end-to-end data delivery (TCP/UDP).
3. **Internet** – Corresponds to the OSI **Network** layer. Performs logical addressing and routing (IP).
4. **Network Access** – Corresponds to the OSI **Data Link and Physical** layers. Handles framing, MAC addressing, media access, and physical transmission.

## OSI Model and Common Networking Protocols and Technologies

![OSI and TCP/IP](../resources/images/osi-tcpip.png)

### Layer 7 – Application

- Allows application programs to access network services.
- **HTTP / HTTPS** – Provide web communication between clients and web servers (HTTPS uses TLS to secure communication).
- **FTP** – Transfers files between client and server systems.
- **DNS** – Resolves domain names into IP addresses and provides other domain-related information.
- **SMTP / POP3 / IMAP** – Support sending, retrieving, and managing email messages.
- **Telnet** – Provides remote terminal access (unencrypted).
- **SSH** – Enables secure remote login and command execution.
- **RTP / RTSP / SIP** – Support real-time multimedia communication. RTP transports audio/video data, RTSP controls streaming sessions, and SIP establishes, manages, and terminates communication sessions.

### Layer 6 – Presentation

- Handles data representation, format translation, encryption, and compression before transmission.
- **Data Formats** – JPEG, MPEG, ASCII, Unicode.
- **Encryption** – TLS provides encryption for application communication, although it does not map exclusively to the OSI Presentation layer.
- **Compression** – gzip, deflate.

### Layer 5 – Session

- Establishes, manages, and terminates communication sessions between systems.
- **SIP / RTSP** – Provide session establishment and management for multimedia communication. These are application-layer protocols in the TCP/IP architecture.
- **PPTP** – Point-to-Point Tunneling Protocol, used for VPN tunneling.
- **NetBIOS Session Service / RPC** – Provide session-oriented communication or remote procedure call mechanisms.

**Note:** The OSI Presentation and Session layers are conceptual layers. In the TCP/IP architecture, their functions are generally implemented within application protocols and supporting libraries rather than as separate protocol layers.

### Layer 4 – Transport

- Provides process-to-process communication using port numbers.
- **TCP** – Provides reliable, ordered, and error-checked data transmission. Uses acknowledgments and retransmissions to recover from packet loss.
- **UDP** – Enables connectionless, best-effort data transmission with low overhead. It does not guarantee delivery, ordering, or retransmission.

### Layer 3 – Network

- Handles logical addressing and routing of data packets.
- **IP (IPv4 / IPv6)** – Provides logical addressing and packet forwarding across interconnected networks.
- **ICMP** – Sends error and diagnostic messages between network devices.
- **Routing Protocols (OSPF, RIP, BGP)** – Exchange routing information and help determine the paths used for packet delivery.

### Layer 2 – Data Link

- Handles MAC addressing, framing, media access, and error detection.
- **Ethernet / Wi-Fi (IEEE 802.11) / PPP / Frame Relay** – Provide data-link communication mechanisms, including framing and error detection. Ethernet and Wi-Fi also use MAC addressing.
- **ARP** – Resolves IPv4 addresses into corresponding MAC addresses on a local network.
- **IPv6 Neighbor Discovery (NDP)** – Performs address resolution and other neighbor-related functions in IPv6 networks.

### Layer 1 – Physical

- Handles the transmission of data bits over the physical medium.
- **Coaxial Cable / Fiber Optic / Twisted Pair** – Physical media that carry electrical or optical signals.
- **Air (Wireless Medium)** – Used by Wi-Fi for radio-wave transmission of data.
- **Signaling and Bit Transmission** – Convert digital data into physical signals for communication.

---

# Packet Switching in the TCP/IP Protocol

In the **TCP/IP protocol suite**, network communication commonly uses a method called **packet switching**.

Instead of sending an entire message as a single continuous transmission, data is divided into smaller units called **packets** at the network layer.

Each IP packet is forwarded independently across the network and may take a different route to reach its destination.

At each router, an incoming packet is received, temporarily stored (buffered), and forwarded to the next hop toward its destination. This process is known as **store-and-forward packet switching**.

The path packets follow is determined by routing decisions based on routing tables. Routing protocols (such as RIP, OSPF, and BGP) exchange routing information to help routers build and maintain these tables. The selected paths depend on routing metrics, network topology, and routing policies.

When packets arrive at the destination, the receiving device processes them according to the corresponding protocol. For example, TCP reassembles received segments into the original byte stream and ensures that data is delivered in the correct order.

This method provides several advantages:

- **Efficiency:** Network bandwidth is shared among multiple communication flows, allowing network resources to be used efficiently.
- **Reliability:** Protocols such as TCP detect missing data and retransmit lost segments when necessary.
- **Fault Tolerance:** Alternative routes may be used if a network path or router becomes unavailable.

Packet switching is the foundation of **modern Internet communication**, enabling scalable and flexible data transfer between billions of connected devices.

![Packet Switching](../resources/tcp-ip-packet-switching.png)

---

# Encapsulation of Data in the TCP/IP Model (Data → Segment → Packet → Frame)

As data moves through the TCP/IP layers, each layer adds its own control information, typically in the form of headers. This process is called **encapsulation**.

The Network Access layer also adds a trailer to the frame, which commonly contains error-detection information (such as the Frame Check Sequence in Ethernet).

When data is sent:

- **Application Layer:** Generates the original `data` (e.g., an HTTP request).
- **Transport Layer:** Adds source and destination port numbers for process-level communication. TCP divides the application data stream into segments, while UDP encapsulates application data into datagrams.
- **Internet Layer:** Encapsulates each transport-layer segment or datagram into an IP `packet` by adding source and destination IP addresses for routing across networks.
- **Network Access Layer:** Encapsulates IP packets into `frames` by adding link-layer addressing and error-detection information.
- **Physical transmission:** The frame is transmitted over the physical medium as electrical signals (copper cables), optical signals (fiber), or radio signals (wireless).

When data is received, the reverse process, called **decapsulation**, occurs. Each layer processes its corresponding header (and trailer, where applicable) and passes the extracted data to the layer above it.

![Data Encapsulation](../resources/tcp-ip-data-encapsulation.png)

---

# IP Addressing, DNS, Ports, and Sockets

- **IP Address:** A logical identifier assigned to a network interface, used to identify and communicate with devices across IP networks.
  - **IPv4:** Uses 32-bit addresses (e.g., `192.168.0.1`), providing approximately 4.3 billion possible addresses.
  - **IPv6:** Uses 128-bit addresses, providing a vastly larger address space than IPv4.

- **DNS (Domain Name System):** Translates domain names (such as `www.example.com`) into IP addresses. It can also provide other information through different DNS record types.

- **Port Numbers:** Identify specific application services or communication endpoints on a device (e.g., TCP port 80 for HTTP, TCP port 443 for HTTPS, and TCP port 25 for SMTP).

- **Socket:** A communication endpoint associated with a transport protocol, IP address, and port number. For example, `192.168.1.10:8080` represents an IP address and port combination. A TCP connection is uniquely identified by the protocol and the source and destination IP addresses and port numbers.

![Port Addressing](../resources/port-socket-address.png)

---

# Client-Server Architecture

In most network applications, communication follows a **client-server model**:

- The **client** sends a request (e.g., a web browser requesting a webpage).
- The **server** processes the request and sends back a response (e.g., a web server sending webpage data).

This model forms the foundation of many Internet applications, including email, file sharing, and web browsing.

![Client Server Architecture](../resources/client-server.png)

---

# Network Devices & Services in a Typical Network Infrastructure

This section introduces the core network devices, services, and security mechanisms commonly found in a typical network infrastructure.

![Modern Network Infrastructure](../resources/example-network-topology-diagram.png)

## Firewall

A network security system that **monitors and controls incoming and outgoing network traffic** based on predefined security rules.

**Functions:**

- Acts as a security barrier between **trusted internal** and **untrusted external** networks.
- Implements access-control policies using rule sets.
- Performs **stateful inspection** (tracks the state of network connections).
- Blocks unauthorized access and traffic that violates security policies.

**Example Rule:**  
Allow HTTP/HTTPS traffic to the DMZ, while denying other inbound traffic.

```bash
sudo ufw allow OpenSSH                 # Allow incoming SSH connections
sudo ufw enable                        # Enable the firewall
sudo ufw allow 80/tcp                  # Allow HTTP traffic
sudo ufw allow 443/tcp                 # Allow HTTPS traffic
sudo ufw allow 3000/tcp                # Allow TCP traffic on port 3000
sudo ufw allow 3005/tcp                # Allow TCP traffic on port 3005
sudo ufw status                        # Display current firewall status and rules

# Allow only this IP address to access PostgreSQL over TCP
sudo ufw allow from 176.106.98.12 to any port 5432 proto tcp

sudo ufw status numbered               # List rules with index numbers
sudo ufw delete 4                      # Delete rule number 4

sudo ufw deny 22/tcp                   # Block incoming SSH connections
sudo ufw disable                       # Disable the firewall
```

## **NAT (Network Address Translation)**

Network Address Translation (NAT) is a technique used by routers and firewalls to **modify IP addresses** in packet
headers during transit **to manage address spaces**.

***It allows multiple devices on a private network to share a single
public IP address and also adds a basic layer of security by hiding internal addresses.***

**Types:**
- **SNAT (Source NAT):** Converts private → public IP for outbound traffic
- **DNAT (Destination NAT):** Converts public → private IP for inbound traffic
- **PAT (Port Address Translation):** Multiple devices share a single public IP via port mapping


**Example Flow in a router:**  
`Internal: 192.168.10.50:54321 → NAT → External: 203.0.113.10:62001`

1. The internal device (192.168.10.50) sends a request from source port 54321.
2. The router replaces the private IP and port with its public IP (203.0.113.10) and a new port (62001).
3. The router stores the mapping in its NAT table:
   `192.168.10.50:54321 ↔ 203.0.113.10:62001`
4. When a reply arrives at 203.0.113.10:62001, the router checks the table.
5. The router forwards the response back to 192.168.10.50:54321.


***NAT is not performed by a standard switch, wireless controller, or wireless access point.
NAT requires Layer 3/4 processing and is typically handled by a router or firewall. Some advanced or multilayer devices
(Layer 3 (multilayer) switches, Wi-Fi routers(AP))may support NAT, but in that case, they are acting as routers, not
just switches or access devices.***

## **IPS / IDS (Intrusion Prevention / Detection System)**

IPS/IDS are security systems that monitor network traffic to detect (IDS) or detect and block (IPS)
malicious activity and policy violations.

**Differences:**
- **IDS:** Detects and alerts on suspicious activity
- **IPS:** Detects and blocks malicious traffic in real time

**Detection Methods:**
- Signature-based
- Anomaly-based
- Policy-based

***An IDS only monitors and alerts, while an IPS can actively control both incoming and outgoing traffic
to prevent malicious activity.***

## **Router**

Router is a network device that connects multiple networks and forwards data packets between them based on IP addresses.

Connects devices in **different broadcast domains**.

***A broadcast domain is the portion of a network in which a broadcast packet is received by all devices at
Layer 2 (Data Link layer).***


**Functions:**
- Interconnects subnets or VLANs
- Makes routing decisions (based on routing tables)
- Uses routing protocols (e.g., **OSPF**, **BGP**)
- Provides **Quality of Service (QoS)** for prioritizing traffic


## **Switch**

Connects devices within the same local network (Layer 2). Connects devices in the **same broadcast domain**

**Types:**
- **Access Switch:** Connects end devices (PCs, printers)
- **Core Switch:** High-speed backbone interconnect
- **Layer 3 Switch:** Performs limited routing between VLANs

**Functions:**
- MAC address learning and frame forwarding
- VLAN segmentation

***A switch connects devices within the same broadcast domain (same LAN or VLAN), while a router connects devices in
different broadcast domains (different networks/subnets) and does not forward broadcast traffic by default.***

## **Wireless Controller (WLC)**

Manages and controls multiple wireless access points from a central interface.

**Functions:**
- Configures and updates APs
- Manages authentication and client roaming
- Enforces wireless security (WPA2/WPA3)
- Provides centralized monitoring and reporting



## **Access Point (AP)**

Allows wireless devices to connect to a wired network.

**Functions:**
- Construct Wi-Fi networks (SSIDs)
- Converts radio signals ↔ Ethernet frames
- Handles user authentication and encryption


## Reverse Proxy / Load Balancer

Stands between external clients and internal web servers to improve **performance, scalability, and security**.

Functions:
- **Load Balancing**: Distributes traffic among multiple web servers
- **SSL/TLS Termination**: Handles HTTPS encryption/decryption
- **Caching & Compression**: Improves response time
- **Web Application Firewall (WAF)**: Filters malicious traffic (SQLi, XSS, etc.)
- **Request Routing**: Routes traffic based on URL, headers, or host

Example Flow:
User → Reverse Proxy → [Web Server 1 | Web Server 2 | Web Server 3]

> Common tools: NGINX, HAProxy, Cloudflare, etc.



## Web Server (DMZ Zone)

Serves client web content (HTML/CSS/JS and requests for backend).

Common Software:
- Apache
- NGINX

Functions:
- Serves static content
- Forwards dynamic requests to App Server
- Performs minimal processing
- No direct database access (best practice)

Security Notes:
- Hardened OS
- No sensitive data stored
- Only required ports are open (80/443)
- Logs forwarded to SIEM/monitoring



## Application Server (Secure/Internal Zone)

Executes backend / business logic.

Common Platforms:
- Tomcat (Java)
- Node.js
- Django / Flask (Python)
- ...

Functions:
- Runs business logic
- Validates users and sessions
- Processes transactions
- Communicates with database
- Handles APIs

Security Notes:
- Not accessible directly from the Internet
- Only accessible from Web Servers
- Authentication & authorization enforced



## Database Server (Secure/Internal Zone)

Stores all structured/critical data.

Common Systems:
- PostgreSQL
- MariaDB
- MongoDB
- Redis
- Cassandra
- ...

Functions:
- Data storage
- Query execution
- Backups & replication
- High-availability clustering

Security Notes:
- Accessible only by Application Servers
- Strong authentication & encryption
- Regular auditing & backup



## Network Zones

a) DMZ (Demilitarized Zone)

Public-facing systems are placed in the DMZ (Demilitarized Zone) to protect the internal network from external threats.

**Contains:**
- Reverse Proxy / Load Balancer
- Web Servers
- Optional Mail / VPN Gateways

**Characteristics:**
- Accessible from Internet
- Limited access to internal networks
- Monitored continuously


b) Internal Network (Secure Zone)

Contains trusted and sensitive systems.

**Examples:**
- Application Servers
- Database Servers
- File Servers
- Domain Controllers

**Characteristics:**
- Cannot be accessed directly from Internet
- Only specific traffic allowed from DMZ


# Common Networking Tools

Modern software applications frequently communicate with other components and services over networks, including web 
servers, REST APIs, databases, and cloud services.

Software developers need to understand how these components communicate and how to troubleshoot communication 
problems. When an application fails to connect to a remote service, the problem is not necessarily in the application 
code. It may be caused by DNS resolution, network connectivity, firewall rules, port availability, or communication protocols.

Common networking tools help developers:
- Verify network connectivity between hosts.
- Diagnose DNS resolution problems.
- Check whether services are listening on expected ports.
- Test HTTP requests and API endpoints.
- Inspect network connections and packet exchanges.
- Identify potential network-related causes of application failures.
  Understanding and using these tools helps software developers diagnose problems more effectively, reduce debugging time, and build more reliable distributed applications.

Brief overview of essential command-line utilities used to test, diagnose, and troubleshoot network connectivity.


```bash
# ================================================================
# Network commands — All entries shown in Bash (Ubuntu/macOS)
# Windows equivalents are included as commented lines (still inside this bash script)
# ================================================================

# ---------------------------
# ifconfig / IP configuration
# ---------------------------

# ifconfig/ipconfig (interface configuration) is a command-line utility 
# used to view and configure network interfaces on a system. (IP, MAC(ether), Subnet mask ...)

ifconfig          # Show network interfaces and addresses (Ubuntu/macOS)
# en0 ->(Ethernet-type network interface)
# lo0 ->(Loopback interface)


ipconfig          # Windows (PowerShell): Get-NetIPConfiguration
# Wi-Fi interface: Wireless LAN adapter Wi-Fi
# Ethernet interface: Ethernet adapter Ethernet
# Loopback interface: Loopback Pseudo-Interface 1

# Windows (CMD): 

ifconfig -a             # Show all interfaces (including down ones)
ipconfig /all

sudo ifconfig en0 down    # disable Wi-Fi (often en0 on macOS)
sudo ifconfig eth0 down   # disable Ethernet (Linux)
sudo ifconfig en0 up      # enable Wi-Fi (often en0 on macOS)

# Loopback is a special virtual network interface that a computer uses to communicate with itself.
# Loopback IP addresses:
# IPv4: 127.0.0.1
# IPv6: ::1




# ---------------------------
# ping — reachability & RTT
# ---------------------------

# Ping is a network utility used to test reachability between two devices on a network.
# Ping sends an ICMP (Internet Control Message Protocol) Echo Request packet from the source device to the destination IP address.
# If the destination device is reachable, it replies with an ICMP Echo Reply packet.
# The Ping utility measures the Round-Trip Time (RTT)—the time it takes for the request to reach the destination and the reply to return.


ping google.com               # Continuous pings until Ctrl+C (bash)
# 64 bytes from 173.194.221.113: icmp_seq=0 ttl=104 time=63.939 ms


ping google.com -c 3          # Send exactly 3 ICMP echo requests       
ping -c 3 192.168.2.56          



# ---------------------------
# netcat (nc / ncat) — socket testing, file transfer, raw requests
# ---------------------------

# Netcat (nc) is a lightweight networking tool used to establish basic TCP/UDP client or server connections 
# for testing network communication.

# * Establishes client or server connections
# * Useful for testing ports and services
# * Transfers files and data streams
# * Performs simple chat and debugging
# * Often used in security testing and troubleshooting

nc time.nist.gov 13                       # Query NIST daytime server (port 13)

# UDP listener (server) on port 8001 (bash)
nc -l -u 8001

# TCP listener (server) on port 8001 (bash)
nc -l 8001

# Client connect (TCP)
nc localhost 8001

# Client connect (UDP)
nc -u localhost 8001

# File transfer — receiver (save to file)
nc -l 8001 > dest.txt

# File transfer — sender (send file contents)
nc localhost 8001 < source.txt


# Raw HTTP GET for "/" (retrieve index)
printf "GET / HTTP/1.0\r\n\r\n" | nc localhost 80

# Raw HTTP GET for "/index1.html"
printf "GET /index1.html HTTP/1.0\r\n\r\n" | nc 192.168.56.103 80

# Port scan (zero-I/O scan)
nc -zv localhost 20-30
nc -zv localhost 20-80

# Notes about Windows:
# On Windows, use ncat (from Nmap) or nc if installed:
# ncat time.nist.gov 13
# ncat -l -u 8001
# ncat -l 8001 > Hedef.txt
# $req="GET / HTTP/1.0`r`n`r`n"; $req | ncat 192.168.56.103 80

# ---------------------------
# ssh — remote administration
# ---------------------------
#sudo service ssh start                      # Start OpenSSH server (Ubuntu)

ssh wsan@102.168.1.12                       # SSH login (CLI)
# SSH (Secure Shell) is used to securely access and manage remote systems over a network.

# ---------------------------
# nmap — port & service scanning
# ---------------------------
#nmap xyz.com.tr
#nmap 192.168.96.1
#nmap -F 192.168.96.1                        # Fast scan (fewer ports)
#nmap -p 22 192.168.96.1                     # Scan specific port
#nmap -sT 192.168.96.1                       # TCP connect scan
#nmap -sU 192.168.96.1                       # UDP scan
#nmap -sV 192.168.96.1                       # Version detection
#nmap 192.168.96.0/24                        # Scan the whole /24 network






# ---------------------------
# tcpdump / packet capture
# ---------------------------

# tcpdump is a command-line packet sniffer and network analyzer that captures and displays TCP/IP and other protocol 
# traffic passing through a network interface. It is commonly used for troubleshooting, monitoring, 
# and security analysis.

sudo tcpdump -i en0                     # Capture on Wi-fi interface
sudo tcpdump -i lo0 port 3000           # Capture on loopback interface
sudo tcpdump -i en0 port 80             # Capture only port 80 traffic
sudo tcpdump -i en0 dst 173.194.116.162     # Packets destined to specific IP
sudo tcpdump -i en0 '(icmp or udp)'     # Capture only ICMP or UDP
sudo tcpdump -nnXSs 0 -i en0 'port 80'
sudo tcpdump -nnXSs 0 -i en0 'port 3000'# Show headers + payload (hex/ASCII)
sudo tcpdump -i en0 -w capture.pcap         # Save capture to file
# Windows equivalents:
# Use Wireshark/tshark or WinDump
# tshark -i 1 -w capture.pcap
# windump -i 1 port 80 -w capture.pcap
# Or pktmon (Windows 10+):
# pktmon start --capture -c 0
# pktmon stop
# pktmon pcapng PktMon.etl -o capture.pcapng




# ---------------------------
# traceroute / path discovery
# ---------------------------

# Traceroute is a network diagnostic tool that shows the path packets take from your computer to a destination server, 
# revealing each "hop" along the way.

# Maps the route - Shows every router (hop) between you and the destination (can be used for topology discovery)
# Measures latency - Reports round-trip time for each hop
# Identifies problems - Shows where packets get lost or delayed
# Uses TTL (Time to Live): A counter inside every IP packet that limits its lifespan by decrementing by 1 at each router (hop) it passes through.


traceroute google.com

traceroute -n google.com        # Don't resolve hostnames (faster)
traceroute -q 5 google.com      # Send 5 queries per hop (default: 3)
traceroute -m 20 google.com     # Set max hops to 20 (default: 30)
traceroute -w 2 google.com      # Wait 2 seconds for response

# Windows equivalent
# tracert google.com

# ---------------------------
# netstat — connections, interfaces, routing
# ---------------------------

# Netstat (Network Statistics) is a command-line utility used to display network connections and 
# related statistics on a device.

cat /etc/services        # is a system file that lists well-known network services and their default port numbers and protocols.
netstat                  # show active connections, routing, interface stats
netstat -n               # show numeric addresses (no DNS)
netstat -nt              # TCP connections (numeric)
netstat -nu              # UDP connections (numeric)
netstat -i               # interface statistics
netstat -nt | grep 8899  # show TCP connections to port 8899
netstat en0              # 
# Windows:
# netstat -ano
# netstat -an | findstr :80

# ---------------------------
# nslookup — translates domain names into IP addresses (and vice versa)
# ---------------------------

# nslookup is a command-line tool used to perform DNS queries, 
# such as translating domain names into IP addresses (and vice versa).

nslookup google.com

Server:		172.16.0.1                 # DNS server your system is using (usually router / local DNS)
Address:	172.16.0.1#53               # DNS server IP and port (53 = DNS)

Non-authoritative answer:          # Response is from cache or another DNS server, not the main owner- An authoritative DNS server holds the official DNS records for a domain.
# In this case, your local DNS server (192.168.100.1) obtained the answer from another DNS server, possibly through a recursive resolver or its cache.
# The answer is still a valid DNS response; it simply did not come directly from the domain's authoritative DNS server.

Name:	google.com                    # The domain name being resolved
Address: 64.233.162.102             # One of Google's IPv4 addresses (load balancing)
Name:	google.com
Address: 64.233.162.113             # Another Google server IP
Name:	google.com
Address: 64.233.162.100             # Another IP for redundancy / global distribution
Name:	google.com
Address: 64.233.162.139             # Load-balanced server in Google's network
Name:	google.com
Address: 64.233.162.101             # Additional Google server
Name:	google.com
Address: 64.233.162.138             # Additional Google server

# Multiple IPs = Load balancing + redundancy + global availability



# ---------------------------
# Example workflows / demonstrations (bash)
# ---------------------------

# 1) Web server access from guest and capture with tcpdump on host:
# Start simple web server on host:
python3 -m http.server 8899 &
# From a web browser: access http://localhost (or use curl)
# On host: capture packets for HTTP (run as root)
sudo tcpdump -i lo0 -nnXSs 0 'port 8899'

# 2) Observe Netcat client-server communication with tcpdump:
# On server: listen and save received file
nc -l 9000 > received.txt &
# On client: send file
nc <server-ip> 9000 < send.txt
# On server: capture packets for that port
sudo tcpdump -i eth0 port 9000 -w nc_transfer.pcap

# 3) Detect ping-flood (DoS-like) traffic (lab only):
sudo tcpdump -i lo0 icmp
ping localhost

# Monitor interface stats to see increased packet counts
netstat -i

# ---------------------------
# Safety & tips (bash)
# ---------------------------
# Use these tools only on machines/networks where you have permission.
# Avoid flood tests (ping -f) on shared/public networks.
# Use Ctrl+C to stop listeners/captures.
# For binary transfers, prefer scp/rsync over nc when possible.
# To convert Windows commands into PowerShell invocations from bash (if on WSL or Cygwin):
# powershell.exe -Command "Get-NetIPConfiguration"
# powershell.exe -Command "New-NetIPAddress -InterfaceAlias 'Ethernet' -IPAddress 192.168.2.11 -PrefixLength 24"
```
***

# Hands-on Exercises 1
