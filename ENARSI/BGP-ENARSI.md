## BGP

- BGP Fundamentals

- Basic BGP Configuration

- Understanding BGP session types and behaviours

- Multiprotocol BGP for IPv6

- Border Gateway Protocol (BGP) is a standardized routing protocol that provides scalability and flexibility

- BGP is the only protocol used to exchange networks on the Internet

- BGP has aproximatively 1.1 milion routes active at the moment (11.2026)

- BGP does not advertise incremental updates or refresh network advertisements, as do Open Shortest Path First (OSPF) and Intermediate-system to Intermediate-system (IS-IS), due to the large number of prefixes that are designed to be stored in the BGP tables

- BGP prefers stability within the network, as a link flap could result in route computation for thousands of routers

- The core concepts of BGP and the basics of advertising routes with other organizations by using BGP

### BGP Fundamentals

- From the perspective of BGP, an autonomous system (AS) is a collection of routers under a single organization's control, and uses one or more Interior Gateway Protocols (IGPs) and common metrics to route packets within an AS

- If multiple IGPs and metrics are used within an AS, the AS must appear consistent to external ASes in routing policy 

- An IGP is not required within an AS; an AS could use BGP as the only routing protocol

#### Autonomous System Numbers (ASNs)

- An organization requiring connectivity to the Internet must obtain an ASN

- ASNs were originally 2 bytes (16 bits), which made 65534 ASNs possible

- Due to exhaustion, RFC 4893 expanded the ASN field to accomodate 4 bytes (in the 32-bit range)

- This allows for 4.294.967.295 unique ASNs, providing quite an increase from the original 65534 ASNs

- RFC 1930 defined the private ASN range as 64512 through 65535, but RFC 6996 changed the 16-bit private ASN range to 64512 through 65534. RFC 7300 explains why the ASNs at the end of the 16-bit and 32-bit ASN ranges 65535 and 4924967295 respectively - should not be used

- Two blocks of private ASNs are available for any organization to use, as long as these ASNs are never exchanged publicly on the Internet

- ASNs 64512 through 65534 are private ASNs in the 16-bit ASN range, and 4.200.000.000 through 4.294.967.494 are private ASNs in the extended 32-bit range

- **IMPORTANT**: It is imperative to use only the ASN assigned by the IANA, the ASN assigned by your Service Provider, or a private ASN. Using another organization's ASN without permission could result in traffic loss and cause havoc on the Internet

#### BGP Sessions

- A BGP session is an established adjacency between two BGP routers

- Multi-hop sessions require that the router use an underlying route installed in the Routing Information Base (RIB) (static or from any routing protocol) to establish the TCP session with the remote endpoint

- BGP sessions are categorized into two types:

    - **Internal BGP (iBGP)**: Sessions established with an iBGP router that are in the same AS or that participate in the same BGP Confederation

    - **External BGP (eBGP)**: Sessions established with BGP routers that are in different AS-es

#### Path Attributes

- BGP uses Path Attributes (PAs) associated with each network path

- The PAs provide BGP with granularity and control of routing policies in BGP

- The BGP prefix PAs are classified as any of the following:

    - Well-known mandatory

    - Well-known discretionary

    - Optional transitive

    - Optional non-transitive

- Well-known attributes must be recognized by all BGP implementations

- Well-known mandatory attributes must be included with any prefix advertisement; well-known discretionary attributes may or may not be included with the prefix advertisement

- Optional attributes do not have to be recognized by all BGP implementations

- Optional attributes can be set so that they are transitive and stay with the route advertisement from AS to AS

- Other PAs are non-transitive and cannot be shared from AS to AS

#### Loop Prevention

- BGP is a path vector routing protocol and does not contain a complete topology of the network, as do link-state routing protocols

- BGP behaves like distance vector protocols, ensuring that a path is loop free

- The BGP attribute AS_Path is a well-known mandatory attribute and includes a complete list of all the ASNs that the prefix advertisement has traversed from it's source AS

- AS_Path is used as a loop prevention mechanism in BGP. If a BGP router receives a prefix advertisement with it's AS listed in AS_Path, it discards the prefix because the router thinks the advertisement forms a loop

#### Address Families

- Originally, BGP was intended for routing of IPv4 prefixes between organizations, but RFC 2858 added Multi-Protocol BGP (MP-BGP) capability by adding an extension called the *address family identifier (AFI)*

- An address family correlates with a specific network protocol, such as IPv4 or IPv6, and additional granularity is provided through a *subsequent address family identifier (SAFI)*, such as unicast or multicast

- In BGP, the *network layer reachability information (NLRI)* is the prefix length and the prefix

- Multiprotocol BGP (MP-BGP) achieves this separation by using the BGP path attributes (PAs) MP_REACH_NLRI and MP_UNREACH_NLRI

- These attributes are held inside BGP update messages and are used to carry network reachability information for different address families

- Some network engineers refer to Multiprotocol BGP as MP-BGP, and others use the term MBGP. The two terms refer to the same thing

- Every address family maintains a separate database and configuration for each protocol (address family plus sub-address family) in BGP

- This allows for a routing policy in a different address family, even though the router uses the same BGP session with the other router (BGP includes an AFI and a SAFI with every route advertisement to differentiate between the AFI and SAFI databases)

#### Inter-Router Communication

- BGP does not use hello packets to discover neighbors, as do IGP protocols, and two BGP neighbors cannot discover each other dynamically, as is possible with OSPF

- BGP was designed as an inter-autonomous routing protocol, implying that neighbor adjacencies should not change frequently and are coordinated. BGP neighbors are defined by IP addresses

- BGP uses TCP port 179 to communicate with other routers

- TCP allows for handling of fragmentation, sequencing, reliability (acknowledgement and retransmission) of communication packets

- Most recent implementations of BGP set the do-not-fragment (DF) bit to prevent fragmentation and rely on path MTU discovery

- IGPs follow the physical topology because the sessions are formed with hellos that cannot cross network boundaries (that is, single-hop only)

- BGP uses TCP which is capable of crossing network boundaries (that is, multi-hop capable)

- While BGP can form neighbor adjacencies that are directly connected, it can also form adjacencies that are multiple hops away

- A BGP session refers to the established adjacency between two BGP routers

- Multi-hop sessions require that the router use an underlying route installed into the RIB (static or from any routing protocol) to establish the TCP session with the remote endpoint

- Below, R1 was able to establish a direct BGP session with R2

- In addition, R2 is able to establish a BGP session with R4, even though it passes through R3

- R1 and R2 use a directly connected route to locate each other

- R2 uses a static route to reach the 10.34.1.0/24 network, and R4 has a static route to reach the 10.23.1.0/24 network

- R3 is unaware that R2 and R4 have established a BGP session even though the packets flow through R3

![bgp-single-and-multihop-session](./bgp-single-and-multihop-session.png)

- BGP networks connected to the same network use the ARP table to locate the IP address of the peer

- Multi-hop BGP sessions require routing table information for finding the IP address of the peer

- It is common to have a static route or an IGP running between iBGP neighbors for providing the topology path information to establish the BGP TCP session. A default route is not sufficient to establish a multi-hop BGP session

- BGP can be thought as a control plane routing proticol or as an application because it allows for the exchange of routes with a peer that is multiple hops away

- R2 has established a multi-hop BGP session with R4. R3 does not require a BGP session with D2 or R4, but it does need to know all the routes to be forwarded through it

#### BGP Messages

- BGP communication uses four message types

- BGP message types

```
Type        Name                    Funtional Overview

1           OPEN                    Sets up and establishes BGP adjacency

2           UPDATE                  Advertises, updates, or withdrawn routes

3           NOTIFICATION            Indicates an error condition to a BGP neighbor

4           KEEPALIVE               Ensures that BGP neighbors are still alive
```

- **OPEN**

- An OPEN message is used to establish a BGP adjacency

- Both sides negotiate session capabilities before BGP peering is established

- An OPEN messsage contains the BGP version number, the ASN of the originating router, the hold time, the BGP identifier, and other optional parameters that establish the session capabilities

- **Hold Time**: The Hold Time field in the OPEN message sets the proposed *hold timer* value, in seconds, for each BGP neighbor. When established a BGP session, the routers use the smaller hold time value contained in the two router's OPEN messages. The hold time value must be at least 3 seconds, or the hold time is set to 0 to disable KEEPALIVE messages. For Cisco routers, the default hold time is 180 seconds

- **BGP Identifier**: BGP router ID (RID) is a 32-bit unique number that identifies the BGP router in the advertised prefixes. The RID can be used as a loop-prevention mechanism for routes advertised within an autonomous system. The RID can be set manually or dynamically for BGP. A non-zero value must be set in order for routers to become neighbors

- **KEEPALIVE**

- BGP does not rely on the TCP connection state to ensure that the neighbors are still alive

- KEEPALIVE messages are exchanged every one-third of the hold timer agreed upon between the two BGP routers

- Cisco devices have a default hold time of 180 seconds, so the default keepalive interval is 60 seconds

- If the hold time is set to 0, no KEEPALIVE messages are sent between the BGP neighbors

- **UPDATE**:

- An UPDATE message advertises any feasible routes, withdraws previously advertised routes, or can do both

- The UPDATE messages includes prefixes in the NLRI PA, as well as other associated BGP PAs

- Prefixes that need to be withdrawn are advertised with the WWITHDRAWN ROUTES field of the UPDATE message

- An UPDATE message can act as a keepalive to reduce unnecessary traffic

- Upon receipt of an UPDATE or KEEPALIVE, the hold timer resets to the initial value

- If the hold timer reaches 0, the BGP session is torn down, routes from that neighbor are removed, and an appropriate update route withdraw message is sent to other BGP neighbors for the affected prefixes

- The hold time is a heartbeat mechanism for BGP neighbors to ensure that a neighbor is healthy and alive

- **NOTIFICATION**:

- A NOTIFICATION message is sent when an error is detected with the BGP session, such as a hold timer expiring, neighbor capabilities changing, or a BGP session reset being requested

- This causes the BGP connection to close

#### BGP Neighbor States

- BGP forms a TCP session with neighbor routers called peers. BGP uses a *finite-state machine* (FSM) to maintain a table of all BGP peers and their operational status

- A BGP session may report the following states:

    - Idle

    - Connect

    - Active

    - OpenSent

    - OpenConfirm

    - Established

- Below is shown the BGP FSM

![bgp-finite-state-machine](./bgp-finite-state-machine.png)

- **Idle**

- Idle is the first state of the BGP FSM. BGP detects a start event and tries to initiate a TCP connection to the BGP peer and also listens for a new connection from a peer router

- If an error caused BGP to go back to the Idle state a second time, the ConnectRetry timer is set to 60 seconds and must decrement to 0 before the connection can be initiated again

- Further state failures can leave the Idle state result in the ConnectRetry timer doubling the length from the previous time

- **Connect**

- In the Connect state, BGP initiates the TCP connection

- If the three-way TCP handshake completes, the established BGP session resets the ConnectRetry timer, sends the Open message to the neighbor, and changes to the OpenSent state

- If the ConnectRetry timer depletes before this stage is complete, a new TCP connection is attempted, the ConnectRetry timer is reset, and it stays in Connect

- If the TCP connection fails, the state changes to Active

- For any other event, the state is changed to Idle

- BGP routers use TCP port 179 to listen for incoming connections and as the destination port to connect to BGP peers

- The router initiating the outgoing TCP connection uses a random source port and the destination port 179

- Below is shown an established BGP session with the command `show tcp brief` displaying the active TCP sessions between the routers

```
R1(config-router)#do sh tcp brief
TCB       Local Address               Foreign Address             (state)
7B643476E2D8  10.1.12.1.24703            10.1.12.2.179               ESTAB

R2(config-router)#do sh tcp brief 
TCB       Local Address               Foreign Address             (state)
7227FF34F9B0  10.1.12.2.179              10.1.12.1.24703             ESTAB
```

- Notice that TCP source port for R1 is 24703, and the destination port for R2 is 179; this means R1 initiated the connection

- **Active**

- In the Active state, BGP starts a new three-way TCP handshake

- If a connection is established, an OPEN message is sent, the hold timer is set to 4 minutes, and the state moves to OpenSent

- If this attempt for TCP connection fails, the state moves back to the Connect state and resets the ConnectRetry timer

- **OpenSent**

- In the OpenSent state, an OPEN message has been sent from the originating router and is awaiting for an OPEN message from the other router

- When the originating router receives the OPEN message from the other router, both OPEN messages are checked for errors

- The following items are checked:

    - BGP versions must match

    - The source IP address of the OPEN message must match the IP address that is configured for the neighbor

    - The AS number in the OPEN message must match what is configured for the neighbor

    - BGP identifiers (RIDs) must be unique. If a RID does not exist, this condition is not met

    - Security parameters (such as password and time-to-live [TTL]) must be set appropriately

- If the OPEN message does not have any errors, the hold time is negotiated (using the lower value), and a KEEPALIVE message is sent (assuming that is not set to 0)

- The connection state is then moved to OpenConfirm

- If an error is found in the OPEN message, a NOTIFICATION message is sent, and the state is moved back to Idle

- If TCP receives a disconnect message, BGP closes the connection, resets the ConnectRetry timer, and sets the state to Active

- Any other event in this process results in the state moving to Idle

- **OpenConfirm**

- In the OpenConfirm state, BGP waits for a KEEPALIVE or NOTIFICATION message

- Upon receipt of a neighbor's KEEPALIVE, the state is moved to Established

- If the hold timer expires, a stop event occurs, or a NOTIFICATION message is received, the state is moved to Idle

- **Established**

- In the Established state, the BGP session is established

- BGP neighbors exchange routes through UPDATE messages

- As UPDATE or KEEPALIVE messages are received, the hold timer is reset 

- If the hold timer expires, an error is detected, and BGP moves the neighbor back to the Idle state

