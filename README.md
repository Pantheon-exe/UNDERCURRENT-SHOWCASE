# UNDERCURRENT

A Windows application for inspecting network connections and investigating remote IP addresses.

Personal project by Pantheon-exe | Version 0.3.0 RC2

![UNDERCURRENT overview](screenshots/01-overview.png)

## Why I started this project

While studying for Network+, I ran `netstat -a` and started looking through the connections on my computer. I could see the addresses, ports and connection states, but that raised three questions for me:

- Who is my computer talking to?
- Where is that communication going?
- What can I actually determine about those connections?

I wanted to learn enough about networking to answer those questions, so I started building UNDERCURRENT.

I know tools like this already exist. I wanted to build my own version to understand how they work and give myself something I could use to investigate the network activity on my own machines.

## Connection inspection

Using Python and Psutil, I collect TCP and UDP socket information from Windows every three seconds. Each record shows the local and remote address, ports, connection state, process name and PID when available. The inspector also provides context about the address type, network interface and likely service.

One thing I had to understand was the difference between an established connection and a socket that is simply listening for one. An established TCP connection doesn't necessarily mean data is being transferred at that moment.

![Connections](screenshots/02-connections.png)

## IP enrichment and the globe

I wanted to get more information from a remote IP without having to send every address to a third-party service. I ended up using six local MMDB databases from MaxMind GeoLite2 and DB-IP Lite (city, country and ASN data from each).

The application looks up geographic estimates and the associated autonomous system and network organization, then displays the available coordinates on an interactive globe. You can select a destination and go back to its connection records.

The globe shows estimated locations, not verified server locations. Different databases can disagree, so the inspector identifies the data sources as well.

![Destination globe](screenshots/03-globe.png)

## Investigation and history

I added SQLite to keep track of when sockets are first and last observed and when their states change. The history and connection tables can be exported to CSV for further analysis.

![Connection history](screenshots/04-history.png)

The traceroute view displays responding hop addresses and round-trip times. There is also a reverse DNS option and the ability to look up public IPs on external intelligence sites when the local databases don't provide coordinates.

![Traceroute](screenshots/05-traceroute.png)

The screenshots use the application's demo mode, which supplies synthetic sockets and process names. IP enrichment uses the actual local databases. The traceroute screenshot is a replay of a test fixture, not a live trace.

## Testing

I tested the application on my Windows laptop and exported a snapshot of its network activity.

- 235 socket records: 156 TCP and 79 UDP.
- 80 records with public remote addresses, representing 48 distinct public IPs (31 IPv4 and 17 IPv6).
- Geographic information was available for all 48 public IPs in that export. This doesn't mean all 48 had coordinates or that their locations were verified.

The automated tests covered 500 simulated endpoints over 51 polling cycles, eight IP enrichment tests and 1,000 repeated traceroute parses. More information about the implementation, networking concepts, test environment and limitations is in the [technical notes](docs/TECHNICAL-NOTES.md).

## What I'm working toward

The next security-focused feature I want to explore is detecting remote access activity. I'd like UNDERCURRENT to flag a newly observed connection that resembles remote administration, then give the user enough context to investigate whether it's authorized. I'd also like to add security alerts and a place to document investigations.

For now, UNDERCURRENT is a socket monitoring and investigation tool. It doesn't inspect packets or determine whether a connection is malicious.

My goal is to eventually make it a free, open-source tool that can run in the background. I'm keeping the source private while I test and prepare it for release. RC2 is still a release candidate; there is an intermittent globe-selection issue to investigate, and the standalone Windows build has yet to be validated.

**Tools used:** Python, PySide6, Psutil, SQLite, MaxMind DB, GeoLite2, DB-IP Lite.

Geographic data: [MaxMind](https://www.maxmind.com/) and [DB-IP](https://db-ip.com/). Map outlines: [Natural Earth](https://www.naturalearthdata.com/).
