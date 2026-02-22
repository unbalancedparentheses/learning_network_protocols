# Learning Network Protocols

Network protocols, RFCs, and internet infrastructure.

## Books

- [TCP/IP Illustrated, Vol. 1](https://www.amazon.com/TCP-Illustrated-Protocols-Addison-Wesley-Professional/dp/0321336313) - W. Richard Stevens. The bible of TCP/IP. Start here.
- [Computer Networking: A Top-Down Approach](https://www.amazon.com/Computer-Networking-Top-Down-Approach-7th/dp/0133594149) - Kurose & Ross. Best textbook for the full stack, top to bottom.
- [Computer Networks](https://www.amazon.com/Computer-Networks-5th-Andrew-Tanenbaum/dp/0132126958) - Tanenbaum & Wetherall. Classic systems-oriented perspective.
- [High Performance Browser Networking](https://hpbn.co/) - Ilya Grigorik. Free online. Excellent on HTTP/2, WebSocket, WebRTC.
- [Interconnections](https://www.amazon.com/Interconnections-Bridges-Routers-Switches-Protocols/dp/0201634481) - Radia Perlman. Bridges, routers, switches, and protocols.

## Must-Read RFCs

- [RFC 793](https://datatracker.ietf.org/doc/html/rfc793) - Transmission Control Protocol (TCP). The original spec: connection establishment, flow control, reliability. Read alongside Stevens.
- [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) - Internet Protocol (IP). The fundamental datagram format and addressing that underpins the entire internet. Short and readable.
- [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035) - Domain Name System (DNS). How names become addresses. Focus on the message format and resolution algorithm.
- [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616) - HTTP/1.1 (historical, superseded by RFC 7230-7235). The protocol every web developer uses daily.
- [RFC 7540](https://datatracker.ietf.org/doc/html/rfc7540) - HTTP/2. Multiplexed streams, header compression, server push. Major performance improvement over HTTP/1.1.
- [RFC 9000](https://datatracker.ietf.org/doc/html/rfc9000) - QUIC. UDP-based multiplexed transport with built-in encryption. Replaces TCP+TLS for HTTP/3.
- [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446) - TLS 1.3. Simplified handshake, forward secrecy by default. Understand the security model.
- [RFC 4271](https://datatracker.ietf.org/doc/html/rfc4271) - Border Gateway Protocol (BGP-4). How autonomous systems exchange routing information. The glue of the internet.
- [RFC 3550](https://datatracker.ietf.org/doc/html/rfc3550) - RTP: Real-Time Transport Protocol. Audio/video streaming over UDP with timing reconstruction and loss detection.
- [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) - The WebSocket Protocol. Full-duplex communication over a single TCP connection. The HTTP upgrade mechanism.
- [RFC 7049](https://datatracker.ietf.org/doc/html/rfc7049) - CBOR. Binary JSON alternative designed for constrained environments and IoT.

## YouTube

- [Ben Eater's Networking Series](https://www.youtube.com/playlist?list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW) - Hardware-level networking built from scratch, showing how bits become frames and packets.
- [Jim Kurose's Computer Networking Lectures](https://www.youtube.com/playlist?list=PLm556dMNleHc1MWN5BX9B2XkwkNE2Djiu) - Companion lectures to the Kurose & Ross textbook, by the author himself.

## Papers

- [End-to-End Arguments in System Design](http://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf) - Saltzer, Reed, Clark (1984). Foundational design principle.
- [Congestion Avoidance and Control](https://ee.lbl.gov/papers/congavoid.pdf) - Van Jacobson (1988). The paper that saved the internet from congestion collapse.
- [BBR: Congestion-Based Congestion Control](https://dl.acm.org/doi/10.1145/3009824) - Cardwell et al. (2016). Google's modern approach to congestion control.
- [The Design Philosophy of the DARPA Internet Protocols](https://dl.acm.org/doi/10.1145/52324.52336) - David Clark (1988). Why the internet is designed the way it is.
- [A Protocol for Packet Network Intercommunication](https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/cerf74.pdf) - Cerf & Kahn (1974). The original TCP/IP paper.
- [The QUIC Transport Protocol: Design and Internet-Scale Deployment](https://dl.acm.org/doi/10.1145/3098822.3098842) - Langley et al. (2017). QUIC at Google scale.

## Practical

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) - Classic hands-on intro to socket programming.
- [Wireshark Documentation](https://www.wireshark.org/docs/) - Learn to capture and analyze packets.
- [Implement DNS in a Weekend](https://implement-dns.wizardzines.com/) - Julia Evans. Build a DNS resolver from scratch.
- [Let's Code a TCP/IP Stack](https://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/) - Implement a TCP/IP stack in C.
- [Protohackers](https://protohackers.com/) - Programming challenges based on network protocols.

## P2P and Overlay Networks

- [Chord: A Scalable Peer-to-peer Lookup Service](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf) - Stoica et al. (2001)
- [Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf) - Maymounkov & Mazières (2002)
- [libp2p Specification](https://github.com/libp2p/specs) - Modular peer-to-peer networking stack.

## Courses

- [Stanford CS144: Introduction to Computer Networking](https://cs144.github.io/) - Build a TCP implementation from scratch.
- [MIT 6.829: Computer Networks](https://web.mit.edu/6.829/) - Graduate-level networking.