```
R2#debug ip bgp 10.1.12.1 
BGP debugging is on for neighbor 10.1.12.1 for address family: IPv4 Unicast 
R2#
R2#
R2#
R2#clear ip bgp *     
R2#
*Nov 28 2026 21:56:47.562: BGP: 10.1.12.1 went from Established to Closing
*Nov 28 2026 21:56:47.562: BGP: ses global 10.1.12.1 (0x722800A96828:1) Send NOTIFICATION 6/4 (Administrative Reset) 0 bytes 
*Nov 28 2026 21:56:47.562: %BGP-3-NOTIFICATION_MANY: sent to 1 sessions 6/4 (Administrative Reset) for all peers
*Nov 28 2026 21:56:47.562: BGP: system reset due to User reset
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) NSF delete stale NSF not active
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) NSF no stale paths state is NSF not active
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) Resetting ALL counters.
*Nov 28 2026 21:56:47.563: BGP: nbr global 10.1.12.1 Active open failed - can't get active topologies
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) NSF delete stale NSF not active
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) NSF no stale paths state is NSF not active
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) Resetting ALL counters.
*Nov 28 2026 21:56:47.563: BGP: 10.1.12.1(0x722800A96828) closing
*Nov 28 2026 21:56:47.563: BGP: ses global 10.1.12.1 (0x722800A96828:1) Session close and reset neighbor 10.1.12.1 topostate
*Nov 28 2026 21:56:47.563: BGP: nbr_topo global 10.1.12.1 IPv4 Unicast:base (0x722800A96828:1) Resetting ALL counters.
*Nov 28 2026 21:56:47.563: BGP: 10.1.12.1 went from Closing to Idle
*Nov 28 2026 21:56:47.563: %BGP-5-ADJCHANGE: neighbor 10.1.12.1 Down User reset
*Nov 28 2026 21:56:47.563: %BGP_SESSION-5-ADJCHANGE: neighbor 10.1.12.1 IPv4 Unicast topology base removed from session  User reset
*Nov 28 2026 21:56:47.563: BGP: ses global 10.1.12.1 (0x722800A96828:1) Removed topology IPv4 Unicast:base
*Nov 28 2026 21:56:47.563: BGP: ses global 10.1.12.1 (0x722800A96828:1) Removed last topology
*Nov 28 2026 21:56:47.563: BGP: nbr global 10.1.12.1 Open active delayed 7168ms (35000ms max, 60% jitter)
*Nov 28 2026 21:56:47.563: BGP: nbr global 10.1.12.1 Active open failed - open timer running
*Nov 28 2026 21:56:47.563: BGP: topo global:IPv4 Unicast:base Scanning routing tables
*Nov 28 2026 21:56:47.563: BGP: Applying map to find origin for 2.2.2.2/32
*Nov 28 2026 21:56:47.563: BGP: topo global:IPv4 Multicast:base Scanning routing tables
R2#
*Nov 28 2026 21:56:47.563: BGP: topo global:L2VPN E-VPN:base Scanning routing tables
*Nov 28 2026 21:56:47.563: BGP: topo global:MVPNv4 Unicast:base Scanning routing tables
R2#
*Nov 28 2026 21:56:54.341: BGP: 10.1.12.1 active went from Idle to Active
*Nov 28 2026 21:56:54.341: BGP: 10.1.12.1 open active, local address 10.1.12.2
*Nov 28 2026 21:56:54.344: BGP: ses global 10.1.12.1 (0x722800A96740:0) act Adding topology IPv4 Unicast:base
*Nov 28 2026 21:56:54.344: BGP: ses global 10.1.12.1 (0x722800A96740:0) act Send OPEN
*Nov 28 2026 21:56:54.344: BGP: ses global 10.1.12.1 (0x722800A96740:0) act Building Enhanced Refresh capability
*Nov 28 2026 21:56:54.344: BGP: 10.1.12.1 active went from Active to OpenSent
*Nov 28 2026 21:56:54.344: BGP: 10.1.12.1 active sending OPEN, version 4, my as: 65002, holdtime 180 seconds, ID 2020202
*Nov 28 2026 21:56:54.345: BGP: 10.1.12.1 active rcv message type 1, length (excl. header) 48
*Nov 28 2026 21:56:54.345: BGP: ses global 10.1.12.1 (0x722800A96740:0) act Receive OPEN
*Nov 28 2026 21:56:54.345: BGP: 10.1.12.1 active rcv OPEN, version 4, holdtime 180 seconds
*Nov 28 2026 21:56:54.345: BGP: 10.1.12.1 active rcv OPEN w/ OPTION parameter len: 38
*Nov 28 2026 21:56:54.345: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 6
*Nov 28 2026 21:56:54.345: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 1, length 4
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has MP_EXT CAP for afi/safi: 1/1
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 2
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 128, length 0
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has ROUTE-REFRESH capability(old) for all address-families
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 2
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 2, length 0
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has ROUTE-REFRESH capability(new) for all address-families
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 8
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 5, length 6
*Nov 28 2026 21:56:54.346: BGP: ses global 10.1.12.1 (0x722800A96740:0) act  OPEN has ENHE cap
*Nov 28 2026 21:56:54.346: BGP: ses global 10.1.12.1 (0x722800A96740:0) act ENHE CAP for 1/1 received. 
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 2
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 70, length 0
*Nov 28 2026 21:56:54.346: BGP: ses global 10.1.12.1 (0x722800A96740:0) act Enhanced Refresh cap received in open message
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ optional parameter type 2 (Capability) len 6
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has CAPABILITY code: 65, length 4
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active OPEN has 4-byte ASN CAP for: 65001
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active rcvd OPEN w/ remote AS 65001, 4-byte remote AS 65001
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active went from OpenSent to OpenConfirm
*Nov 28 2026 21:56:54.346: BGP: 10.1.12.1 active went from OpenConfirm to Established
*Nov 28 2026 21:56:54.346: BGP: ses global 10.1.12.1 (0x722800A96740:1) act Assigned ID
*Nov 28 2026 21:56:54.346: BGP: ses global 10.1.12.1 (0x722800A96740:1) Up
R2#
*Nov 28 2026 21:56:54.346: %BGP-5-ADJCHANGE: neighbor 10.1.12.1 Up 
R2#
*Nov 28 2026 21:56:55.365: BGP_Router: unhandled major event code 128, minor 0
(...)
R2#show ip bgp summary 
BGP router identifier 2.2.2.2, local AS number 65002
BGP table version is 3, main routing table version 3
2 network entries using 496 bytes of memory
2 path entries using 272 bytes of memory
2/2 BGP path/bestpath attribute entries using 608 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 1400 total bytes of memory
BGP activity 4/2 prefixes, 4/2 paths, scan interval 60 secs
2 networks peaked at 20:49:29 Nov 28 2026 UTC (01:07:45.569 ago)

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.12.1       4        65001       5       5        3    0    0 00:00:20        1
R2#un all
All possible debugging has been turned off
```

### Basic BGP Configuration

- When configuring BGP, it is best to think of the configuration from a modular perspective

- BGP router configuration requires the following components:

    - **BGP session parameters**: BGP session parameters provide settings that involve establishing communication to the remote BGP neighbor. Session settings include the ASN of the BGP peer, authentication, keepalive timers, and source and destination IP address settings for the session

    - **Address family initialization**: The address family is initialized under the BGP router configuration mode. Network advertisement and summarization occur within the address family

    - **Activation of the address family on the BGP peer**: An address family must be activated for a BGP peer in order for BGP to initiate a session with that peer

    - The router's IP address is added to the neighbor table, and BGP attempts to establish a BGP session or accepts a BGP session initiated from the peer router

- BGP configuration involves the following steps:

    - **Step 1**: Initialize the BGP process with the global command `router bgp <as-number>`

    - **Step 2**: Statically define the BGP router ID (RID) (optional). The dynamic RID allocation logic uses the highest IP address of any up loopback interfaces. If there is not an up loopback interface, then the highest IP address of any active up interfaces becomes the RID when the BGP process initializes. To ensure that the RID does not change, a static RID is assigned (typically represented as an IPv4 address that resides on the router, such as an loopback address). Any IPv4 address can be used, including IP addresses not configured on the router. Statically configuring the BGP RID using the command `bgp router-id <router-id>` is a best practice. When the router ID changes, all BGP sessions reset and need to be reestablished

    - **Step 3**: Identify the BGP neighbor's IP address and autonomous system number with the BGP router configuration command `neighbor <ip-address> remote-as <as-number>`

    - **Step 4**: Specify the source interface for the bgp session (optional). It is important to understand the traffic flow of BGP packets between peers. The source IP address of the BGP packets still reflects the IP address of the outbound interface. When a BGP packet is received, the router correlates the source IP address of the packet to the IP address configured for that neighbor. If the BGP packet source does not match an entry in the neighbor table, the packet cannot be associated with a neighbor and is discarded. You specify the interface for the BGP session for a specific neighbor with the command `neighbor <ip-address> update-source <interface-id>`

    - **Step 5**: Enable BGP authentication (optional). BGP supports authentication of BGP peers using Message Digest 5 (MD5) authentication hash to prevent manipulation of BGP packets. BGP sessions that do not use authentication could potentially have spoofed updates inserted with false update messages. To enable BGP authentication, place the command `neighbor <ip-address> password <password>` under the neighbor session parameters

    - **Step 6**: Modify the BGP timers (optional). BGP relies on a stable network topology due to the sizing of a routing table. BGP KEEPALIVE and UPDATE messages ensure that the BGP neighbor is established. The default hold timer requires that a packet is received every 3 minutes (180 seconds) to maintain the BGP session. The hold timer is negotiated when the BGP session is first established. By default, BGP sends a KEEPALIVE message to a BGP neighbor every 60 seconds. The BGP keepalive timer and hold timer can be set at the process level or per neighbor session. Some designs may require BGP timers to be set more aggresively or adaptably, depending upon the design. The BGP timers can be modified for a session with the command `neighbor <ip-address> timers <keepalive> holdtime <minimum-holdtime>` 

    - **NOTE**: IOS-XE activates the IPv4 address family by default. This simplifies the configuration in the IPv4 environment because steps 7 and 8 are optional with the default behaviour but may cause confusion when working with other address families. The BGP router configuration command `no bgp default ipv4-unicast` disables the automatic activation of the IPv4 AFI so that steps 7 and 8 are required

    - **Step 7**: Initialize the address family with the BGP router configuration command `address-family <afi> <safi>`. Examples of AFI are IPv4 and IPv6 and examples of SAFIs are unicast and multicast

    - **Step 8**: Activate the address family for the BGP neighbor by using the BGP address family configuration command `neighbor <ip-address> activate`

- **NOTE**: On IOS-XE devices, the default SAFI for IPv4 and IPv6 is unicast and is optional

- Below is shown a topology for a simple eBGP configuration

- Below is demonstrated how to configure R1 and R2 using the IOS default and optional IPv4 AFI modifier CLI syntax. R1 is configured using the default IPv4 address family enabled, and R2 disables the IOS's default IPv4 address family and manually activates it for the neighbor 10.1.12.1

- The command `no bgp default ipv4-unicast` is not necessary on R2, and BGP will work properly for IPv4 prefixes, but using this command makes it easier to standardize behaviour when working with other address families, such as IPv6. Both devices modify the optional BGP session's settings

    - Authentication is enabled with the password CISCOBGP

    - R1 sets the BGP hello timer to 10 seconds and the hold timer to 40 seconds. R2 sets the BGP hello timer to 15 seconds the hold timer to 50 seconds

![simple-ebgp-topology](./simple-ebgp-topology.png)

![basic-bgp-cml-topology](./basic-bgp-cml-topology.png)

- R1:

```
conf t
 router bgp 65100
  neighbor 10.1.2.2 remote-as 65200
  neighbor 10.1.2.2 password CISCOBGP
  neighbor 10.1.2.2 timers 10 40
```

- R2:

```
conf t
 router bgp 65200
  no bgp default ipv4-unicast
  neighbor 10.1.2.1 remote-as 65100
  neighbor 10.1.2.1 password CISCOBGP
  neighbor 10.1.2.1 timers 15 50
  !
  address-family ipv4
   neighbor 10.1.2.1 activate
  exit-address-family
```

#### Verification of BGP Sessions

- You verify a BGP session by using the command `show bgp <afi> <safi> summary`. Below is shown the BGP IPv4 unicast summary

- Notice that the BGP RID and the table version are the first components shown

- The Up/Down column indicates that the BGP session is up for 7 minutes

```
R1(config-router)#do sh bgp ipv4 unicast summ
BGP router identifier 192.168.1.3, local AS number 65100
BGP table version is 5, main routing table version 5
2 networks peaked at 19:06:30 Nov 29 2026 UTC (00:07:14.959 ago)

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.2.2        4        65200      40      51        5    0    0 00:07:30        0
```

- **NOTE**: Earlier commands, such as `show ip bgp summary`, came out before MP-BGP and do not provide a structure for the current multiprotocol capabilities in BGP. Using the AFI and SAFI syntax ensures consistency for the commands, regardless of the information exchanged by BGP

- It will become more apparent when working with address families like IPv6, VPNv4 or VPNv6

- Explanation of the fields from the BGP table

```
Field                       Description

Neighbor                    IP address of the BGP peer

V                           BGP version used by the BGP peer

AS                          Autonomous system number of the BGP peer

MsgRcvd                     Count of messages received from the BGP peer

MsgSent                     Count of messages sent to the BGP peer

TblVer                      Last version of the BGP database sent to the peer

InQ                         Number of messages received from the peer and queued to be processed

OutQ                        Number of messages queued to be sent to the peer

Up/Down                     Length of time the BGP session is established, or the current status if the session is not in an established state

State/PfxRcd                Current BGP peer state and the number of prefixes received from the peer
```

- You can get BGP neighbor session state, timers and other essential peering information by using the command `show bgp <afi> <safi> neighbors <ip-address>` command

- Notice that the BGP hold time has negotiated to 40 based on R1's session settings

