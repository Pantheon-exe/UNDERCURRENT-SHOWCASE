# UNDERCURRENT: Technical notes

Version 0.3.0 RC2

## How the application is put together

```mermaid
flowchart TD
    A["Windows OS socket and process tables"] --> B["Psutil collector · 3-second snapshots"]
    B --> C["Address classification and socket attribution"]
    C --> D["Offline IP intelligence · MMDB and custom CIDR CSV"]
    C --> E["SQLite observation history"]
    C --> F["Connection inspector and overview"]
    D --> F
    D --> G["Destination globe"]
    E --> H["History and CSV export"]
    F --> I["Explicit traceroute, reverse DNS or external lookup"]
    I --> J["Hop response parser · local enrichment · route view"]
```

Psutil collects the socket and process information. The records go to the Qt interface and SQLite history. Public remote addresses are also passed to the local enrichment reader, which returns available geographic and ASN fields.

Reverse DNS, traceroute and browser lookups run only when requested. The normal collection and enrichment pipeline doesn't automatically send observed addresses to outside services.

## Networking concepts I worked with

| Concept | Where it comes into the project |
|---|---|
| TCP and UDP | Distinguishing connection-oriented sockets from connectionless endpoints. |
| TCP handshake and lifecycle | Interpreting OS-reported states such as LISTEN, SYN_SENT, ESTABLISHED, TIME_WAIT and CLOSE_WAIT. The application doesn't implement the TCP stack. |
| Socket five-tuple | Understanding how source/destination addresses, ports and transport protocol distinguish connections. |
| Service and ephemeral ports | Interpreting likely service ports and temporary client-side ports without assuming what protocol is carried on a port. |
| Client-server connections | Distinguishing a listening endpoint from one with a remote peer. |
| IPv4 and IPv6 | Parsing and displaying both address families. |
| Address scope | Separating public, private, loopback, link-local, multicast and unspecified addresses. |
| Network interfaces | Matching local socket addresses to available interface information. |
| CIDR and longest-prefix matching | Supporting custom IP intelligence files containing network prefixes. |
| Reverse DNS | Looking up PTR hostname records for additional context. |
| ICMP and TTL | Understanding how Windows tracert elicits responses from intermediate devices. |
| Routing and RTT | Reading responding hop addresses and round-trip response times, including incomplete traces. |
| Autonomous systems and ASN | Associating public IP addresses with network organizations. |
| IP enrichment | Looking up location, coordinates, ASN and organization fields in local databases. |

## Implementation details

I wanted to avoid an API request for every observed IP address. The enrichment reader loads supported MMDB files, caches lookup results and supports custom CIDR CSV files. It can use geographic and ASN data from different sources and compare geographic estimates between providers. Agreement is useful context, but isn't proof of accuracy.

The history database records successful snapshots, including first and last observations, state changes and visibility. Socket identities also incorporate the PID and process start time when available to reduce confusion caused by PID reuse.

While testing the live table, I noticed that it kept jumping back to the selected row on refresh. The current version preserves the visible row and selection where possible. There is also a pause button that freezes the table without stopping collection or history.

## Test results

**Windows laptop snapshot**

| Measurement | Count |
|---|---:|
| Socket records | 235 |
| TCP / UDP | 156 / 79 |
| Established TCP | 82 |
| TCP listeners | 42 |
| Records with public remote IPs | 80 |
| Distinct public remote IPs | 48 |
| Distinct public IPv4 / IPv6 | 31 / 17 |
| Public IPs with a geographic label | 48 |

The CSV exported from that run did not include coordinates. I can verify that all 48 distinct public addresses received geographic information, but not that all 48 appeared on the globe in that specific snapshot. The raw export is private.

**Automated tests**

- History processing: 500 simulated endpoints over 51 polls, completed in approximately 0.25 seconds in the Linux test environment. This timing isn't a benchmark of live Windows collection.
- Eight offline IP enrichment tests passed.
- Traceroute parsing: 1,000 repeat parses, including an unanswered hop and separate IPv6 handling.
- Qt smoke tests: all five views, refresh and selection behavior, table pause, geographic filtering, conditional OSINT menus and globe drill-down with local databases installed.

The Windows application was also tested manually. Full release acceptance and standalone executable testing are pending.

## Intelligence databases

| Provider | Files tested |
|---|---|
| [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/) | City, Country, ASN |
| [DB-IP Lite](https://db-ip.com/db/lite.php) | City, Country, ASN |

Six valid MMDB files were loaded. An invalid sample from another provider was rejected. The downloaded databases aren't included in this repository.

## What the data doesn't tell me

A socket snapshot cannot confirm traffic volume, packet contents, connection initiator or packet loss. Brief connections may disappear between polls. A listener doesn't prove anyone has connected to it.

IP geolocation is an estimate; shared infrastructure, proxies and anycast can make geographic interpretation difficult. The network identified by an ASN isn't necessarily the application operator.

Traceroute measures responses to separate probes, not the exact path or latency of the selected application's traffic. An unanswered hop isn't definitive evidence of packet loss.

There is no threat verdict, automatic intrusion detection, authentication-log monitoring or traffic blocking in RC2. Those are separate capabilities I want to investigate later.

## Development status

I used AI-assisted programming alongside my own project design, testing and research while studying networking. One intermittent globe-selection refresh issue is still under investigation. I intend to keep the source private until the application is ready for public release.
