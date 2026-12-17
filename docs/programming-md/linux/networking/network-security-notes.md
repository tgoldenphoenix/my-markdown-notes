# Networking Security

## Basic Terminologies

**Confidentiality** is the security principle that ensures data is kept private and is only accessible to authorized individuals or systems.

**Data integrity**, so that the receiving entity can check for any tampering of the datagram that may have occurred while the datagram was in transit.

## Firewalls

You have probably heard the term firewall before regarding a piece of software on your PC. For example, Windows PCs use `Microsoft Defender Firewall` by default. This kind of firewall is a `host-based firewall`. It examines network traffic entering and exiting the host device and then decides to allow or deny (block) it. It makes these decisions based on a set of defined rules.  
However, this is not the kind of firewall you need to know for the CCNA. The kind of firewall we will cover is the network firewall.

A `network firewall` is a separate hardware appliance that serves a purpose similar to a host-based firewall but on a larger scale. It inspects all traffic entering and exiting a network and decides to allow or deny it based on a set of configured rules.  
Traffic bên ngoài vào firewall > router > switch > hosts inside LAN.

---

Because a firewall reads both the IP address (Layer 3) and the TCP/UDP port number + connection state (Layer 4), it is commonly described as a **Layer 3/4** device.

- Layer 3: Network: Source IP, Destination IP,
  - Allow traffic from `203.0.113.10/32` (your home IP) and block `198.51.100.55`.
- Layer 4: Transport: Protocol (TCP vs. **UDP**), Source Port, Destination Port
  - Allow **TCP port 22** (SSH/SFTP) and **TCP port 443** (HTTPS); drop UDP port 53

Layer 4 Matters Most for Firewalls. Ports Separate Services on One IP: A single server IP (`10.0.1.15`) might run an SSH daemon on **TCP 22**, a web server on **TCP 80**, and a database on **TCP 5432**. Without Layer 4 inspection, a Layer 3-only filter could only allow or block the entire IP—with Layer 4, the firewall lets you open port `22` while keeping port `5432` locked.

### Windows Firewall

k

## Network-Layer Security: IPsec and Virtual Private Networks

The **IP security protocol**, more commonly known as **IPsec**, provides security at the network layer. IPsec secures IP datagrams between any two network-layer entities, including hosts and routers. Many institutions (corporations, government branches, non-profit organizations, and so on) use IPsec to create virtual private networks (VPNs) that run over the public Internet.

## VPN

access control mechanisms

Vẫn dùng chung internet chứ ko phải leased line riêng.

VPN có thể là 1 hardware device (router) hoặc là 1 app