```
R2#show bgp ipv4 unicast neighbors 10.1.2.1
BGP neighbor is 10.1.2.1,  remote AS 65100, external link
  BGP version 4, remote router ID 192.168.1.3
  BGP state = Established, up for 00:44:37
  Last read 00:00:02, last write 00:00:07, hold time is 40, keepalive interval is 13 seconds
  Configured hold time is 50, keepalive interval is 15 seconds
  Minimum holdtime from neighbor is 0 seconds
  Neighbor sessions:
    1 active, is not multisession capable (disabled)
  Neighbor capabilities:
    Route refresh: advertised and received(new)
    Four-octets ASN Capability: advertised and received
    Address family IPv4 Unicast: advertised and received
    Enhanced Refresh Capability: advertised and received
    Multisession Capability: 
    Stateful switchover support enabled: NO for session 1
  Message statistics:
    InQ depth is 0
    OutQ depth is 0
    
                         Sent       Rcvd
    Opens:                  1          1
    Notifications:          0          0
    Updates:                1          1
    Keepalives:           215        281
    Route Refresh:          0          0
    Total:                217        283
  Do log neighbor state changes (via global configuration)
  Default minimum time between advertisement runs is 30 seconds

 For address family: IPv4 Unicast
  Session: 10.1.2.1
  BGP table version 1, neighbor version 1/0
  Output queue size : 0
  Index 1, Advertise bit 0
  1 update-group member
  Slow-peer detection is disabled
  Slow-peer split-update-group dynamic is disabled
                                 Sent       Rcvd
  Prefix activity:               ----       ----
    Prefixes Current:               0          0
    Prefixes Total:                 0          0
    Implicit Withdraw:              0          0
    Explicit Withdraw:              0          0
    Used as bestpath:             n/a          0
    Used as multipath:            n/a          0
    Used as secondary:            n/a          0

                                   Outbound    Inbound
  Local Policy Denied Prefixes:    --------    -------
    Total:                                0          0
  Number of NLRIs in the update sent: max 0, min 0
  Last detected as dynamic slow peer: never
  Dynamic slow peer recovered: never
  Refresh Epoch: 1
  Last Sent Refresh Start-of-rib: never
  Last Sent Refresh End-of-rib: never
  Last Received Refresh Start-of-rib: never
  Last Received Refresh End-of-rib: never
                                       Sent       Rcvd
        Refresh activity:              ----       ----
          Refresh Start-of-RIB          0          0
          Refresh End-of-RIB            0          0

  Address tracking is enabled, the RIB does have a route to 10.1.2.1
  Route to peer address reachability Up: 1; Down: 0
    Last notification 00:45:50
  Connections established 1; dropped 0
  Last reset never
  External BGP neighbor configured for connected checks (single-hop no-disable-connected-check)
  Interface associated: GigabitEthernet0/0 (peering address in same link)
  Transport(tcp) path-mtu-discovery is enabled
  Graceful-Restart is disabled
  SSO is disabled
Connection state is ESTAB, I/O status: 1, unread input bytes: 0            
Connection is ECN Disabled, Mininum incoming TTL 0, Outgoing TTL 1
Local host: 10.1.2.2, Local port: 179
Foreign host: 10.1.2.1, Foreign port: 51824
Connection tableid (VRF): 0
Maximum output segment queue size: 50

Enqueued packets for retransmit: 0, input: 0  mis-ordered: 0 (0 bytes)

Event Timers (current time is 0x2A2680):
Timer          Starts    Wakeups            Next
Retrans           217          0             0x0
TimeWait            0          0             0x0
AckHold           283        268             0x0
SendWnd             0          0             0x0
KeepAlive           0          0             0x0
GiveUp              0          0             0x0
PmtuAger            0          0             0x0
DeadWait            0          0             0x0
Linger              0          0             0x0
ProcessQ            0          0             0x0

iss: 1021246906  snduna: 1021251072  sndnxt: 1021251072
irs: 2470564168  rcvnxt: 2470569588

sndwnd:  15149  scale:      0  maxrcvwnd:  16384
rcvwnd:  15358  scale:      0  delrcvwnd:   1026

SRTT: 1000 ms, RTTO: 1003 ms, RTV: 3 ms, KRTT: 0 ms
minRTT: 0 ms, maxRTT: 1000 ms, ACK hold: 200 ms
uptime: 2677613 ms, Sent idletime: 2082 ms, Receive idletime: 2282 ms 
Status Flags: passive open, gen tcbs
Option Flags: nagle, path mtu capable, md5, Retrans timeout
IP Precedence value : 6

Datagrams (max data segment is 1460 bytes):
Rcvd: 499 (out of order: 0), with data: 283, total data bytes: 5419
Sent: 490 (retransmit: 0, fastretransmit: 0, partialack: 0, Second Congestion: 0), with data: 217, total data bytes: 4165
          
 Packets received in fast path: 0, fast processed: 0, slow path: 0
 fast lock acquisition failures: 0, slow path: 0
TCP Semaphore      0x10D788B4  FREE 
```

#### Route Advertisement

- BGP uses three tables for maintaining the network paths and path attributes (PAs) for a prefix

- The following list briefly explains the BGP tables

    - **Adj-RIB-in**: Contains the routes in original form (that is, from before inbound route policies were processed). The table is purged after all route policies are processed to save memory

    - **Loc-RIB**: Contains all the routes that originated locally or were received from other BGP peers. After NLRI routes pass the validity and next-hop reachability check, the BGP best-path algorithm selects the best NLRI for a specific prefix. The Loc-RIB table is the table used for presenting routes to the IP routing table 

    - **Adj-RIB-out**: Contains the routes after outbound route policies have been processed

- You install network prefixes in the BGP Loc-RIB with the command `network <network> mask <subnet-mask> [route-map <route-map-name>]` under the appropriate BGP address family configuration

- The optional `route-map` provides a method to set specific BGP PAs when the prefix installs into the Loc-RIB

- Route maps are discussed later

- The BGP `network` statements do not enable OSPF for a specific interface. Instead, they identify a specific network prefix to be installed into the Loc-RIB table

- After you enter a BGP `network` statement, the BGP process searches the global RIB for an exact network match

- The network can be a connected network, a secondary connected network, or any route from a routing protocol

- After verifying that the `network` statement matches a route in the RIB, the prefix is installed into the Loc-RIB table

- As the BGP prefix is installed into the Loc-RIB, the following BGP PAs are set depending of the RIB prefix type:

    - **Connected network**: The BGP next-hop attribute is set to 0.0.0.0, the BGP Origin attribute is set to i (for IGP), and the BGP weight is set to 32768

    - **Static route or routing protocol**: The BGP next-hop attribute is set to the next-hop IP address in the RIB, the BGP Origin attribute is set to i (for IGP), the BGP weight is set to 32768, and the multi-exit discriminator (MED) is set to the IGP metric

- Not every route in the Loc-RIB table is advertised to a BGP peer

- All routes in the Loc-RIB table follow this process for advertisement to BGP peers:

    - **Step 1**: Verify that the route is valid and that the next-hop address can be resolved in the RIB. If the next-hop check fails, the route remains but does not process further

    - **Step 2**: Process any specific outbound route policies. After processing, if the route was not denied by the outbound policies, the route is maintained in the Adj-RIB-Out for later reference

    - **Step 3**: Advertise the route to BGP peers. If the route's next-hop BGP PA is 0.0.0.0, the next-hop address is changed to the IP address of the BGP session

- Below is illustrated the concept of installing the routes from the RIB via the `network` statement and then advertising them to BGP peers

![bgp-network-statement-advertising-check](./bgp-network-statement-advertising-check.png)

- **NOTE**: By default BGP only advertises the best path to other BGP peers, regardless of the number of routes (that is, NLRI routes) in the BGP Loc-RIB table

- Below, the topology expands on the previous one, where R1 had already an eBGP session established with R2

- Now, R1 has multiple routes learned from static routes, EIGRP, and OSPF

- Notice that R3's loopback was learned through EIGRP, R4's loopback is reached using a static route, and R5's loopback is learned from OSPF

![routes-multiple-protocols-bgp](./routes-multiple-protocols-bgp.png)

![multiple-route-sources-bgp-topology-cml](./multiple-route-sources-bgp-topology-cml.png)

- R1's routing table:

```
R1#show ip route | b Gate
Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 8 subnets, 2 masks
C        10.1.12.0/24 is directly connected, GigabitEthernet0/3
L        10.1.12.1/32 is directly connected, GigabitEthernet0/3
C        10.1.13.0/24 is directly connected, GigabitEthernet0/0
L        10.1.13.1/32 is directly connected, GigabitEthernet0/0
C        10.1.14.0/24 is directly connected, GigabitEthernet0/1
L        10.1.14.1/32 is directly connected, GigabitEthernet0/1
C        10.1.15.0/24 is directly connected, GigabitEthernet0/2
L        10.1.15.1/32 is directly connected, GigabitEthernet0/2
      192.168.1.0/32 is subnetted, 1 subnets
C        192.168.1.1 is directly connected, Loopback0
      192.168.2.0/32 is subnetted, 1 subnets
B        192.168.2.2 [20/0] via 10.1.12.2, 00:39:23
      192.168.3.0/32 is subnetted, 1 subnets
D        192.168.3.3 [90/130816] via 10.1.13.3, 00:37:01, GigabitEthernet0/0
      192.168.4.0/32 is subnetted, 1 subnets
S        192.168.4.4 [1/0] via 10.1.14.4
      192.168.5.0/32 is subnetted, 1 subnets
O        192.168.5.5 [110/2] via 10.1.15.5, 00:31:49, GigabitEthernet0/2
```

- All the routes in R1's routing table can be advertised into BGP

- Below we can see how to advertise the loopback interfaces of R3, R4 and R5 using network statements on R1

- Specifying every prefix that should be advertises seem tedious, so R5's loopback interface is injected into BGP through redistribution of OSPF into BGP

- R2's configuration resides under the `address-family ipv4 unicast` because the default IPv4 unicast address family has been disabled

- R1:

```
conf t
 router bgp 65100
  bgp router-id 192.168.1.1
  neighbor 10.1.12.2 remote-as 65200
  network 10.1.12.0 mask 255.255.255.0
  network 192.168.1.1 mask 255.255.255.255
  network 192.168.3.3 mask 255.255.255.255
  network 192.168.4.4 mask 255.255.255.255
  redistribute ospf 110
```

- R2:

```
conf t
 router bgp 65200
  bgp router-id 192.168.2.2
  no bgp default ipv4-unicast
  neighbor 10.1.12.1 remote-as 65100
  address-family ipv4 unicast
   neighbor 10.1.12.1 activate
   network 10.1.12.0 mask 255.255.255.0
   network 192.168.2.2 mask 255.255.255.255
```

- Redistributing routes learned from IGP into BGP is completely safe; however, redistributing routes learned from BGP into an IGP should be done with caution

- BGP is designed for large scale and can handle a routing table the size of the internet (940000+ prefixes), whereas IGPs could have scalability problems with fewer than 20.000 routes

#### Receiving and Viewing Routes

- Not every prefix in the Loc-RIB table is advertised to a BGP peer or installed into the global RIB when received from a BGP peer

- BGP performs the following route processing steps:

    - **Step 1**: Store the route in the Adj-RIB-In in the original state and apply the inbound route policy, based on the neighbor on which the route was received

    - **Step 2**: Update the Loc-RIB with the latest entry. The Adj-RIB-In is cleared to save memory

    - **Step 3**: Pass a validity check to verify that the route is valid and that the next-hop address is resolvable in the RIB. If the route fails, the route remains in the Loc-RIB but is not processed further

    - **Step 4**: Identify the BGP best path and pass only the best path and it's path attributes to step 5. (Best path selection process is covered later)

    - **Step 5**: Install the best-path route into the RIB, process the outbound route policy, store the non-discarded routes in the Adj-RIB-Out table, and advertise to BGP peers

- Below is shown the complete BGP route processing logic. It includes the receipt of a route from a BGP peer, and the BGP best-path algorithm

- The command `show bgp <afi> <safi>` displays the content of the BGP database (Loc-RIB table) on the router

- Every entry in the BGP Loc-RIB table contains at least one path but could contain multiple paths for the same network prefix

- Below we can see the BGP table on R1 and R2, which contains locally generated routes and routes from R2

```
R1#sh bgp ipv4 uni
BGP table version is 8, local router ID is 192.168.1.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, 
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *    10.1.12.0/24     10.1.12.2                0             0 65200 i
 *>                    0.0.0.0                  0         32768 i
 *>   10.1.15.0/24     0.0.0.0                  0         32768 ?
 *>   192.168.1.1/32   0.0.0.0                  0         32768 i
 *>   192.168.2.2/32   10.1.12.2                0             0 65200 i
 *>   192.168.3.3/32   10.1.13.3           130816         32768 i
 *>   192.168.4.4/32   10.1.14.4                0         32768 i
 *>   192.168.5.5/32   10.1.15.5                2         32768 ?
```

```
R2#sh bgp ipv4 uni
BGP table version is 9, local router ID is 192.168.2.2
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, 
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>   10.1.12.0/24     0.0.0.0                  0         32768 i
 *                     10.1.12.1                0             0 65100 i
 *>   10.1.15.0/24     10.1.12.1                0             0 65100 ?
 *>   192.168.1.1/32   10.1.12.1                0             0 65100 i
 *>   192.168.2.2/32   0.0.0.0                  0         32768 i
 *>   192.168.3.3/32   10.1.12.1           130816             0 65100 i
 *>   192.168.4.4/32   10.1.12.1                0             0 65100 i
 *>   192.168.5.5/32   10.1.12.1                2             0 65100 ?
```

- Notice that on R1 the next hop matches the next hop learned from the RIB, AS_Path is blank, and the Origin code is IGP (for routes learned from the `network` statement) or incomplete (redistributed)

- The metric is carried over from R3 and R5's IGP routing protocols and is indicated as MED

- R2 learns the routes strictly from eBGP and sees only MED and the origin codes

![bgp-database-route-processing](./bgp-database-route-processing.png)

- Below are explained the fields of output in the BGP table

