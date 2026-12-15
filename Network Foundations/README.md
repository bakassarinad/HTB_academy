# Introduction to Networks

1. Question: What is the term for a collection of interconnected devices that can communicate and share resources with each other?

Answer: network

2. Question: In network terminology, what is the term for individual devices connected to a network?

Answer: nodes

3. Question: What is the largest Wide Area Network (WAN) that connects millions of Local Area Networks (LANs) globally?

Answer: Internet

4. Question: What is the acronym for a network that connects devices over a short distance, such as within a home, school, or small office building?

Answer: LAN

5. Question: In networking, what term describes the communication pathways (wired or wireless) that connect nodes?

Answer: Links

# Network Concepts

1. Question: What layer of the OSI model is responsible for physical connections like Ethernet cables? (Format: two words)

Answer: Physical Layer

2. Question: Name the OSI layer that deals with logical addressing and routing. (Format: two words)

Answer: Network Layer

3. Question: Which protocol ensures reliable delivery of data and operates at the Transport Layer?

Answer: TCP

4. Question: Which protocol ensures reliable delivery of data and operates at the Transport Layer?

Answer: Data Link Layer

5. Question: What layer of the TCP/IP model corresponds to the OSI model’s Application, Presentation, and Session layers? (Format: two words)

Answer: Application Layer

6. Which layer of the OSI model manages data encryption and data format conversion? (Format: two words)

Answer: Presentation Layer

7. Question: Name a protocol used for web browsing that operates at the Application Layer.

Answer: HTTP

8. Question: Which OSI layer ensures the segments are transferred reliably and in sequence? (Format: two words)

Answer: Transport Layer

9. Question: Which protocol provides fast, connectionless communication and operates at the Transport Layer?

Answer: UDP

# Components of a Network

1. Question: What type of network cable is used to transmit data over long distances with minimal signal loss?

Answer: fiber-optic

2. Question: Which protocol manages data routing and delivery across networks?

Answer: TCP/IP

3. Question: What software is used to oversee and administer network operations? (Format: 3 words)

Answer: Network Management Software

4. Question: What software is used to protect individual devices from unauthorized network access? (Format: 1 word)

Answer: Firewall

5. Question: What type of cable is used to connect components within a local area network for high-speed data transfer?

Answer: Ethernet


6. Question: Which device connects multiple networks and manages data traffic to optimize performance?

Answer: router

# Network Communication

1. Question: What protocol maps IP addresses to MAC addresses?

Answer: ARP

2. Question: Which IP version uses 128-bit addressing?

Answer: IPv6

3.Question: At which layer of the OSI model do ports operate? (Format: two words)

Answer: Transport Layer

4. Question: What is the designated port number for HTTP?

Answer: 80

5. Question: What is the first step in the process of a web browsing session? (Format: two words)

Answer: DNS Lookup

# Dynamic Host Configuration Protocol (DHCP)

1. Question: What protocol automates IP address configuration for devices on a network?

Answer: DHCP

2. Question: What acronym describes the sequence of messages exchanged during the DHCP process?

Answer: DORA 

3. Question: What type of message does a client send to accept an IP address from a DHCP server?

Answer: Request

# Network Address Translation (NAT)

1. Question: What type of NAT allows multiple private IP addresses to share one public IP address using unique port numbers?

Answer: PAT

2. Question: What RFC specifies private IP ranges?

Answer: RFC 1918

3. Question: Which NAT type involves a one-to-one mapping of private IP addresses to public IP addresses?

Answer: Static NAT

4. Question: What type of NAT assigns a public IP from a pool as needed?

Answer: Dynamic NAT

5. Question: What device typically performs NAT in a home network?

Answer: Router

# Domain Name Resolution

1. Question: What type of domain is `.com` considered as? (Format: Three words, example: One-Two Three)

Answer: Top-Level Domain

2. Question: In the domain `www.example.com`, what is `example` called?

Answer: second-level domain

3. Question: What is checked first in the DNS resolution process when you enter a domain name into a browser? (Format: Two words)
What is checked first in the DNS resolution process when you enter a domain name into a browser? (Format: Two words)

Answer: DNS Cache

4. Question: What type of DNS server is typically provided by an Internet Service Provider?

Answer: Recursive DNS Server

5. Which server directs the recursive DNS server to the appropriate TLD name server?

Answer: root server

6. Question: What numerical label uniquely identifies a device on a network?

Answer: IP Address 

7. Question: In the URL "accounts.google.com", what is `accounts` considered as?

Answer: subdomain

# Internet Architecture

1. Question: What type of architecture allows nodes to act as both client and server?

Answer: Peer-to-Peer

2. Question: What architecture combines elements of both Client-Server and Peer-to-Peer models?

Answer: Hybrid

3. Question: Which cloud service model involves accessing applications over the internet without managing the underlying infrastructure?

Answer: SaaS

4. Question: In which architecture is the control plane separated from the data plane? (Format: two words, one of which is hyphenated)

Answer: Software-Defined Networking

5. Question: Which architecture is known for decentralized data sharing without a central server?

Answer: Peer-to-Peer

6. Question: What model is used by video conferencing apps to combine centralized coordination with peer-to-peer data transfer?

Answer: Hybrid

# Wireless Networks

1. Question: What type of waves do wireless networks use to connect devices? (Format: two words)

Answer: radio waves

2. Question: What device combines the functions of routing and providing Wi-Fi coverage in a home network? (Format: two words)

Answer: wireless router

3. What is used by a mobile hotspot to connect devices to the internet? (Format: two words)

Answer: cellular data

4. Question: What structure supports antennas and communications equipment to create cellular network coverage? (Format: two words)

Answer: cell tower

5. Question: What manages multiple cell towers in cellular networks? (Format: three words)

Answer: Base Station Controller

6. Question: Which frequency band is known for better wall penetration but more prone to interference?

Answer: 2.4 GHz

# Network Security

1. Question: What device monitors network traffic and enforces rules to allow or block specific traffic?

Answer: Firewall 

2. Question: Which type of firewall operates at the network and transport layers of the OSI model? (Format: two words)

Answer: Packet Filtering

3. Question: What advanced feature does a Next-Generation Firewall include beyond stateful inspection? (Format: three words)

Answer: deep packet inspection

4. Question:Which system generates alerts for suspicious network activity without blocking it? (Format: acronym)

Answer: IDS

5. Question: Which system not only detects but also prevents suspicious network activity by blocking it? (Format: acronym)

Answer: IPS

6. Question: What detection method involves comparing network traffic against a database of known exploits? (Format: three words)

Answer: signature-based detection

# Skills Assessment

1. Question: What IPv4 address is used when a host wants to send and receive network traffic to itself?

Answer: 127.0.0.1

2. Question: What is the the name of the Program listening on localhost:5901 of the Pwnbox?

Answer: Xtigervnc

3. Question: Which network interface allows us to interact with target machines in the HTB lab environment?

Answer: tun0

4. Question: What command-line tool is used to configure network interfaces and display their current status?

Answer: ifconfig

5. Question: What command-line tool is used to display network connections, routing information, and interface statistics?

Answer: netstat

Optional Exercise 1: What is the FTP command used to retrieve a file? (Format: XXXX)

Answer: RETR

Optional Exercise 2: Bypass the request filtering found on the target machine's HTTP service, and submit the flag found in the response. The flag will be in the format: HTB{...}

Answer: HTB{S00n_2_B_N3tw0rk1ng_GURU!}

└──╼ [★]$ nc -v 10.129.233.197 80

GET / HTTP/1.1
Host: 10.129.233.197
User-Agent: Server Administrator
