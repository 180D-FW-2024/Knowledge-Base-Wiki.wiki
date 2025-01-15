# Introduction
BitTorrent (also known as torrent) is a popular open source P2P (peer to peer) file sharing protocol used in many applications for both consumers and companies. 

At a high level, the downloaders (leechers) use a torrent client and `.torrent` files to grab data from uploaders (seeders) across a decentralized network. The decentralization of torrents allow for high peer scalability, efficiency, and privacy which add to the allure of BitTorrent over other protocols. 

Rather than one big file at once, the peers of a torrent file share bits and pieces of the file over time. This can reduce the load on big servers and make the general sharing process of files more efficient across larger networks. This protocol is especially popular nowadays with distributing large files like software packages, movies, or datasets.

![image](https://github.com/user-attachments/assets/df20d180-129d-4ea2-a2bc-d5677e848b16)

## Protocol Design
To begin the torrenting process, a user needs to create a `.torrent` file. The contents of the original file are hashed using SHA-1 and embedded as metadata within the new file. Along with these hashes, the .torrent file includes additional info such as the file name, file size, and a tracker tag. 

### Peer discovery
Trackers are servers that help peers locate one another or find others who have the file or parts of it. Once the peer connects to the tracker, it receives a list of other peers that it can request pieces from. Additionally, trackers are  broken into 2 categories, public and private. Public trackers are open to anyone that can access the internet and private ones are hosted on invite only websites or within a business's network. 

### Swarming
Swarming in torrenting is when there is simultaneous downloading of different pieces of a file from multiple peers in the network. Instead of downloading a file sequentially from a single source, swarming lets users request and retrieve parts of the file from various peers who already possess those parts. This parallel downloading significantly increases speed and efficiency since it uses the collective bandwidth of all participating peers.

#### Swarming Example
When a new movie or game file is released on a torrent platform, many users download it simultaneously. Each user acts as a downloader and uploader, contributing small pieces of the file to others.

### Piece selection
In order to make sure there is a balanced distribution of pieces and bottlenecking is reduced, BitTorrent uses "rarest-first" selection where peers prioritize downloading the least available pieces within the network. This means that pieces are usually downloaded out of order and are rearranged later by the client. This helps maintain a well-distributed swarm, where even less common pieces are likely to be available.

To keep the network strong and reliable, BitTorrent also uses a "tit-for"tat" strategy where peers are incentivized to upload data by receiving faster download speeds when they contribute more to the network. Users are encouraged to continue seeding files long after downloading, helping the network grow bigger. 

### Choking
BitTorrent controls its bandwidth by choking; this is where a seeder only sends data to a limited number of leechers at a given moment. Seeders select specific leechers through an "unchoking" process, where peers actively sharing parts of the file are favored. Optimistic unchoking is then used every 30 seconds or so to allow for new dynamic connections. If the optimistically unchoked peer reciprocates by uploading data, it will likely become a preferred peer in the regular unchoking rotation. 

#### Choking Examples
1. A peer with a slow or unreliable upload speed may be choked by others to avoid wasting bandwidth on inefficient transfers.
2. A seeder limits uploads to the top 4 peers actively sharing data, while temporarily denying uploads to less active or non-contributing peers

### NAT and Port Management
While BitTorrent can use either TCP or UDP, it is more commonly seen with TCP as each peer manages their own open TCP ports to allow for connections. Torrent clients typically use the port numbers from 6881 to 6889 but they can also be configured by the user. Oftentimes, firewalls and routers might try to block connections from torrents but many torrent clients support NAT traversal techniques like UPnP (Universal plug and play) to allow port forwarding on routers automatically.


### Verification
Once each piece is downloaded, it is hashed and verified against the original SHA-1 hash stored in the `.torrent` file. This check ensures that every piece matches the original content and if it fails the hash check, it is discarded for the peer to request the same data again.



## BitTorrent Vs. Other Protocols
### Vs. HTTP
BitTorrent differs from HTTP in being decentralized as HTTP has a single server deal with requests from all clients. This single server protocol can possibly strain the server and decrease download speeds when many people are downloading the same file. However, HTTP is simpler to implement and as all data comes from a single server, it's much easier to monitor and enforce security. This would make it more ideal for secure file transfers and  smaller networks.

BitTorrent also differs in allowing for higher network efficiency by letting peers download and upload data at the same time. This can be powerful with smaller companies that have less server power or when distributing large amounts of data. 

Another big difference is the reliability of each protocol. BitTorrent uses redundancy where if one peer disconnects, others still have parts of the file and can continue the transfer. This minimizes the risk of losing access to the file. However, this heavily relies on how big the swarm is; if there are not enough people online, a file might become unavailable. HTTP offers reliability through centralized infrastructure. If a server is well maintained, data will always be available at a consistent speed. However, if the server fails or becomes overwhelmed, no peer-to-peer redundancy exists, and access to the file can be lost.

Similarly to HTTP, FTP uses a single server for file requests so BitTorrent has the same advantages and disadvantages here. 

### Vs. IPFS
IPFS offers more privacy features through content addressing and by default, comes with more encryption on files sent over the network. Because of the decentralized network on BitTorrent, many people can access the IP addresses of peers which leaves users exposed to potential privacy risks. Torrents also allow for malicious data like corrupted files or malware to be spread quickly and over a wide network that wouldn't be able to be caught until the verification part of the protocol. 

IPFS addresses the availability issue of BitTorrent by storing copies of each file premanently in distributed nodes. It also allows files to be found and accessed as long as any node on the network has them, rather than relying on voluntary seeders. 

IPFS is still a newer technology that has smaller support and less development than BitTorrent. There are still major tradeoffs with having this more secure protocol. BitTorrent is easily accessible and has multiple clients (uTorrent, qBitTorrent, Deluge, etc.) for any average consumer to pick up and use. 

### Table Comparing HTTP, IPFS, and BitTorrent

| Feature              | HTTP                         | IPFS                         | BitTorrent                    |
|----------------------|------------------------------|------------------------------|-------------------------------|
| **Type**            | Client-server               | Distributed content network | Peer-to-peer file-sharing    |
| **Data Storage**    | Centralized                 | Decentralized, content-addressable | Decentralized                |
| **Reliability**     | Dependent on server availability | Content available as long as peers store it | Dependent on seeders/peers  |
| **Scalability**     | Limited to server capacity  | Scales with peer contribution | Scales with peer participation |
| **Speed**           | Server bandwidth-dependent | Peer-based, fast retrieval of content | Fast for popular files with many seeders |
| **Privacy**         | Server logs data requests  | Somewhat private; no central server | IPs visible to peers         |
| **Best For**        | Simple, one-to-one downloads | Hosting and sharing persistent content | Sharing large files efficiently |

---

# References
https://www.researchgate.net/publication/261495357_Improvements_on_the_security_of_P2P_file-sharing_system_based_on_JXTA

https://www.researchgate.net/publication/2473566_Incentives_build_robustness_in_BitTorrent

https://dl.acm.org/doi/10.1145/1402946.1402987

https://www.researchgate.net/publication/221260588_Challenges_and_Directions_for_Monitoring_P2P_File_Sharing_Networks_-_or_-_Why_My_Printer_Received_a_DMCA_Takedown_Notice

https://dl.acm.org/doi/10.1145/1030194.1015508

https://www.bittorrent.org/beps/bep_0003.html