```
Field                               Description

Network                             A list of the prefixes installed in BGP. If multiple paths exist for the same prefix, only the first prefix is listed, and
                                    other paths leave an empty space in the output. 
                                    Valid paths are indicated by the *.
                                    The paths selected as the best path is indicated by an ankle bracket (>)
                                
Next Hop                            A well-known mandatory BGP path attribute that defines the address for the next hop for that specific path

Metric                              Multi-exit discriminator (MED), an optional non-transitive BGP path attribute used in the BGP best-path algorithm
                                    for that specific path

LocPrf                              Local preference is a well-known discretionary BGP path attribute used in the BGP best-path algorithm for that specific path

Weight                              A locally significant Cisco-specific attribute used in the BGP best-path algorithm for that specific path

Path and Origin                     AS_path, a well-known mandatory BGP path attribute used for loop prevention and in the BGP best-path algorithm for that
                                    specific path
                                    Origin, a well-known mandatory BGP path attribute used in the BGP best path algorithm. The value 'i' represents an IGP,
                                    'e' is for EGP, and '?' is for a route that was redistributed into BGP.
```

- The command `show bgp <afi> <safi> <network-prefix>` displays all the paths for a specific prefix and the BGP path attributes for that prefix

- Below are displayed the paths for the 10.1.12.0/24 prefix. The output includes the number of paths and which path is the best path

```
R1#sh bgp ipv4 uni 10.1.12.0
BGP routing table entry for 10.1.12.0/24, version 2
Paths: (2 available, best #2, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  65200
    10.1.12.2 from 10.1.12.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, external
      rx pathid: 0, tx pathid: 0
  Refresh Epoch 1
  Local
    0.0.0.0 from 0.0.0.0 (192.168.1.1)
      Origin IGP, metric 0, localpref 100, weight 32768, valid, sourced, local, best
      rx pathid: 0, tx pathid: 0x0
```

- Below is explained the output from the example output and the corelation of each part of the output with the BGP attributes

- Some of the BGP path attributes may change, depending on the BGP features used

```
Output                                  Description

Paths (2 available, best #2)            Provides a count of BGP paths in the BGP Loc-RIB table and identifies the path selected as the BGP best path
                                        All the paths and the BGP attributes are listed after this

Advertised to update groups             Identifies whether the path was advertised to a BGP peer. BGP neighbors are consolidated into BGP update groups.
                                        If a path is not advertised, 'Not advertised to any peer' is displayed

65200 (1st path)                        This is the AS_Path for the path as it was received or whether the prefix
Local (2nd path)                        was locally advertised

10.1.12.2 from 10.1.12.2                The first entry lists the IP address of the next hop for the prefix. The from field lists the IP address of the
(192.168.2.2)                           advertising router. (This field could change when an external path is learned from an iBGP peer). The number in
                                        paranthesis is the BGP identifier (RID) for the node

Origin IGP                              Origin is a BGP well-known mandatory attribute that states the mechanism for advertising this path. In this instance it
                                        is an internal path

metric 0                                Displays the optional non-transitive BGP attribute MED, also known as the BGP metric

localpref 100                           Displays the well-known discretionary BGP attribute local preference

valid                                   Displays the validity of this path

External (1st path)                     Displays how the path was learned (internal, external or local)
Local (2nd path)
```

- The command `show bgp <afi> <safi> detail` displays the entire BGP table with all the path attributes like those shown above

```
R1#show bgp ipv4 uni det
BGP routing table entry for 10.1.12.0/24, version 2
  Paths: (2 available, best #2, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  65200
    10.1.12.2 from 10.1.12.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, external
      rx pathid: 0, tx pathid: 0
  Refresh Epoch 1
  Local
    0.0.0.0 from 0.0.0.0 (192.168.1.1)
      Origin IGP, metric 0, localpref 100, weight 32768, valid, sourced, local, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 10.1.15.0/24, version 3
  Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  Local
    0.0.0.0 from 0.0.0.0 (192.168.1.1)
      Origin incomplete, metric 0, localpref 100, weight 32768, valid, sourced, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 192.168.1.1/32, version 4
  Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  Local
    0.0.0.0 from 0.0.0.0 (192.168.1.1)
      Origin IGP, metric 0, localpref 100, weight 32768, valid, sourced, local, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 192.168.2.2/32, version 5
  Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  65200
    10.1.12.2 from 10.1.12.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 192.168.3.3/32, version 6
  Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  Local
    10.1.13.3 from 0.0.0.0 (192.168.1.1)
      Origin IGP, metric 130816, localpref 100, weight 32768, valid, sourced, local, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 192.168.4.4/32, version 7
  Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  Local
    10.1.14.4 from 0.0.0.0 (192.168.1.1)
      Origin IGP, metric 0, localpref 100, weight 32768, valid, sourced, local, best
      rx pathid: 0, tx pathid: 0x0
BGP routing table entry for 192.168.5.5/32, version 10
  Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     1         
  Refresh Epoch 1
  Local   
    10.1.15.5 from 0.0.0.0 (192.168.1.1)
      Origin incomplete, metric 2, localpref 100, weight 32768, valid, sourced, best
      rx pathid: 0, tx pathid: 0x0
```

- The Adj-RIB-Out table is a unique table maintained for each BGP peer

- It enables a network engineer to view routes advertised to a specific router

- The command `show bgp <afi> <safi> neighbors <ip-address> advertised-routes` displays the content of the Adj-RIB-Out table for a specific neighbor

- Below is shown the Adj-RIB-Out entries specific to each neighbor

```
R1#sh bgp ipv4 uni nei 10.1.12.2 advertised-routes 
BGP table version is 10, local router ID is 192.168.1.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, 
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>   10.1.12.0/24     0.0.0.0                  0         32768 i
 *>   10.1.15.0/24     0.0.0.0                  0         32768 ?
 *>   192.168.1.1/32   0.0.0.0                  0         32768 i
 *>   192.168.3.3/32   10.1.13.3           130816         32768 i
 *>   192.168.4.4/32   10.1.14.4                0         32768 i
 *>   192.168.5.5/32   10.1.15.5                2         32768 ?

Total number of prefixes 6 
```

- The next-hop address reflects the local router's BGP table and is changed as the route advertises to the peer

```
R2#sh bgp ipv4 uni nei 10.1.12.1 advertised-routes 
BGP table version is 10, local router ID is 192.168.2.2
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, 
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>   10.1.12.0/24     0.0.0.0                  0         32768 i
 *>   192.168.2.2/32   0.0.0.0                  0         32768 i

Total number of prefixes 2 
```

- The command `show bgp <afi> <safi> summary` command is also used to verify the exchange of routes between nodes

```
R1#sh bgp ipv4 uni summ
BGP router identifier 192.168.1.1, local AS number 65100
BGP table version is 10, main routing table version 10
7 network entries using 1008 bytes of memory
8 path entries using 672 bytes of memory
5/5 BGP path/bestpath attribute entries using 800 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 2504 total bytes of memory
BGP activity 8/1 prefixes, 9/1 paths, scan interval 60 secs

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.12.2       4        65200      76      81       10    0    0 01:05:54        2
```

- You display the BGP routes in the global IP routing table by using the command `show ip route bgp`

- Below are shown the BGP routes that have been installed into the routing table

- The routes are from a eBGP session and have an AD of 20, and no metric is present

```
R1#sh ip ro bgp | b Gate
Gateway of last resort is not set

      192.168.2.0/32 is subnetted, 1 subnets
B        192.168.2.2 [20/0] via 10.1.12.2, 01:07:58
```

### Understanding BGP Session Types and Behaviors

- BGP sessions are always point-to-point between two routers and are categorized into two types:

    - *Internal BGP (iBGP) session*: Sessions established with an iBGP router that are in the same AS or that participate in the same BGP confederation.
    iBGP sessions are considered more secure and some of BGPs security measures are lowered compared to eBGP sessions. iBGP prefixes are assigned an administrative distance (AD) of 200 upon being installed in the router's RIB

    - *External BGP (eBGP) session*: Sessions established with a BGP router that are in a different AS. eBGP prefixes are assigned an AD of 20 upon being installed into the router's RIB

- There are other differences on how route advertisements operate with iBGP and eBGP sessions. These are explained shortly

- AD is a rating of the trustworthiness of a routing information source. If a router learns about a route to a destination from more than one routing protocol, and they all have the same prefix length, AD is compared

- The preference is given to the route with the lower AD

#### iBGP

- The need for BGP within an AS typically occurs when multiple routing policies are needed or when transit connectivity is provided between autonomous systems

- In the figure below, AS 65200 provides transit connectivity to AS 65100 and AS 65300. AS 65100 connects at R2, and AS 65300 connects at R4

![as65200-transit-connectivity](./as65200-transit-connectivity.png)

- R2 could form an iBGP session directly with R4, but R3 would not know where to forward traffic to reach AS 65100 or AS 65300 when traffic from either AS reaches R3, as shown below, because R3 would not have the appropriate route forwarding information for the networks in AS 65100 or AS 65300

![ibgp-prefix-advertisement-behaviour](./ibgp-prefix-advertisement-behaviour.png)

- You might assume that redistributing the BGP table into an IGP overcomes the problem, but this is not a viable solution for the following reasons:

    - **Scalability**: The Internet has 940000+ routes IPv4 network prefixes, and continues to increase in size. IGPs cannot scale to that level of routes

    - **Custom routing**: Link-state protocols and distance vector routing protocols use metric as the primary method for route selection. IGP protocols always use this pattern for path selection. BGP uses multiple steps to identify the best path and allows for BGP path attributes to manipulate a prefix's path. The path could be longer, which would normally be deemed suboptimal from an IGP's perspective

    - **Path attributes**: All the BGP path attributes cannot be maintained within the IGP protocols. Only BGP is capable of maintaining the path attribute as the prefix is advertised from one edge of the AS to the other edge

- Using the picture from above as reference, establishing iBGP sessions between all the same routers in a full mesh (R2, R3 and R4 in this case) allows for proper forwarding between AS 65100 and AS 65300

- **NOTE**: Service providers provide transit connectivity. Enterprise organizations are consumers and should not provide transit connectivity between autonomous systems across the Internet

- **NOTE**: Routing principles and designs have changed over the years. In early iBGP deployments where the AS was used as a transit AS, network prefixes could commonly be redistributed into the IGP. To ensure full connectivity in the transit AS, BGP would use synchronization. BGP synchronization is the process of verifying that the BGP route existed in the IGP before the route could be advertised to an eBGP peer. BGP synchronization is no longer a default and is not commonly used

#### iBGP Full Mesh Requirement

- Earlier we have seen the logic of using AS_Path as a loop-detection and prevention mechanism

- AS_Path can be used for detecting loops for eBGP neighbors because the ASN is prepended when advertising to another AS

- However, iBGP peers do not prepend their ASN to AS_Path because the route would fail the validity check and would not install into the IP routing table

- No other method exists for detecting loops with iBGP sessions, and RFC 4271 prohibits the advertisement of a route received from an iBGP peer to another iBGP peer

- RFC 4271 states that all BGP routers in a single AS must be fully meshed to provide a complete loop-free routing table and prevent traffic backholing

- In the figure below, R1, R2 and R3 are all within AS 65100. R1 has an iBGP session with R2, and R2 has an iBGP session with R3

- R1 advertises the 10.1.1.0/24 prefix to R2, which is processed and inserted into R2's BGP table. R2 does not advertise the 10.1.1.0/24 route to R3 because it received the route from an iBGP peer

- To resolve this issue, R1 must form a multi-hop iBGP session to R3 so that R3 can receive the 10.1.1.0/24 route directly from R1

- R1 connects to R3's 10.23.1.3 IP address, and R3 connects to R1's 10.12.1.1 IP address

- R1 and R3 need a static route to the remote peering link, or R2 needs to advertise the 10.12.1.0/24 and 10.23.1.0/24 networks into bgp

![ibgp-prefix-advertisement-behaviour2](./ibgp-prefix-advertisement-behaviour2.png)

![ibgp-route-advert-cml-topology](./ibgp-route-advert-cml-topology.png)

- The disadvantage is that when using BGP to advertise network prefixes, that the neighborship between R1 and R3 will not be up until BGP sessions between R1 and R2 and R1 and R3 converge and the networks are advertised.

#### Peering Using Loopback Addresses

- BGP sessions are sourced by the primary IP addresses of the outbound interface toward the BGP peer by default

- Below, R1, R2 and R3 are a full mesh of iBGP sessions peered by transit links

- In the event of a link failure on the 10.13.1.0/24 network, R3's BGP session with R1 times out and terminates

- R3 loses connectivity to the 10.1.1.0/24 network, even though, R1 and R3 could communicate through R2 (through a multi-hop path)

- The loss of connectivity occurs because iBGP does not advertise routes learned from another iBGP peer, as explained previously

![link-failure-full-mesh-bgp-connectivity](./link-failure-full-mesh-bgp-connectivity.png)

- You can use two solutions to overcome the link failure:

    - Add a second link between each pair of routers (so that three links become six links) and establish two BGP sessions between each pair of routers

    - Configure an IGP on the router's transit links, advertise loopback interfaces into the IGP, and then configure the BGP neighbors to establish a session to the remote router's loopback address

- The second method is more efficient and is the preferable of the two methods

- The loopback interface is virtual and always stays up

- In the event of failure, the session stays intact, and the IGP finds another path to the loopback address, in essence turning a single-hop iBGP session into a multi-hop iBGP session

- Below is ilustrated the concept of peering using loopback addresses after the 10.13.1.0/24 link fails

- R1 and R3 still maintain BGP session connectivity, and routes learned from OSPF allow BGP communication traffic between the loopbacks using R2

- Updating the BGP configuration to connect the session to the IP address of the remote router's loopback address is not enough

- The source IP address of the BGP packets still reflects the IP address of the outbound interface

- When a BGP packet is received, the router correlates the source IP address of the packet to the BGP neighbor table

- If the BGP packet source does not match an entry in the neighbor table, the packet cannot be associated to a neighbor and is discarded

![link-failure-ibgp-sessions-loopback](./link-failure-ibgp-sessions-loopback.png)

- The source of the BGP packets can be set manually to an interface's primary IP address with the BGP session configuration command `neighbor <ip-address> update-source <interface-id>`

- Below is demonstrated the configuration of R1 and R2 from the above topology to peer using the loopback interfaces

- R1 has the default IPv4 address family enabled and R2 does not

- R1:

