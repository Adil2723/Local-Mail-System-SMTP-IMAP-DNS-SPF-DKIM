# CN Mail — Architecture and Addressing Plan

![CN Mail project branding](CN_Mail_Banner.svg)

**CS3001 Computer Networks | Project 12 | Fall 2026**

## 1. System architecture

CN Mail is a local email system implemented in Docker on Ubuntu. Two independent mail domains (`alpha.lab` and `beta.lab`) communicate through two Linux routers and three IPv4 subnets. Seven containers implement the clients, routers, mail servers and authoritative DNS server. The desktop GUI runs on the Ubuntu host and invokes the protocol clients inside the containers.

![Verified network topology](captures/final-evidence/07_Network_Architecture/CN12_Final_Network_Topology.png)

```mermaid
flowchart LR
    subgraph A[Alpha LAN - 10.10.1.0/24]
        CA[Client Alpha - 10.10.1.20]
        MA[Mail Alpha - 10.10.1.10]
        BA[Alpha bridge]
        CA --- BA
        MA --- BA
    end
    R1[Router 1]
    subgraph C[Core - 10.10.0.0/24]
        BC[Core bridge]
        DNS[DNS - 10.10.0.53]
        BC --- DNS
    end
    R2[Router 2]
    subgraph B[Beta LAN - 10.10.2.0/24]
        BB[Beta bridge]
        MB[Mail Beta - 10.10.2.10]
        CB[Client Beta - 10.10.2.20]
        BB --- MB
        BB --- CB
    end
    BA ---|10.10.1.254| R1
    R1 ---|10.10.0.11| BC
    BC ---|10.10.0.12| R2
    R2 ---|10.10.2.254| BB
    classDef endpoint fill:#f7f2fd,stroke:#783bd1,color:#21152f
    classDef router fill:#442267,stroke:#783bd1,color:#f5edff
    classDef bridge fill:#e5d6fa,stroke:#783bd1,color:#21152f
    class CA,MA,MB,CB,DNS endpoint
    class R1,R2 router
    class BA,BC,BB bridge
```

The three bridges are logical Ethernet networks, not additional physical devices.

## 2. Subnetting plan

| Network | CIDR | Subnet mask | Conventional host range | Broadcast | Docker bridge gateway |
|---|---|---|---|---|---|
| Alpha LAN | `10.10.1.0/24` | `255.255.255.0` | `10.10.1.1–10.10.1.254` | `10.10.1.255` | `10.10.1.1` |
| Core | `10.10.0.0/24` | `255.255.255.0` | `10.10.0.1–10.10.0.254` | `10.10.0.255` | `10.10.0.1` |
| Beta LAN | `10.10.2.0/24` | `255.255.255.0` | `10.10.2.1–10.10.2.254` | `10.10.2.255` | `10.10.2.1` |

Each /24 contains 256 addresses, of which 254 are conventional host addresses. Docker reserves or allocates some of these. The bridge gateways above are distinct from the Linux routers used by the lab clients.

## 3. Device addressing

| Device | Network | IPv4 address | Role |
|---|---|---|---|
| `client-alpha` | Alpha | `10.10.1.20/24` | SMTP client; Zaid |
| `mail-alpha` | Alpha | `10.10.1.10/24` | Postfix, Dovecot, DKIM signing, SMTP STARTTLS |
| `r1` | Alpha | `10.10.1.254/24` | Alpha-side router interface |
| `r1` | Core | `10.10.0.11/24` | Core-side router interface |
| `dns` | Core | `10.10.0.53/24` | BIND9 authoritative DNS |
| `r2` | Core | `10.10.0.12/24` | Core-side router interface |
| `r2` | Beta | `10.10.2.254/24` | Beta-side router interface |
| `mail-beta` | Beta | `10.10.2.10/24` | Postfix, Dovecot, SPF and DKIM verification |
| `client-beta` | Beta | `10.10.2.20/24` | IMAP client; Adil |

Mail identities: `zaid@alpha.lab` and `adil@beta.lab`.

## 4. Routing plan

IPv4 forwarding is enabled on R1 and R2. The routing configuration is static.

| Device | Destination | Next hop |
|---|---|---|
| R1 | `10.10.2.0/24` | `10.10.0.12` |
| R2 | `10.10.1.0/24` | `10.10.0.11` |
| Client Alpha | Default | `10.10.1.254` |
| Client Beta | Default | `10.10.2.254` |
| Mail Alpha | Core and Beta subnets | `10.10.1.254` |
| Mail Beta | Remote lab networks | `10.10.2.254` |
| DNS | `10.10.1.0/24` | `10.10.0.11` |
| DNS | `10.10.2.0/24` | `10.10.0.12` |

