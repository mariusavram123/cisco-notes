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