```
conf t
 router ospf 110
  router-id 192.168.1.1
  network 10.1.12.0 0.0.0.255 area 0
  network 10.1.13.0 0.0.0.255 area 0
  network 192.168.1.1 0.0.0.0 area 0

 router bgp 65100
  bgp router-id 192.168.1.1
  bgp log-neighbor-changes
  network 10.1.1.0 mask 255.255.255.0
  neighbor 192.168.2.2 remote-as 65100
  neighbor 192.168.2.2 update-source Loopback0
  neighbor 192.168.3.3 remote-as 65100
  neighbor 192.168.3.3 update-source Loopback0
```

- R2:

```
conf t
 router ospf 110
  router-id 192.168.2.2
  network 10.1.12.2 0.0.0.0 area 0
  network 10.1.23.2 0.0.0.0 area 0
  network 192.168.2.2 0.0.0.0 area 0

 router bgp 65100
  bgp router-id 192.168.2.2
  bgp log-neighbor-changes
  no bgp default ipv4-unicast
  neighbor 192.168.1.1 remote-as 65100
  neighbor 192.168.1.1 update-source Loopback0
  neighbor 192.168.3.3 remote-as 65100
  neighbor 192.168.3.3 update-source Loopback0
  !
  address-family ipv4
   neighbor 192.168.1.1 activate
   neighbor 192.168.3.3 activate
  exit-address-family
```

- R3:

```
conf t
 router ospf 110
  router-id 192.168.3.3
  network 10.1.13.3 0.0.0.0 area 0
  network 10.1.23.3 0.0.0.0 area 0
  network 192.168.3.3 0.0.0.0 area 0

 router bgp 65100
  bgp router-id 192.168.3.3
  bgp log-neighbor-changes
  no bgp default ipv4-unicast
  neighbor 192.168.1.1 remote-as 65100
  neighbor 192.168.1.1 update-source Loopback0
  neighbor 192.168.2.2 remote-as 65100
  neighbor 192.168.2.2 update-source Loopback0
  !
  address-family ipv4
   neighbor 192.168.1.1 activate
   neighbor 192.168.2.2 activate
  exit-address-family
```

- Below is shown R3's BGP table after peering all three routers using loopback interfaces

- Notice that the next-hop IP address is R1's loopback address (192.168.1.1)

- When R2 and R3 forward packet so the 10.1.1.0/24 network, a recursive lookup is performed to determine the outbound interface for the 192.168.1.1 IP address

```
R3#sh bgp ipv4 uni
BGP table version is 2, local router ID is 192.168.3.3
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, L long-lived-stale,
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>i  10.1.1.0/24      192.168.1.1              0    100      0 i
```

- Sourcing BGP sessions from loopback interfaces eliminates the need to recompute the BGP best-path algorithm if a peering link fails

- It also provides automatic load balancing if there are multiple equal-cost paths through the IGP to the loopback address

#### eBGP

- eBGP peerings are the core component of BGP on the Internet

- eBGP involves the exchange of network prefixes between autonomous systems

- The following behaviours are different on eBGP sessions than on iBGP sessions:

    - The time-to-live (TTL) on eBGP packets is set to 1. BGP packets drop in transit if a multi-hop BGP session is attempted. The TTL on iBGP packets is set to 255, which allows for multi-hop sessions

    - The advertising router modified the BGP next hop to the IP address sourcing the BGP connection

    - The advertising router prepends it's ASN to the existing AS_Path

    - The receiving router verifies that the AS_Path does not contain an ASN that matches the local routers. BGP discards the NLRI if it fails the AS_Path loop prevention check

- The configurations for eBGP and iBGP sessions are fundamentally the same concept that the ASN in the `remote-as` statement is different from the ASN defined in the BGP process

- Below we can see the eBGP and iBGP sessions that would be needed between the routers to allow connectivity between AS 65100 and AS 65300

- Notice that the AS 65200 R2 establishes an iBGP session with R4 to overcome the loop-prevention behaviour of iBGP learned routes

![ebgp-and-ibgp-sessions](./ebgp-and-ibgp-sessions.png)

- An eBGP learned path always has at least one ASN in the AS_Path

- If multiple ASs are listed in the AS_Path, the most recent AS is always prepended (the furthest to the left)

- The BGP attributes for all paths to a specific network prefix can be shown with the command `show bgp ipv4 unicast <network>`

#### eBGP and iBGP Topologies

- Combining eBGP and iBGP sessions can cause confusion in terminology and concepts

- Below is provided a reference topology for clarification of eBGP and iBGP concepts

- R1 and R2 form an eBGP session, R3 and R4 form an eBGP session as well, and R2 and R3 form an iBGP session

- R2 and R3 are iBGP peers and follow the rules of iBGP advertisement, even if the routes are learned from an eBGP peer

- As an eBGP prefix is advertised to an iBGP neighbor, issues may arise with the route passing the validity check and next-hop reachability check, preventing advertisements to other BGP peers

- The most common issue involves the failure of the next-hop accessibility check

- iBGP peers do not modify the next-hop address if the route has a next-hop address other than 0.0.0.0

- The next-hop address must be resolvable in the RIB in order for it to be valid and advertised to other BGP peers

- To demonstrate this concept, R1 and R4 have advertised their loopback interfaces into BGP: 192.168.1.1/32 and 192.168.4.4/32 respectively

- Below we can see the BGP table for all four routers. Notice that the BGP best-path si=ymbol is missing for the 192.168.4.4/32 prefix on R2 and for the 192.168.1.1/32 prefix on R3

![ebgp-and-ibgp-topology](./ebgp-and-ibgp-topology.png)

- R1's BGP table is missing the 192.168.4.4/32 route because the route did not pass R2's next-hop accessibility check, preventing the execution of the BGP best-path algorithm

- R4 advertises the route to R3 with the next-hop address 10.34.1.4, and R3 advertised the route to R2 with the next-hop address 10.34.1.4

- R2 does not have a route for the 10.34.1.4 IP address and deems the next hop inaccessible

- The same logic applies to R1's 192.168.1.1/32 route when advertised towards R4

![ebgp-ibgp-cml-topology](./ebgp-ibgp-cml-topology.png)

- Below are shown the BGP attributes on R3 for the 192.168.1.1/32 route

```
R3#sh bgp ipv4 unicast 192.168.1.1
BGP routing table entry for 192.168.1.1/32, version 0
Paths: (1 available, no best path)
  Not advertised to any peer
  Refresh Epoch 1
  65100
    10.1.12.1 (inaccessible) from 10.1.23.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, internal
      rx pathid: 0, tx pathid: 0
      Updated on Dec 4 2026 12:18:35 UTC
```

- Notice that the route is not advertised to any peers as the next-hop is inaccessible

- To correct this issue, the peering links 10.1.12.0/24 and 10.1.34.0/24 need to be both in R2's and R3's routing table, using either of these techniques:

    - IGP advertisement (Remember to use the passive interface to prevent an accidental adjacency from forming. Most IGPs do not provide the filtering capability provided by BGP)

    - Advertisement of the networks into BGP

- Both techniques allow the routes to pass the next-hop accessibility check

- Below is shown the topology with both transit links advertised into BGP. Notice that this time, all four routes are valid, with a BGP best path selected

![ebgp-ibgp-topology-after-links-advertisement-bgp](./ebgp-ibgp-topology-after-links-advertisement-bgp.png)

- R3 after network advertisement:

```
R3#sh bgp ipv4 uni
BGP table version is 7, local router ID is 192.168.3.3
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, L long-lived-stale,
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>i  10.1.12.0/24     10.1.23.2                0    100      0 i
 *>   10.1.34.0/24     0.0.0.0                  0         32768 i
 *>i  192.168.1.1/32   10.1.12.1                0    100      0 65100 i
 *>   192.168.4.4/32   10.1.34.4                0             0 65400 i

 R3#sh bgp ipv4 uni 192.168.1.1
BGP routing table entry for 192.168.1.1/32, version 6
Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     2         
  Refresh Epoch 3
  65100
    10.1.12.1 from 10.1.23.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
      Updated on Dec 4 2026 12:48:39 UTC
```

- R2 after network advertisement:

```
R2(config-router-af)#do sh bgp ipv4 uni
BGP table version is 5, local router ID is 192.168.2.2
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, L long-lived-stale,
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>   10.1.12.0/24     0.0.0.0                  0         32768 i
 *>i  10.1.34.0/24     10.1.23.3                0    100      0 i
 *>   192.168.1.1/32   10.1.12.1                0             0 65100 i
 *>i  192.168.4.4/32   10.1.34.4                0    100      0 65400 i

 R2(config-router-af)#do sh bgp ipv4 uni 192.168.4.4
BGP routing table entry for 192.168.4.4/32, version 5
Paths: (1 available, best #1, table default)
  Advertised to update-groups:
     5         
  Refresh Epoch 6
  65400
    10.1.34.4 from 10.1.23.3 (192.168.3.3)
      Origin IGP, metric 0, localpref 100, valid, internal, best
      rx pathid: 0, tx pathid: 0x0
      Updated on Dec 4 2026 12:48:40 UTC
```

Configuration:

```
R1#sh run | s router bgp
router bgp 65100
 bgp router-id 192.168.1.1
 bgp log-neighbor-changes
 network 192.168.1.1 mask 255.255.255.255
 neighbor 10.1.12.2 remote-as 65200

R2(config-router-af)#do sh run | s router bgp
router bgp 65200
 bgp router-id 192.168.2.2
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.12.1 remote-as 65100
 neighbor 10.1.23.3 remote-as 65200
 !
 address-family ipv4
  network 10.1.12.0 mask 255.255.255.0
  neighbor 10.1.12.1 activate
  neighbor 10.1.23.3 activate
 exit-address-family

R3#sh run | s router bgp
router bgp 65200
 bgp router-id 192.168.3.3
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.23.2 remote-as 65200
 neighbor 10.1.34.4 remote-as 65400
 !
 address-family ipv4
  network 10.1.34.0 mask 255.255.255.0
  neighbor 10.1.23.2 activate
  neighbor 10.1.34.4 activate
 exit-address-family

R4#sh run | s router bgp
router bgp 65400
 bgp router-id 192.168.4.4
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.34.3 remote-as 65200
 !
 address-family ipv4
  network 192.168.4.4 mask 255.255.255.255
  neighbor 10.1.34.3 activate
 exit-address-family
```

#### Next-Hop Manipulation

- Imagine that a service provider network has 500 routers, and every router has 200 eBGP peering links

- To ensure that the next-hop is reachable to the iBGP peers, the provider needs the advertisement of 100.000 peering networks in BGP or an IGP consuming router resources

- Another technique to ensure that the next-hop address check passes without advertising peering networks into a routing protocol involves the modification of the next-hop address

- The next-hop IP address can be modified in inbound or outbound neighbor routing policies

- Managing next-hop IP addresses in a routing policy can be a complicated task

- You can use the `next-hop-self` feature to modify the next-hop address in the NLRI for external BGP prefixes in the IP address sourcing the BGP session

- The command `neighbor <ip-address> next-hop-self [all]` is used for each neighbor under the address family configuration

- The `next-hop-self` feature does not modify the next hop address for iBGP prefixes by default

- IOS-XE nodes can append the optional `all` keyword, which modifies the next-hop address on iBGP prefixes too

- Below we can see the configuration for R2 and R3 so that eBGP peer links do not need to be advertised into BGP

- R2:

```
conf t
 router bgp 65200
  address-family ipv4
   no network 10.1.12.0 mask 255.255.255.0
   neighbor 10.1.23.3 next-hop-self
```

R2 config (with ipv4-unicast AF enabled by default):

```
conf t
 router bgp 65200
  no network 10.1.12.0 mask 255.255.255.0
  neighbor 10.1.23.3 next-hop-self
```

- R3:

```
conf t
 router bgp 65200
  address-family ipv4
   no network 10.1.34.0 mask 255.255.255.0
   neighbor 10.1.23.2 next-hop-self
```

- Below is shown the topology and the BGP table for all four routers

- R1 advertises the 192.168.1.1/32 to R2 which installs the 192.168.1.1/32 route with a next hop of the peering link (10.1.12.1). R2 advertises the eBGP route to R3 with a next-hop-self, which is the IP address R3 established with R2 (10.1.23.2). R3 now shows the route with a next-hop 10.1.23.2 and advertises the route to R4

- R4 installs the route with a next-hop of the peering address because it is an eBGP learned route

- The same process occurs for the 192.168.4.4/32 route as it is advertised towards AS 65100

![ibgp-ebgp-advertisement-with-next-hop-self](./ibgp-ebgp-advertisement-with-next-hop-self.png)

#### Next-Hop Manipulation Using Route Maps

- With BGP you can assign route maps `in` or `out` of a neighbor

- You can also set/override the next hop advertised by the peer using route maps

- Example on R2 and R3:

- R2:

```
conf t
 ip prefix-list MATCH-BGP seq 5 permit 192.168.1.1/32
 !
 route-map SET-NEXT-HOP permit 10 
  match ip address prefix-list MATCH-BGP
  set ip next-hop peer-address

 router bgp 65200
  address-family ipv4
   neighbor 10.1.23.3 route-map SET-NEXT-HOP out
```

- R3:

```
conf t
 ip prefix-list MATCH-BGP seq 5 permit 192.168.4.4/32
 !
 route-map SET-NEXT-HOP permit 10 
  match ip address prefix-list MATCH-BGP
  set ip next-hop peer-address
 !
 router bgp 65200
  address-family ipv4
   neighbor 10.1.23.2 route-map SET-NEXT-HOP out
```

#### iBGP Scalability Enhancements

- The inability of BGP to advertise a route learned from one iBGP peer to another iBGP peer can lead to scalability issues within an AS

- The formula n(n - 1)/2 provides the number of sessions required, where n represents the number of routers

- A full mesh topology of 5 routers requires 10 sessions, and a topology of 10 routers requires 45 sessions

- iBGP scalability becomes an issue for large networks

#### Route Reflectors

- RFC 1966 introduces the idea that an iBGP peering can be configured so that it reflects routes to another iBGP peer

- The router that is reflecting routes is known as a *route reflector* (RR) and the router that is receiving reflected routes is a *route reflector client*