Verified traceroute from Client Alpha to Mail Beta: `10.10.1.254 → 10.10.0.12 → 10.10.2.10`. Reverse path: `10.10.2.254 → 10.10.0.11 → 10.10.1.10`.

## 5. Services and ports

| Protocol/service | Transport | Port | Purpose |
|---|---|---:|---|
| SMTP (Simple Mail Transfer Protocol) | TCP | 25 | Submission and inter-server email transfer |
| STARTTLS | TCP | 25 | Upgrade the SMTP connection to TLS |
| IMAP (Internet Message Access Protocol) | TCP | 143 | Authenticated mailbox access |
| DNS (Domain Name System) | UDP/TCP | 53 | A, MX and TXT lookups |
| OpenDKIM milter | TCP, loopback | 8891 | Mail server integration for signing/verification |
| SPF policy service | Local Unix socket | — | Sender-source authorization |
| ICMP | IP | — | Connectivity and traceroute diagnostics |

The demonstrated encrypted SMTP hop is Client Alpha to Mail Alpha. IMAP is plaintext in this isolated lab; full end-to-end encryption is not claimed.

## 6. DNS and authentication plan

| Name | Type | Value or purpose |
|---|---|---|
| `ns.lab` | A | `10.10.0.53` |
| `mail.alpha.lab` | A | `10.10.1.10` |
| `mail.beta.lab` | A | `10.10.2.10` |
| `alpha.lab` | MX | Priority 10, `mail.alpha.lab.` |
| `beta.lab` | MX | Priority 10, `mail.beta.lab.` |
| `alpha.lab` | TXT | `v=spf1 ip4:10.10.1.10 -all` |
| `mail._domainkey.alpha.lab` | TXT | Alpha's RSA DKIM public key; selector `mail` |

SPF (Sender Policy Framework) authorizes Alpha's sending MTA IP. Beta's SPF policy rejects the tested unauthorized direct submission from `10.10.1.20` with a 550 response at RCPT TO. DKIM (DomainKeys Identified Mail) signs outgoing Alpha messages; Beta verifies the signature using the DNS public key. The negative DKIM test demonstrates detection, not mandatory rejection. Private keys and passwords remain local.

## 7. Communication flows

```mermaid
sequenceDiagram
    participant S as Sender GUI / Client Alpha
    participant A as Alpha Postfix
    participant D as DNS
    participant B as Beta Postfix
    participant M as Beta Maildir / Dovecot
    participant R as Receiver GUI / Client Beta
    S->>A: TCP 25, EHLO, optional STARTTLS
    S->>A: MAIL FROM, RCPT TO, DATA
    A-->>S: 250 message accepted
    Note over A: OpenDKIM signs during mail processing
    A->>D: MX beta.lab / A mail.beta.lab
    D-->>A: Destination 10.10.2.10
    A->>B: SMTP over R1, Core, R2
    B->>D: SPF TXT lookup
    D-->>B: Sender authorization policy
    B->>D: DKIM TXT lookup
    D-->>B: Public key
    B->>M: Local mailbox delivery
    R->>M: TCP 143, IMAP login and fetch
    M-->>R: Message and authentication headers
```

The final SMTP 250 indicates acceptance, not proof of mailbox retrieval. The receiving GUI displays actual IMAP messages and authentication headers. Reverse SMTP transfer uses the same routed infrastructure in the opposite direction; the GUI is specialized for the forward demonstration.

## 8. Experimental topology and verification

Linux `tc` on the core-facing router links applies the network conditions: baseline, 100 ms added RTT, 200 ms added RTT, 2% configured loss and 1 Mbps bandwidth restriction. Each condition has three 1,000-message runs. The saved results include estimated delivery latency, observed throughput and authentication rates.

```bash
./run-cn12.sh ps
./run-cn12.sh exec -T r1 ip route
./run-cn12.sh exec -T r2 ip route
./run-cn12.sh exec -T client-alpha traceroute -n -I 10.10.2.10
./run-cn12.sh exec -T client-alpha dig @10.10.0.53 beta.lab MX +short
```

## 9. Implementation and evidence references

- [Topology configuration](network/compose.yaml) and [routing script](network/start.sh)
- [Complete launcher](run-cn12.sh) and [DNS zone](dns/db.lab)
- [Verified IP addressing](captures/final-evidence/07_Network_Architecture/IP_Addressing_Table.csv)
- [Routing evidence](captures/final-evidence/07_Network_Architecture/Verified_Routes.txt)
- [Packet captures](captures/final-evidence/03_Wireshark/Packet_Traces/)
- [Performance statistics](captures/final-evidence/06_Statistical_Analysis/Tables/02_Condition_Mean_StdDev.csv)