[Virtual private network vs (actual) private network](https://www.quora.com/What-is-the-difference-between-a-VPN-and-a-private-network). VPN is a private connection over a public network (the Internet).

## VPN tunnel

The VPN tunnel encrypts the user’s internet traffic and routes it to a remote VPN server. From there, the data is decrypted and delivered to its intended destination.

The encrypted connection enables a secure, private pathway for the user’s internet traffic. Consequently, the user’s online activities remain hidden from prying eyes and cyber threats. Also, the VPN tunnel helps to ensure all data’s confidentiality, integrity and authenticity as it travels across public networks.

### Point-to-Point Tunnelling Protocol (PPTP)

While PPTP is a popular and widely used VPN protocol, it has significant security weaknesses that make it less secure than other options. As such, it’s best to evaluate your security needs and consider alternative options when choosing this protocol.

The Point-to-Point Tunneling Protocol (PPTP) is an obsolete method for implementing virtual private networks. PPTP has many well known security issues.

pros: easy to set up, fast (for gaming & video streaming), cheap, Many VPN providers support it, Pre-installed on many devices, Compatible with most platforms
cons: has the weakest security

### L2TP/IPSec

One of the protocol’s key benefits is its broad support across multiple VPN providers and platforms, such as Windows, macOS, iOS and Android. However, it can be slower than other VPN protocols because of its resource-intensiveness and additional layers of security.

L2TP use IPSec to provide encryption

IPSec is a set of protocols for security at the network layer of the OSI model. IPSec provides authentication and encryption

The IPsec protocols AH and ESP can be implemented in a host-to-host transport mode, as well as in a network tunneling mode.

In transport mode, only the payload of the IP packet is usually encrypted or authenticated. The routing is intact, since the IP header is neither modified nor encrypted

In tunnel mode, the entire IP packet is encrypted and authenticated. It is then encapsulated into a new IP packet with a new IP header. Tunnel mode is used to create virtual private networks for network-to-network communications (e.g. between routers to link sites), host-to-network communications (e.g. remote user access) and host-to-host communications (e.g. private chat).

## Encryption & Encoding

Base64 encoding is a way of translating raw binary data (1s and 0s) into plain, printable ASCII text characters (`A–Z`, `a–z`, `0–9`, `+`, `/`, and `=` for padding) so that binary data can safely travel through text-only systems without getting corrupted.

It is not encryption—anyone can decode Base64 back into the exact original bytes instantly with zero secret key.

An Ed25519 public key is actually 32 bytes of raw binary data (plus a short header). If you pasted raw binary bytes directly into `~/.ssh/known_hosts` or `authorized_keys`:

- Some bytes would map to invisible control characters like **newline (`\n`)**, **null (`\0`)**, or **space (` `)**.
- SSH parsers split `known_hosts` lines by spaces and newlines—a raw binary byte matching `0x0A` (newline) or `0x20` (space) would literally break the line in half and corrupt the key.

Base64 guarantees the output contains **only safe, single-line text characters** with no spaces, quotes, or line breaks.

---

A **SHA-256 fingerprint** is _a unique, fixed-length digital ID created by running data—like a file, message, or security certificate—through the SHA-256 cryptographic hash algorithm_. It always produces a 256-bit (32-byte) value, which usually shows up as a 64-character hexadecimal string.

### ssh-ed25519

`ssh-ed25519` is the modern, default public-key signature algorithm used in Secure Shell (SSH) connections, based on the Edwards-curve Digital Signature Algorithm (EdDSA). It has been supported in OpenSSH since version 6.5 (2014) and became the default algorithm in OpenSSH 9.5 (2023).

### RSA

RSA stands for **Rivest Shamir Adleman**, and it was invented by:

1. Ron Rivest
2. Adi Shamir
3. Leonard Adleman

RSA comes from the first letters of their last names.

---

The **RSA (Rivest-Shamir-Adleman) cryptosystem** is a family of public-key cryptosystems, one of the oldest widely used for secure data transmission.

OpenSSH also supports the `ECDSA` and `ED25519` signature algorithms. You’ll find some rather obscure technical differences between the default RSA and both ECDSA and ED25519, which have the advantage of being based on elliptic curves. But all are considered reasonably secure. One thing to keep in mind with ECDSA and ED25519 is that they might not yet be fully supported with some older implementations.

You should no longer assume that `DSA` is supported by all implementations of OpenSSH. Due to suspicions surrounding its origins, DSA is widely avoided in any case.

## Terms

confident: tự tin | confidential: bảo mật

leased lines (kênh riêng). Link của [VNPT](https://vnpt.com.vn/doanh-nghiep/san-pham-dich-vu/kenh-thue-rieng/)
Request for Comments (RFC) [wiki](https://en.wikipedia.org/wiki/Request_for_Comments)

 **extra, intra, and inter words**
Words beginning with three Latin prefixes: Extra means "outside" or "beyond", Intra mean "within" (as in happening within a single thing), Inter means "between" or "among" (as in happening between two things).

An `intranet` is a computer network for sharing information, easier communication, collaboration tools, operational systems, and other computing services within an organization, usually to the exclusion of access by outsiders. The term is used in contrast to public networks, such as the Internet, but uses the same technology based on the Internet protocol suite.

An intranet is sometimes contrasted to an **extranet**. While an intranet is generally restricted to employees of the organization, extranets may also be accessed by customers, suppliers, or other approved parties.

`Ingress` means traffic or data moving into a system, network, or cloud environment, while `egress` means traffic or data moving out of it.

`Living Off the Land Binaries` (LOLBins) are legitimate, pre-installed operating system tools and utilities that attackers abuse to carry out stealthy post-exploitation tasks without dropping custom malware. Because these tools are trusted and signed by the OS vendor, they often blend into normal administrative activity and bypass traditional signature-based security