- Route reflectors and route reflection involves three basic rules:

    - **Rule 1**: If an RR receives an NLRI from a non-RR client, the RR advertises the NLRI to an RR client. It does not advertise the NLRI to a non-RR client

    - **Rule 2**: If an RR receives an NLRI from a RR client, it advertises the NLRI to RR clients and non-RR clients

    - **Rule 3**: If an RR receives a route from an eBGP peer, it advertises the route to RR clients and non-RR clients

- Below we can see the route reflector rules

![bgp-route-reflector-rules](./bgp-route-reflector-rules.png)

#### Route Reflector Configuration

- Only route reflectors are aware of the change in behaviour because no additional BGP configuration is performed on route reflector clients

- BGP route reflection is specific to each address family. The command `neighbor <ip-address> route-reflector-client` is used under the neighbor address family configuration

- Below is shown a simple iBGP topology to demonstrate the configuration of a route reflector and the route reflector clients

- R1 is a route reflector client to R2, and R4 is a route reflector client to R3

- R2 and R3 have normal iBGP peering

![bgp-route-reflectors-topology](./bgp-route-reflectors-topology.png)

- Below is shown the relevant BGP configuration for R1, R2, R3 and R4

- R1 and R2 are configured with the default IPv4 address family enabled, and R3 and R4 have the default IPv4 address family disabled

- Notice that the route reflector clients are configured only on R2 and R3

- R1 explicitly advertises the 10.1.1.0/24 route with a `network` statement

![ibgp-route-reflectors-cml-topology](./ibgp-route-reflectors-cml-topology.png)

- R1 and R2 - default ipv4 address family enabled:

```
R1(config-router)#do sh run | s router bgp
router bgp 65100
 bgp router-id 1.1.1.1
 bgp log-neighbor-changes
 network 10.1.1.0 mask 255.255.255.0
 redistribute connected
 neighbor 10.1.12.2 remote-as 65100
```

```
R2(config-router)#do sh run | s router bgp
router bgp 65100
 bgp router-id 2.2.2.2
 bgp log-neighbor-changes
 redistribute connected
 neighbor 10.1.12.1 remote-as 65100
 neighbor 10.1.12.1 route-reflector-client
 neighbor 10.1.23.3 remote-as 65100
```

- R3 and R4 - default ipv4 address family disabled:

```
R3(config-router-af)#do sh run | s router bgp
router bgp 65100
 bgp router-id 3.3.3.3
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.23.2 remote-as 65100
 neighbor 10.1.34.4 remote-as 65100
 !
 address-family ipv4
  redistribute connected
  neighbor 10.1.23.2 activate
  neighbor 10.1.34.4 activate
  neighbor 10.1.34.4 route-reflector-client
 exit-address-family
```

```
R4(config-router-af)#do sh run | s router bgp
router bgp 65100
 bgp router-id 4.4.4.4
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.34.3 remote-as 65100
 !
 address-family ipv4
  network 10.4.4.0 mask 255.255.255.0
  neighbor 10.1.34.3 activate
 exit-address-family
```

- Below is shown the topology with the route reflector and route reflector client roles to demonstrate the rules of a route reflector in action

- R1 advertises the 10.1.1.0/24 route to R2 as a nornal iBGP advertisement

- R2 receives and advertises the 10.1.1.0/24 route using the route reflector rule 2 as just explained (a non-route reflector client)

- R3 receives and advertises the 10.1.1.0/24 route using the route reflector rule 1 as explained to R4 (a route reflector client)

![route-reflector-rules-in-topology](./route-reflector-rules-in-topology.png)

- Below is shown the BGP table on all routers for the 10.1.1.0/24 prefix

- Notice that the next hop IP address changes upon the route's reinstalation into R2's BGP table, but it remains the same on R2, R3 and R4

```
R1#sh bgp ipv4 uni | i Network|10.1.1.0
     Network          Next Hop            Metric LocPrf Weight Path
 *>   10.1.1.0/24      0.0.0.0                  0         32768 i
-------
R2#sh bgp ipv4 uni | i Network|10.1.1.0
     Network          Next Hop            Metric LocPrf Weight Path
 *>i  10.1.1.0/24      10.1.12.1                0    100      0 i
-------
R3#sh bgp ipv4 uni | i Network|10.1.1.0
     Network          Next Hop            Metric LocPrf Weight Path
 *>i  10.1.1.0/24      10.1.12.1                0    100      0 i
-------
R4#sh bgp ipv4 uni | i Network|10.1.1.0
     Network          Next Hop            Metric LocPrf Weight Path
 *>i  10.1.1.0/24      10.1.12.1                0    100      0 i
```

- Notice the i imediately after the best-path indicator (>) on R2, R3 and R4. This indicates that the prefix is learned through iBGP

#### Loop Prevention in Route Reflectors

- Removing the full mesh requirement in an iBGP topology introduces the potential for routing loops

- When RFC 1966 was drafted, two other BGP route reflector-specific attributes were added to prevent loops:

    - **Originator**: This optional non-transitive BGP attribute is created by the first route reflector and sets the value to the RID of the router that injected/advertised the prefix into the AS. If Originator is already populated on a route, it should not be overwritten. If a router receives a route with it's RID in the Originator attribute, the route is discarded

    - **Cluster List**: This non-transitive BGP attribute is updated by the route reflector. This attribute is appended (not overwritten) by the route reflector with it's cluster ID. By default this is the BGP identifier. If a route reflector receives a route with it's Cluster ID in the Cluster List attribute, the route is discarded

- Below are shown all the BGP path attributes for the 10.1.1.0/24 route on R4. Notice that the Originator and Cluster List attributes are populated appropriately for the prefix

```
R4(config-router)#do sh bgp ipv4 uni 10.1.1.0/24
BGP routing table entry for 10.1.1.0/24, version 10
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  Local
    10.1.12.1 from 10.1.34.3 (192.168.3.3)
      Origin IGP, metric 0, localpref 100, valid, internal, best
      Originator: 192.168.1.1, Cluster list: 192.168.3.3, 192.168.2.2
      rx pathid: 0, tx pathid: 0x0
```

```
R1(config-router)#do sh bgp ipv4 uni 10.4.4.0/24
BGP routing table entry for 10.4.4.0/24, version 34
Paths: (1 available, best #1, table default)
  Not advertised to any peer
  Refresh Epoch 1
  Local
    10.1.34.4 from 10.1.12.2 (192.168.2.2)
      Origin IGP, metric 0, localpref 100, valid, internal, best
      Originator: 192.168.4.4, Cluster list: 192.168.2.2, 192.168.3.3
      rx pathid: 0, tx pathid: 0x0
```

#### Confederations

- RFC 3065 introduced the concept of BGP confederations as an alternative solution to the iBGP full mesh scalability issues shown earlier

- A confederation consists of sub-ASs known as member ASs that combine into a larger AS known as AS confederation

- Member ASs normally use ASNs from the private ASN range (64512-65534)

- eBGP peers from the confederation have no knowledge that they are peering with a confederation, and they reference the confederation identifier in their configuration

- Below we can see a BGP confederation with a confederation identifier AS 200

- The member ASs are AS 65100 and AS 65200

- R3 provides route reflection in member AS 65100

- Follow these steps to configure a BGP confederation:

    - **Step 1**: Initialize the BGP process with the global command `router bgp <member-asn>`

    - **Step 2**: Identify the BGP confederations with the command `bgp confederation identifier <as-number>`

    - **Step 3**: On routers that directly peer with another member AS, identify the peering member AS with `bgp confederation peers <member-asn>`

    - **Step 4**: Configure BGP confederation members as normal and then following the normal BGP configuration guidelines for the remaining configuration

![bgp-confederations-cml-topology](./bgp-confederations-cml-topology.png)

- Configuration:

```
R1#sh run | s router bgp
router bgp 100
 bgp router-id 1.1.1.1
 bgp log-neighbor-changes
 network 1.1.1.1 mask 255.255.255.255
 neighbor 10.1.12.2 remote-as 200
--------
R2(config-router-af)#do sh run | s router bgp
router bgp 65100
 bgp log-neighbor-changes
 bgp confederation identifier 200
 bgp confederation peers 65200 
 no bgp default ipv4-unicast
 neighbor 10.1.12.1 remote-as 100
 neighbor 10.1.23.3 remote-as 65100
 neighbor 10.1.25.5 remote-as 65200
 !
 address-family ipv4
  network 2.2.2.2 mask 255.255.255.255
  neighbor 10.1.12.1 activate
  neighbor 10.1.23.3 activate
  neighbor 10.1.25.5 activate
 exit-address-family
--------
R3#sh run | s router bgp
router bgp 65100
 bgp log-neighbor-changes
 bgp confederation identifier 200
 no bgp default ipv4-unicast
 neighbor 10.1.23.2 remote-as 65100
 neighbor 10.1.34.4 remote-as 65100
 !
 address-family ipv4
  network 3.3.3.3 mask 255.255.255.255
  neighbor 10.1.23.2 activate
  neighbor 10.1.23.2 route-reflector-client
  neighbor 10.1.34.4 activate
  neighbor 10.1.34.4 route-reflector-client
 exit-address-family
--------
R4#sh run | s router bgp
router bgp 65100
 bgp router-id 4.4.4.4
 bgp log-neighbor-changes
 bgp confederation identifier 200
 bgp confederation peers 65200 
 no bgp default ipv4-unicast
 neighbor 10.1.34.3 remote-as 65100
 neighbor 10.1.46.6 remote-as 65200
 !
 address-family ipv4
  network 4.4.4.4 mask 255.255.255.255
  neighbor 10.1.34.3 activate
  neighbor 10.1.46.6 activate
 exit-address-family
--------
R5#sh run | s router bgp
router bgp 65200
 bgp log-neighbor-changes
 bgp confederation identifier 200
 bgp confederation peers 65100 
 no bgp default ipv4-unicast
 neighbor 10.1.25.2 remote-as 65100
 neighbor 10.1.56.6 remote-as 65200
 !
 address-family ipv4
  network 5.5.5.5 mask 255.255.255.255
  neighbor 10.1.25.2 activate
  neighbor 10.1.56.6 activate
 exit-address-family
--------
R6#sh run | s router bgp
router bgp 65200
 bgp log-neighbor-changes
 bgp confederation identifier 200
 bgp confederation peers 65100 
 no bgp default ipv4-unicast
 neighbor 10.1.46.4 remote-as 65100
 neighbor 10.1.56.5 remote-as 65200
 neighbor 10.1.67.7 remote-as 300
 !
 address-family ipv4
  network 6.6.6.6 mask 255.255.255.255
  neighbor 10.1.46.4 activate
  neighbor 10.1.56.5 activate
  neighbor 10.1.67.7 activate
 exit-address-family
---------
R7#sh run | s router bgp
router bgp 300
 bgp router-id 7.7.7.7
 bgp log-neighbor-changes
 network 7.7.7.7 mask 255.255.255.255
 neighbor 10.1.67.6 remote-as 200
```

- Confederations share behaviours from both iBGP sessions and eBGP sessions but have the following differences:

    - The AS_Path attribute contains a subfield called AS_CONFED_SEQUENCE. AS_CONFED_SEQUENCE is displayed in parantheses before any external ASNs in AS_Path. As the route passes from member AS to member AS, AS_CONFED_SEQUENCE is appened to contain the member AS ASNs. The AS_CONFED_SEQUENCE attibute is used to prevent loops but is not used (counted) when chosing the shortest AS_Path

    - Route reflectors can be used within the member AS as in normal iBGP peerings

    - The BGP MED attribute is transitive to all other member ASs but do not leave the confederation

    - The LOCAL_PREF attribute is transitive to all other member ASs but does not leave the confederation

    - The next-hop address for external confederation routes does not change as the the route is exchanged between member ASs

    - AS_CONFED_SEQUENCE is removed from AS_Path when the route is advertised outside the confederation

- Below is shown R1's BGP table, which displays all the routes advertised in this topology

- Notice that R2 removed the member AS ASNs from the route as it is advertised externally

- AS 100 is not aware that AS 200 is a confederation

- (Here all the connected networks on all the routers are redistributed into BGP)

```
R1(config-router)#do sh bgp ipv4 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   1.1.1.1/32       0.0.0.0                  0         32768 i
 *>   2.2.2.2/32       10.1.12.2                0             0 200 i
 *>   3.3.3.3/32       10.1.12.2                              0 200 i
 *>   4.4.4.4/32       10.1.12.2                              0 200 i
 *>   5.5.5.5/32       10.1.12.2                              0 200 i
 *>   6.6.6.6/32       10.1.12.2                              0 200 i
 *>   7.7.7.7/32       10.1.12.2                              0 200 300 i
 *    10.1.12.0/24     10.1.12.2                0             0 200 ?
 *>                    0.0.0.0                  0         32768 ?
 *>   10.1.23.0/24     10.1.12.2                0             0 200 ?
 *>   10.1.25.0/24     10.1.12.2                0             0 200 ?
 *>   10.1.34.0/24     10.1.12.2                              0 200 ?
 *>   10.1.46.0/24     10.1.12.2                              0 200 ?
 *>   10.1.56.0/24     10.1.12.2                              0 200 ?
 *>   10.1.67.0/24     10.1.12.2                              0 200 ?
```

- Below is shown R2's BGP table, which participates in the member AS 65100

- Notice that the next-hop IP address is not modified for the 7.7.7.7/32 prefix that was advertised by R7, even though it passes a different member AS. AS_CONFED_SEQUENCE is listed in parantheses to indicate that it passes through sub AS 65200 in the AS 200 confederation

```
R2(config-router-af)#do sh bgp ipv4 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   1.1.1.1/32       10.1.12.1                0             0 100 i
 *>   2.2.2.2/32       0.0.0.0                  0         32768 i
 *>i  3.3.3.3/32       10.1.23.3                0    100      0 i
 *>i  4.4.4.4/32       10.1.34.4                0    100      0 i
 *>   5.5.5.5/32       10.1.25.5                0    100      0 (65200) i
 * i  6.6.6.6/32       10.1.46.6                0    100      0 (65200) i
 *>                    10.1.56.6                0    100      0 (65200) i
 *>i  7.7.7.7/32       10.1.67.7                0    100      0 (65200) 300 i
 *                     10.1.56.6                0    100      0 (65200) 300 i
 *>   10.1.12.0/24     0.0.0.0                  0         32768 ?
 *                     10.1.12.1                0             0 100 ?
 * i  10.1.23.0/24     10.1.23.3                0    100      0 ?
 *>                    0.0.0.0                  0         32768 ?
 *    10.1.25.0/24     10.1.25.5                0    100      0 (65200) ?
 *>                    0.0.0.0                  0         32768 ?
 r>i  10.1.34.0/24     10.1.23.3                0    100      0 ?
 r    10.1.46.0/24     10.1.56.6                0    100      0 (65200) ?
 r>i                   10.1.34.4                0    100      0 ?
 r>   10.1.56.0/24     10.1.25.5                0    100      0 (65200) ?
 * i  10.1.67.0/24     10.1.46.6                0    100      0 (65200) ?
 *>                    10.1.56.6                0    100      0 (65200) ?
```

- Below is shown the full path information from the perspective of R4 for the 7.7.7.7/32 route that was advertised from R7

- Notice that the path information includes the attribute confed-internal or confed-external, based on whether the route was received within the same AS or a different one

```
R4#sh bgp ipv4 uni 7.7.7.7/32
BGP routing table entry for 7.7.7.7/32, version 45
Paths: (2 available, best #1, table default)
  Advertised to update-groups:
     3         
  Refresh Epoch 1
  (65200) 300
    10.1.67.7 from 10.1.34.3 (3.3.3.3)
      Origin IGP, metric 0, localpref 100, valid, confed-internal, best
      Originator: 2.2.2.2, Cluster list: 3.3.3.3
      rx pathid: 0, tx pathid: 0x0
      Updated on Dec 12 2026 19:40:48 UTC
  Refresh Epoch 1
  (65200) 300
    10.1.67.7 from 10.1.46.6 (6.6.6.6)
      Origin IGP, metric 0, localpref 100, valid, confed-external
      rx pathid: 0, tx pathid: 0
      Updated on Dec 12 2026 19:40:26 UTC
```

### Multiprotocol BGP for IPv6

- Multiprotocol BGP (MP-BGP) enables BGP to carry NLRI for multiple protocols, such as IPv4, IPv6, and Multiprotocol Label Switching (MPLS) Layer 3 Virtual Private Network (L3VPN)

- RFC 4760 defines the following new features

    - New address family identifier (AFI) model

    - New BGPv4 optional and non-transitive attributes:

        - Multiprotocol reachable NLRI: Describes IPv6 route information

        - Multiprotocol unreachable NLRI: Withdrawns the IPv6 route from service

- These attributes are optional and non-transitive, so if an older router does not understand the attributes, the information can just be ignored

- All the same underlying IPv4 path vector routing protocol features and rules also apply to MP-BGP for IPv6

- MP-BGP for IPv6 continues to use the same well-known TCP port 179 for session peering that BGP uses for IPv4

- During the initial open message negotiation, the BGP peer routers exchange capabilities

- MP-BGP extension include an AFI that describes the supported protocols, along with SAFI attribute fields that describe whether the prefix applies to the unicast or multicast routing table:

    - **IPv4 Unicast**: AFI:1, SAFI:1

    - **IPv6 Unicast**: AFI:2, SAFI:1

- Below is a simple topology with three different ASs and R2 forming an eBGP session with R1 and R3

- The link-local addresses have been configured from the defined link-local range FE80::/10

- All of R1's links are configured to FE80::1, all of R2's links are set to FE80::2, and all R3's links are configured to FE80::3

![ipv6-bgp-sample-topology](./ipv6-bgp-sample-topology.png)

- All the BGP configuration rules demonstrated earlier apply with IPv6, except that the IPv6 address family must be initialized, and the neighbor is activated

- Routers with only IPv6 addressing must statically define the BGP RID to allow sessions to form

- The protocol used to establish the BGP session is independent of the AFI/SAFI route advertisements

- The TCP session used by BGP is a Layer 4 protocol, and it can use either IPv4 or IPv6 address to form an adjaacency and exchange routes

- Unique local unicast addressing is the recommended method for BGP peering to avoid operational complexity

- BGP peering using the link-local address may introduce risk if the address is not manually assigned to an interface

- A hardware failure or cable move would change the MAC address, resulting in a new link-local address

- This would cause the session to fail because the stateless address autoconfiguration would generate a new ip address

- Below we can see the IPv6 BGP configuration for R1, R2 and R3

- The peering uses global unicast addressing to establish the session

- The BGP RID has been set to the IPv4 loopback address format 

- R1 advertises all it's networks through redistribution, and R2 and R3 use the `network` statement to advertise all their connected networks

```
R1#sh run | s router bgp
router bgp 65100
 bgp router-id 192.168.1.1
 bgp log-neighbor-changes
 neighbor 2001:DB8:0:12::2 remote-as 65200
 !
 address-family ipv6
  redistribute connected
  neighbor 2001:DB8:0:12::2 activate
 exit-address-family
---------
R2#sh run | s router bgp
router bgp 65200
 bgp router-id 192.168.2.2
 bgp log-neighbor-changes
 neighbor 2001:DB8:0:12::1 remote-as 65100
 neighbor 2001:DB8:0:23::3 remote-as 65300
 !
 address-family ipv6
  network 2001:DB8::2/128
  network 2001:DB8:0:12::/64
  network 2001:DB8:0:23::/64
  neighbor 2001:DB8:0:12::1 activate
  neighbor 2001:DB8:0:23::3 activate
 exit-address-family
---------
R3#sh run | s router bgp 
router bgp 65300
 bgp router-id 192.168.3.3
 bgp log-neighbor-changes
 neighbor 2001:DB8:0:23::2 remote-as 65200
 !
 address-family ipv6
  network 2001:DB8::3/128
  network 2001:DB8:0:3::/64
  network 2001:DB8:0:23::/64
  neighbor 2001:DB8:0:23::2 activate
 exit-address-family
---------
```

- IPv4 unicast routing capability is advertised by default in IOS-XE unless the neighbor is specifically shut down within the IPv4 address family or globally within the BGP process with the command `no bgp default ipv4-unicast`

- Routers negotiate AFI capabilities during the initial BGP session negotiation

- The command `show bgp ipv6 unicast neighbors <ip-address> [detail]` displays detailed information about whether the IPv6 capabilities were negotiated successfully 

- Below are shown the attributes that should be examined for IPv6 session establishment and route advertisement

```
R1#sh bgp ipv6 uni nei 2001:db8:0:12::2 
BGP neighbor is 2001:DB8:0:12::2,  remote AS 65200, external link
  BGP version 4, remote router ID 192.168.2.2
  BGP state = Established, up for 00:44:11
  Last read 00:00:31, last write 00:00:03, hold time is 180, keepalive interval is 60 seconds
  Neighbor sessions:
    1 active, is not multisession capable (disabled)
  Neighbor capabilities:
    Route refresh: advertised and received(new)
    Four-octets ASN Capability: advertised and received
    Address family IPv6 Unicast: advertised and received !!!
    Enhanced Refresh Capability: advertised and received
    Multisession Capability: 
    Stateful switchover support enabled: NO for session 1
  Message statistics:
    InQ depth is 0
    OutQ depth is 0
    
                         Sent       Rcvd
    Opens:                  1          1
    Notifications:          0          0
    Updates:                3          4
    Keepalives:            50         47
    Route Refresh:          0          1
    Total:                 56         55
  Do log neighbor state changes (via global configuration)
  Default minimum time between advertisement runs is 30 seconds

 For address family: IPv6 Unicast !!!
  Session: 2001:DB8:0:12::2
  BGP table version 8, neighbor version 8/0
  Output queue size : 0
  Index 1, Advertise bit 0
  1 update-group member
  Slow-peer detection is disabled
  Slow-peer split-update-group dynamic is disabled
                                 Sent       Rcvd
  Prefix activity:               ----       ----
    Prefixes Current:               3          5 (Consumes 540 bytes)
    Prefixes Total:                 6          8
    Implicit Withdraw:              3          3
    Explicit Withdraw:              0          0
    Used as bestpath:             n/a          4
    Used as multipath:            n/a          0
    Used as secondary:            n/a          0
          
                                   Outbound    Inbound
  Local Policy Denied Prefixes:    --------    -------
    Bestpath from this peer:              6        n/a
    Total:                                6          0
  Number of NLRIs in the update sent: max 3, min 0
  Last detected as dynamic slow peer: never
  Dynamic slow peer recovered: never
  Refresh Epoch: 2
  Last Sent Refresh Start-of-rib: 00:42:25
  Last Sent Refresh End-of-rib: 00:42:25
  Refresh-Out took 0 seconds
  Last Received Refresh Start-of-rib: 00:42:26
  Last Received Refresh End-of-rib: 00:42:26
  Refresh-In took 0 seconds
                                       Sent       Rcvd
        Refresh activity:              ----       ----
          Refresh Start-of-RIB          1          1
          Refresh End-of-RIB            1          1

  Address tracking is enabled, the RIB does have a route to 2001:DB8:0:12::2
  Route to peer address reachability Up: 1; Down: 0
    Last notification 00:45:53
  Connections established 1; dropped 0
  Last reset never
  External BGP neighbor configured for connected checks (single-hop no-disable-connected-check)
  Interface associated: GigabitEthernet0/1 (peering address in same link)
  Transport(tcp) path-mtu-discovery is enabled
  Graceful-Restart is disabled
  SSO is disabled
Connection state is ESTAB, I/O status: 1, unread input bytes: 0            
Connection is ECN Disabled, Mininum incoming TTL 0, Outgoing TTL 1
Local host: 2001:DB8:0:12::1, Local port: 35664
Foreign host: 2001:DB8:0:12::2, Foreign port: 179
Connection tableid (VRF): 0
Maximum output segment queue size: 50

Enqueued packets for retransmit: 0, input: 0  mis-ordered: 0 (0 bytes)

Event Timers (current time is 0x3E06BB):
Timer          Starts    Wakeups            Next
Retrans            53          0             0x0
TimeWait            0          0             0x0
AckHold            53         49             0x0
SendWnd             0          0             0x0
KeepAlive           0          0             0x0
GiveUp              0          0             0x0
PmtuAger         1781       1780        0x3E0797
DeadWait            0          0             0x0
Linger              0          0             0x0
ProcessQ            0          0             0x0

iss: 1824522597  snduna: 1824523916  sndnxt: 1824523916
irs: 1163126095  rcvnxt: 1163127486

sndwnd:  15066  scale:      0  maxrcvwnd:  16384
rcvwnd:  14994  scale:      0  delrcvwnd:   1390

SRTT: 999 ms, RTTO: 1007 ms, RTV: 8 ms, KRTT: 0 ms
minRTT: 0 ms, maxRTT: 1000 ms, ACK hold: 200 ms
uptime: 2651218 ms, Sent idletime: 3155 ms, Receive idletime: 2955 ms 
Status Flags: active open
Option Flags: nagle, path mtu capable
IP Precedence value : 6

Datagrams (max data segment is 1440 bytes):
Rcvd: 107 (out of order: 0), with data: 54, total data bytes: 1390
Sent: 107 (retransmit: 0, fastretransmit: 0, partialack: 0, Second Congestion: 0), with data: 107, total data bytes: 5606
          
 Packets received in fast path: 0, fast processed: 0, slow path: 0
 fast lock acquisition failures: 0, slow path: 0
TCP Semaphore      0x111D8ADC  FREE 
```

- The command `show bgp ipv6 unicast summary` displays a status message of the sessions, including the number of prefixes that have been exchanged and the session uptime

- Below is shown the IPv6 AFI neighbor status for R2

- Notice that the two sessions have been up for about 45 minutes

- Neighbor 2001:db8:0:12::1 is advertising three prefixes, and neighbor 2001:db8:0:23::3 is advertising three prefixes

```
R2#sh bgp ipv6 uni summ
BGP router identifier 192.168.2.2, local AS number 65200
BGP table version is 9, main routing table version 9
7 network entries using 1176 bytes of memory
9 path entries using 972 bytes of memory
3/3 BGP path/bestpath attribute entries using 480 bytes of memory
2 BGP AS-PATH entries using 48 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 2676 total bytes of memory
BGP activity 9/2 prefixes, 12/3 paths, scan interval 60 secs

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
2001:DB8:0:12::1
                4        65100      60      59        9    0    0 00:48:01        3
2001:DB8:0:23::3
                4        65300      52      56        9    0    0 00:43:49        3
```

- Below is shown the IPv6 BGP table for R1, R2 anb R3

- Notice that some of the prefixes include the unspecified address as the next hop 

- The unspecified address indicates that the local router is generating the prefix for the BGP table

- The weight value 32768 also indicates that the prefix is locally originated by the router

```
R1#sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::1/128  ::                       0         32768 ?
 *>   2001:DB8::2/128  2001:DB8:0:12::2
                                                0             0 65200 i
 *>   2001:DB8::3/128  2001:DB8:0:12::2
                                                              0 65200 65300 i
 *>   2001:DB8:0:1::/64
                       ::                       0         32768 ?
 *>   2001:DB8:0:3::/64
                       2001:DB8:0:12::2
                                                              0 65200 65300 i
 *    2001:DB8:0:12::/64
                       2001:DB8:0:12::2
                                                0             0 65200 i
 *>                    ::                       0         32768 ?
 *>   2001:DB8:0:23::/64
                       2001:DB8:0:12::2
                                                0             0 65200 i
------------
R2#sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::1/128  2001:DB8:0:12::1
                                                0             0 65100 ?
 *>   2001:DB8::2/128  ::                       0         32768 i
 *>   2001:DB8::3/128  2001:DB8:0:23::3
                                                0             0 65300 i
 *>   2001:DB8:0:1::/64
                       2001:DB8:0:12::1
                                                0             0 65100 ?
 *>   2001:DB8:0:3::/64
                       2001:DB8:0:23::3
                                                0             0 65300 i
 *>   2001:DB8:0:12::/64
                       ::                       0         32768 i
 *                     2001:DB8:0:12::1
                                                0             0 65100 ?
 *    2001:DB8:0:23::/64
                       2001:DB8:0:23::3
                                                0             0 65300 i
 *>                    ::                       0         32768 i
------------
R3#sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::1/128  2001:DB8:0:23::2
                                                              0 65200 65100 ?
 *>   2001:DB8::2/128  2001:DB8:0:23::2
                                                0             0 65200 i
 *>   2001:DB8::3/128  ::                       0         32768 i
 *>   2001:DB8:0:1::/64
                       2001:DB8:0:23::2
                                                              0 65200 65100 ?
 *>   2001:DB8:0:3::/64
                       ::                       0         32768 i
 *>   2001:DB8:0:12::/64
                       2001:DB8:0:23::2
                                                0             0 65200 i
 *>   2001:DB8:0:23::/64
                       ::                       0         32768 i
 *                     2001:DB8:0:23::2
                                                0             0 65200 i
```

- You can view the BGP path attributes for an IPv6 prefix using the command `show bgp ipv6 unicast <prefix/prefix-length>`

- Below we can see on R3, the examining of R1's loopback address

- Some of the common attributes, such as those for AS_Path, Origin and local preference, are identical with those for IPv4 prefixes

```
R3#sh bgp ipv6 uni 2001:db8::1/128 
BGP routing table entry for 2001:DB8::1/128, version 2
Paths: (1 available, best #1, table default)
Flag: 0x100
  Not advertised to any peer
  Refresh Epoch 2
  65200 65100
    2001:DB8:0:23::2 (FE80::2) from 2001:DB8:0:23::2 (192.168.2.2)
      Origin incomplete, localpref 100, valid, external, best
      rx pathid: 0, tx pathid: 0x0
```

- Below are shown the IPv6 BGP prefixes for R2

- Notice that the next-hop address is the link-local address for the next-hop forwarding address, which is resolved through a recursive lookup

```
R2#sh ipv6 route bgp | b App
       lA - LISP away, a - Application
B   2001:DB8::1/128 [20/0]
     via FE80::1, GigabitEthernet0/0
B   2001:DB8::3/128 [20/0]
     via FE80::3, GigabitEthernet0/1
B   2001:DB8:0:1::/64 [20/0]
     via FE80::1, GigabitEthernet0/0
B   2001:DB8:0:3::/64 [20/0]
     via FE80::3, GigabitEthernet0/1
```

#### IPv6 over IPv4

- BGP can exchange routes using either IPv4 and IPv6 TCP session

- In a typical deployment, IPv4 routes are exchanged using a dedicated IPv4 session, and IPv6 are exchanged with a dedicated IPv6 session

- However, it is possible to share IPv6 routes over an IPv4 TCP session or IPv4 routes over an IPv6 TCP session, and is possible to share IPv4 and IPv6 using a single BGP session

- Below is shown how to configure the exchange of IPv6 routes over IPv4 using the topology as follows:

![bgp-ipv6-topology-cml](./bgp-ipv6-topology-cml.png)

- Notice that the IPv6 neighbors must be activated, and the routes are injected into BGP under the IPv6 address family

```
router bgp 65100
 bgp router-id 192.168.1.1
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.12.2 remote-as 65200
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  redistribute connected
  neighbor 10.1.12.2 activate
 exit-address-family
-----------
R2(config-router-af)#do sh run | s router bgp
router bgp 65200
 bgp router-id 192.168.2.2
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.12.1 remote-as 65100
 neighbor 10.1.23.3 remote-as 65300
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  network 2001:DB8::2/128
  network 2001:DB8:0:12::/64
  aggregate-address 2001:DB8::/62 summary-only
  neighbor 10.1.12.1 activate
  neighbor 10.1.23.3 activate
 exit-address-family
------------
R3(config-router-af)#do sh run | s router bgp
router bgp 65300
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.23.2 remote-as 65200
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  network 2001:DB8::3/128
  network 2001:DB8:0:3::/64
  network 2001:DB8:0:23::/64
  neighbor 10.1.23.2 activate
 exit-address-family
```

- Now that BGP has been configured on all three routers, the BGP sessions can be confirmed with the command `show bgp ipv6 unicast summary`

- Below is shown the verification of BGP sessions and exchanging of prefixes

```
R1(config-router-af)#do sh bgp ipv6 uni summ
BGP router identifier 192.168.1.1, local AS number 65100
BGP table version is 4, main routing table version 4
4 network entries using 672 bytes of memory
5 path entries using 540 bytes of memory
3/1 BGP path/bestpath attribute entries using 480 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 1716 total bytes of memory
BGP activity 7/3 prefixes, 9/4 paths, scan interval 60 secs

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.12.2       4        65200       9       9        4    0    0 00:03:47        2
-----------
R2(config-router-af)#do sh bgp ipv6 uni summ
BGP router identifier 192.168.2.2, local AS number 65200
BGP table version is 5, main routing table version 5
8 network entries using 1344 bytes of memory
9 path entries using 972 bytes of memory
4/2 BGP path/bestpath attribute entries using 640 bytes of memory
2 BGP AS-PATH entries using 48 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 3004 total bytes of memory
BGP activity 16/8 prefixes, 19/10 paths, scan interval 60 secs

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.12.1       4        65100       9       9        5    0    0 00:04:12        3
10.1.23.3       4        65300       9       9        5    0    0 00:04:06        3
------------
R3(config-router-af)#do sh bgp ipv6 uni summ
BGP router identifier 192.168.3.3, local AS number 65300
BGP table version is 4, main routing table version 4
5 network entries using 840 bytes of memory
5 path entries using 540 bytes of memory
3/1 BGP path/bestpath attribute entries using 480 bytes of memory
1 BGP AS-PATH entries using 24 bytes of memory
0 BGP route-map cache entries using 0 bytes of memory
0 BGP filter-list cache entries using 0 bytes of memory
BGP using 1884 total bytes of memory
BGP activity 6/1 prefixes, 9/4 paths, scan interval 60 secs

Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.1.23.2       4        65200      10      10        4    0    0 00:04:37        2
```

- Below are shown the IPv6 BGP table for all three routers, which verifies that the routes have been successfully advertised

- The IPv6 routes advertised over an IPv4 BGP session are assigned to an IPv4-mapped IPv6 address in the format (::FFFF:xx.xx.xx.xx) for the next-hop, where xx.xx.xx.xx is the IPv4 address of the BGP peering

- This is not a valid formatting address, so the IPv6 route does not populate the RIB

```
R1(config-router-af)#do sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *    2001:DB8::/62    ::FFFF:10.1.12.2
                                                0             0 65200 i
 *>   2001:DB8::1/128  ::                       0         32768 ?
 *>   2001:DB8:0:1::/64
                       ::                       0         32768 ?
 *    2001:DB8:0:12::/64
                       ::FFFF:10.1.12.2
                                                0             0 65200 i
 *>                    ::                       0         32768 ?
-------------
R2(config-router-af)#do sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::/62    ::                                 32768 i
 *    2001:DB8::1/128  ::FFFF:10.1.12.1
                                                0             0 65100 ?
 s>   2001:DB8::2/128  ::                       0         32768 i
 *    2001:DB8::3/128  ::FFFF:10.1.23.3
                                                0             0 65300 i
 *    2001:DB8:0:1::/64
                       ::FFFF:10.1.12.1
                                                0             0 65100 ?
 *    2001:DB8:0:3::/64
                       ::FFFF:10.1.23.3
                                                0             0 65300 i
 *>   2001:DB8:0:12::/64
                       ::                       0         32768 i
 *                     ::FFFF:10.1.12.1
                                                0             0 65100 ?
 *    2001:DB8:0:23::/64
                       ::FFFF:10.1.23.3
                                                0             0 65300 i
---------------
R3(config-router-af)#do sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *    2001:DB8::/62    ::FFFF:10.1.23.2
                                                0             0 65200 i
 *>   2001:DB8::3/128  ::                       0         32768 i
 *>   2001:DB8:0:3::/64
                       ::                       0         32768 i
 *    2001:DB8:0:12::/64
                       ::FFFF:10.1.23.2
                                                0             0 65200 i
 *>   2001:DB8:0:23::/64
                       ::                       0         32768 i
```

- Below is a quick connectivity test between R1 and R3. The output confirms that the connectivity cannot be maintained

```
R1(config-router-af)#do ping 2001:db8:0:3::3
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:DB8:0:3::3, timeout is 2 seconds:

% No valid route for destination
Success rate is 0 percent (0/1)
```

```
R1(config-router-af)#do traceroute 2001:db8:0:3::3
Type escape sequence to abort.
Tracing the route to 2001:DB8:0:3::3

  1  *  *  * 
  2  *  *  * 
  3  *  *  * 
  4  *  *  * 
  5  *  *  * 
```

- To correct the problem, the BGP route map needs to manually set the IPv6 next hop

- Below is shown the route map and BGP configuration for R1, R2 and R3

```
R1:
conf t
 route-map R1-R2-nexthop permit 10
  set ipv6 next-hop 2001:DB8:0:12::1
 router bgp 65100
  address-family ipv6
   neighbor 10.1.12.2 route-map R1-R2-nexthop out
 do clear ip bgp * soft
--------------
R2:
conf t
 route-map R2-R3-nexthop permit 10
  set ipv6 next-hop 2001:DB8:0:23::2
 route-map R1-R2-nexthop permit 10
  set ipv6 next-hop 2001:DB8:0:12::2
 router bgp 65200
  address-family ipv6
   neighbor 10.1.12.1 route-map R1-R2-nexthop out
   neighbor 10.1.23.3 route-map R2-R3-nexthop out
 do clear ip bgp * soft
--------------
R3:
conf t
 route-map R2-R3-nexthop permit 10
  set ipv6 next-hop 2001:DB8:0:23::3
 router bgp 65300
  address-family ipv6
   neighbor 10.1.23.2 route-map R2-R3-nexthop out
 do clear ip bgp * soft
```

- Below are shown the BGP tables of the routers after the next hops have been manually set

- The next hop IP address is valid, and the route can now be installed into the RIB

```
R1(config-router-af)#do sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::/62    2001:DB8:0:12::2
                                                0             0 65200 i
 *>   2001:DB8::1/128  ::                       0         32768 ?
 *>   2001:DB8:0:1::/64
                       ::                       0         32768 ?
 *    2001:DB8:0:12::/64
                       2001:DB8:0:12::2
                                                0             0 65200 i
 *>                    ::                       0         32768 ?
 *>   2001:DB8:0:23::/64
                       2001:DB8:0:12::2
                                                              0 65200 65300 i
--------------
R2(config-router-af)#do sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::/62    ::                                 32768 i
 s>   2001:DB8::1/128  2001:DB8:0:12::1
                                                0             0 65100 ?
 s>   2001:DB8::2/128  ::                       0         32768 i
 s>   2001:DB8::3/128  2001:DB8:0:23::3
                                                0             0 65300 i
 s>   2001:DB8:0:1::/64
                       2001:DB8:0:12::1
                                                0             0 65100 ?
 s>   2001:DB8:0:3::/64
                       2001:DB8:0:23::3
                                                0             0 65300 i
 *>   2001:DB8:0:12::/64
                       ::                       0         32768 i
 *                     2001:DB8:0:12::1
                                                0             0 65100 ?
 r>   2001:DB8:0:23::/64
                       2001:DB8:0:23::3
                                                0             0 65300 i
----------------
R3#sh bgp ipv6 uni | b Net
     Network          Next Hop            Metric LocPrf Weight Path
 *>   2001:DB8::/62    2001:DB8:0:23::2
                                                0             0 65200 i
 *>   2001:DB8::3/128  ::                       0         32768 i
 *>   2001:DB8:0:3::/64
                       ::                       0         32768 i
 *>   2001:DB8:0:12::/64
                       2001:DB8:0:23::2
                                                0             0 65200 i
 *>   2001:DB8:0:23::/64
                       ::                       0         32768 i
```

```
R1(config-router-af)#do sh ipv6 route bgp | b App
       lA - LISP away, a - Application
B   2001:DB8::/62 [20/0]
     via FE80::2, GigabitEthernet0/1
B   2001:DB8:0:23::/64 [20/0]
     via FE80::2, GigabitEthernet0/1
-------------
R2(config-router-af)#do sh ipv6 ro bgp | b App
       lA - LISP away, a - Application
B   2001:DB8::/62 [200/0]
     via Null0, directly connected
B   2001:DB8::1/128 [20/0]
     via FE80::1, GigabitEthernet0/0
B   2001:DB8::3/128 [20/0]
     via FE80::3, GigabitEthernet0/1
B   2001:DB8:0:1::/64 [20/0]
     via FE80::1, GigabitEthernet0/0
B   2001:DB8:0:3::/64 [20/0]
     via FE80::3, GigabitEthernet0/1
--------------
R3#sh ipv6 route bgp | b App
       lA - LISP away, a - Application
B   2001:DB8::/62 [20/0]
     via FE80::2, GigabitEthernet0/0
B   2001:DB8:0:12::/64 [20/0]
     via FE80::2, GigabitEthernet0/0
```

- Final configs:

```
R1#sh run | s router bgp
router bgp 65100
 bgp router-id 192.168.1.1
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.12.2 remote-as 65200
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  redistribute connected
  neighbor 10.1.12.2 activate
  neighbor 10.1.12.2 route-map R1-R2-nexthop out
 exit-address-family
-----------
R2#sh run | s router bgp
router bgp 65200
 bgp router-id 192.168.2.2
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.12.1 remote-as 65100
 neighbor 10.1.23.3 remote-as 65300
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  network 2001:DB8::2/128
  network 2001:DB8:0:12::/64
  aggregate-address 2001:DB8::/62 summary-only
  neighbor 10.1.12.1 activate
  neighbor 10.1.12.1 route-map R1-R2-nexthop out
  neighbor 10.1.23.3 activate
  neighbor 10.1.23.3 route-map R2-R3-nexthop out
 exit-address-family
--------------
R3#sh run | s router bgp
router bgp 65300
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.1.23.2 remote-as 65200
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
  network 2001:DB8::3/128
  network 2001:DB8:0:3::/64
  network 2001:DB8:0:23::/64
  neighbor 10.1.23.2 activate
  neighbor 10.1.23.2 route-map R2-R3-nexthop out
 exit-address-family
```
