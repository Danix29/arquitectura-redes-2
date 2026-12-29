# Network-layer impact of post-quantum cryptography

What `ML-KEM` and `ML-DSA` do to MTU, TCP and VPN behaviour. TLS sizes and latencies are **measured** in [`pq-tls-lab`](https://github.com/Danix29/pq-tls-lab); path, tunnel and IKEv2 figures are **calculated** from header sizes and marked as such.

## Summary

| Problem | Trigger | Effect | Mitigation |
|---|---|---|---|
| Hybrid `ClientHello` no longer fits one segment | Path MTU 1,280, WireGuard, some IPsec tunnels | 2 TCP segments; exposes middleboxes that expect 1 | Fix or replace those devices; test them |
| IKEv2 ML-KEM exceeds the MTU | `IKE_SA_INIT` cannot use IKE fragmentation | IP fragmentation or lost handshake | `RFC 9370` + `RFC 9242` + `RFC 7383` |
| `ML-DSA` chain exceeds `IW10` | `ML-DSA-65` leaf + 1 intermediate | +1 RTT per full handshake | Shorter or mixed chains, resumption |

## 1. `ClientHello` versus path MTU

### Measured sizes

`X25519MLKEM768` `ClientHello` handshake message (self-signed leaf runs):

| Stack | `X25519` | `X25519MLKEM768` | With 5 B TLS record header |
|---|--:|--:|--:|
| OpenSSL 3.5.6, Windows ([data][win]) | — | **1,395 B** | 1,400 B |
| OpenSSL 3.5.10, Linux ([data][linux]) | 212 B | **1,388 B** | 1,393 B |

The difference is the key share: `1,184 B` of ML-KEM-768 encapsulation key plus `32 B` of X25519 ([RFC 10024][rfc10024]).

### Segments per path (calculated)

TCP payload per segment is `MTU − IP header (20 IPv4 / 40 IPv6) − 20 (TCP) − 12 (timestamps, if used)`. The table uses the 1,400 B Windows record; the 1,393 B Linux record differs only where noted.

| Path | MTU | MSS | Payload with timestamps | Segments |
|---|--:|--:|--:|--:|
| Ethernet, IPv4 | 1,500 | 1,460 | 1,448 | 1 |
| Ethernet, IPv6 | 1,500 | 1,440 | 1,428 | 1 |
| PPPoE, IPv4 | 1,492 | **1,452** | 1,440 | 1 |
| PPPoE, IPv6 | 1,492 | 1,432 | 1,420 | 1 (20 B to spare) |
| IPsec ESP tunnel¹, inner IPv4 | 1,446 | 1,406 | 1,394 | **2** (1 with the Linux record) |
| IPsec ESP tunnel + NAT-T over PPPoE¹ | 1,430 | 1,390 | 1,378 | **2** |
| WireGuard², inner IPv4 | 1,420 | 1,380 | 1,368 | **2** |
| WireGuard², inner IPv6 | 1,420 | 1,360 | 1,348 | **2** |
| IPv6 minimum MTU | **1,280** | 1,220 | 1,208 | **2** |

¹ IPv4 outer header, AES-GCM, 16 B ICV; 8 B more for NAT-T. Other ciphers and encapsulations change the inner MTU.
² `wg-quick` default MTU of 1,420.

`1,452 B` is the IPv4 **MSS** on PPPoE, not its MTU (1,492). A plain PPPoE link does not split this `ClientHello`; a tunnel on top of it does.

### What this means

- **This is TCP segmentation, not IP fragmentation.** TCP cuts the record at the MSS. IPv6 routers never fragment ([RFC 8200](https://www.rfc-editor.org/rfc/rfc8200)); a wrong path MTU with filtered ICMPv6 *Packet Too Big* shows up as a stalled connection. Clamp the MSS on tunnel edges.
- **The real risk is software that expects one packet.** Servers or middleboxes that parse the `ClientHello` from a single `read()` fail when it arrives in two ([tldr.fail](https://tldr.fail)). Check firewalls, DPI, SNI-based load balancers and NAT devices.
- **These are minimal clients.** `openssl s_client` sends few extensions. Clients that send more will cross the thresholds sooner.
- **Larger groups always split.** `MLKEM1024` (`1,740 B`) and `SecP384r1MLKEM1024` (`1,837 B`) need 2 segments even on 1,500 B Ethernet ([captures][tcpseg]).
- **Two segments means two chances to lose one.** In the lab's 60 ms, 1 % loss run, the 2-segment `MLKEM1024` `ClientHello` had a p90 of `1,145.6 ms` against `126.4 ms` for `X25519MLKEM768`, caused by 1 s retransmission timeouts (25 trials, small sample) ([WAN data][wan]).

## 2. IPsec IKEv2 with multiple key exchanges

### Why TLS's approach does not carry over

IKEv2 normally runs over UDP, and its fragmentation ([RFC 7383][rfc7383]) only works on **encrypted** messages. `IKE_SA_INIT` is not encrypted, so a large KEM share there relies on IP fragmentation, which many firewalls and NATs drop.

[RFC 9370][rfc9370] solves this: `IKE_SA_INIT` keeps a classical (EC)DH, and up to **7 additional key exchanges** (`ADDKE1`–`ADDKE7`) follow in encrypted `IKE_INTERMEDIATE` exchanges ([RFC 9242][rfc9242]), which can be fragmented. Each one updates the SA keys.

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Responder
    I->>R: IKE_SA_INIT (ECDH, ADDKE1=ML-KEM-768, fragmentation supported)
    R->>I: IKE_SA_INIT (ECDH)
    I->>R: IKE_INTERMEDIATE {ML-KEM encapsulation key}
    R->>I: IKE_INTERMEDIATE {ML-KEM ciphertext}
    Note over I,R: SK_* keys updated
    I->>R: IKE_AUTH {certificates, AUTH}
    R->>I: IKE_AUTH {certificates, AUTH}
```

Cost: **3 round trips instead of 2** for one additional exchange. Child SA rekeys with additional exchanges use `IKE_FOLLOWUP_KE`.

The ML-KEM binding for IKEv2 is still an Internet-Draft, [`draft-ietf-ipsecme-ikev2-mlkem-09`][ikemlkem].

### Message sizes (calculated)

KE payload sizes come from the draft. Added: 57 B of IKE header and AES-GCM encrypted payload, 8 B UDP, 20/40 B IP. NAT-T adds 4 B more.

| `IKE_INTERMEDIATE` | KE payload | IKE message | IPv4 datagram | IPv6 datagram | Fits 1,280? |
|---|--:|--:|--:|--:|---|
| ML-KEM-768, request | 1,192 | 1,249 | 1,277 | **1,297** | IPv4 by 3 B; IPv6 no |
| ML-KEM-768, response | 1,096 | 1,153 | 1,181 | 1,201 | Yes |
| ML-KEM-1024, both | 1,576 | 1,633 | 1,661 | 1,681 | No, not even 1,500 |

So on a 1,280 B IPv6 path, even ML-KEM-768 needs two IKE fragments. That is harmless with `RFC 7383` negotiated, and is why ML-KEM does not belong in `IKE_SA_INIT` on unknown paths.

### Authentication is the bigger problem

`RFC 9370` only covers key exchange. PQ signatures in IKEv2 are a separate draft ([`draft-ietf-ipsecme-ikev2-pqc-auth-12`][ikeauth]), and they land in `IKE_AUTH`.

Estimate for `ML-DSA-65` with leaf + 1 intermediate: `11,135 B` of DER certificates ([measured][chains]) + `3,309 B` signature + other payloads ≈ **14.6 KB in each direction**.

| Fragmentation threshold ([RFC 7383][rfc7383] recommendation) | IKE fragments per direction |
|---|--:|
| 1,280 B (IPv6) | ~13 |
| 576 B (IPv4) | ~30 |

- IKEv2 over UDP has no congestion window, so `IW10` does not apply: fragments leave as a burst.
- Losing **one** fragment discards them all, and the whole message is retransmitted. With independent 1 % loss and 13 fragments, `0.99^13 ≈ 88 %` of attempts arrive complete.
- Check rate limiters and control-plane policers on VPN gateways: one handshake is now tens of UDP datagrams.

Options: ECDSA authentication while the key exchange is already post-quantum (protects against *harvest now, decrypt later*), shorter chains, or post-quantum pre-shared keys ([RFC 8784](https://www.rfc-editor.org/rfc/rfc8784)) as an interim measure.

## 3. TCP `IW10` and `ML-DSA` chains

[RFC 6928][rfc6928] allows an initial window of `min(10·MSS, max(2·MSS, 14600))`: about **14.6 KB** with a 1,460 B MSS. A server flight larger than that waits for an ACK.

### Measured: the +1 RTT step

Server flight with `X25519MLKEM768`, MTU 1,500, 100 ms RTT ([chains][chains] · [WAN][wan]):

| Chain | Server sends | Wire segments | Handshake (median) |
|---|--:|--:|--:|
| ECDSA P-256 leaf | 1,844 B | 2 | 206.1 ms |
| `ML-DSA-65` leaf | 10,207 B | 8 | 208.0 ms |
| `ML-DSA-65` leaf + 1 CA | **15,837 B** | **12** | **306.6 ms** |
| `ML-DSA-65` leaf + 2 CAs | 21,421 B | 15 | 308.5 ms |
| `ML-DSA-87` leaf + 1 CA | 21,071 B | 15 | 308.5 ms |

Wire segments depend on how the server splits its writes: the Docker bridge capture counts 17 for `ML-DSA-87` + 1 CA ([captures][tcpseg]).

### Smaller MSS, smaller window (calculated)

`IW10` is counted in segments, so tunnels and small MTUs shrink it in bytes. Figures are lower bounds, `ceil(bytes / payload)`; real captures can need more.

| Chain | Ethernet IPv4 (1,448) | WireGuard (1,368) | IPv6 1,280 (1,208) |
|---|--:|--:|--:|
| `ML-DSA-65` leaf | 8 | 8 | 9 |
| ECDSA leaf + `ML-DSA-65` CA | 8 | 8 | 9 |
| `ML-DSA-44` leaf + 1 CA | 9 | 9 | 10 (at the limit) |
| `ML-DSA-87` leaf | 10 (at the limit) | 10 (at the limit) | **12** |
| `ML-DSA-65` leaf + 1 CA | **11** | **12** | **14** |

`ML-DSA-87` with a single leaf fits on Ethernet but not on a 1,280 B path.

### Mitigations

| Option | Pros | Cons |
|---|---|---|
| Raise `initcwnd` (e.g. 20) | One-line server change | Only your servers; more aggressive on congested links |
| ECDSA leaf + `ML-DSA-65` CA (`10,716 B`) | Fits `IW10`; CA signature is post-quantum | Handshake authentication stays classical |
| Session resumption | No certificates sent | Does not help first contact |
| Certificate compression ([RFC 8879](https://www.rfc-editor.org/rfc/rfc8879)) | Easy to enable | **Not enough**: 1.6 % saving, still 1,046 B over ([data][compression]) |
| [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) | Removes most signatures from the handshake | Still a draft |

## Checklist for a network design

1. Measure the real path MTU, including every tunnel; clamp MSS at tunnel edges.
2. Allow ICMPv6 *Packet Too Big* and ICMP *Fragmentation Needed*.
3. Test middleboxes with a `ClientHello` split in two segments.
4. In IKEv2, require `RFC 7383`, keep ML-KEM out of `IKE_SA_INIT`, and verify `RFC 9370` interoperability between vendors.
5. Budget the server flight against `10 × MSS` before deploying `ML-DSA` certificates.

## Limits of this analysis

- Lab figures come from emulated links and one software stack; see the [limitations](https://github.com/Danix29/pq-tls-lab#limitations).
- Path, tunnel and IKEv2 tables are arithmetic, not captures. No IKEv2 or PPPoE testbed was run.
- QUIC is out of scope.

[win]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/windows-openssl-3.5.6.md
[linux]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/linux-openssl-3.5.10.md
[chains]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/linux-openssl-3.5.10-chains.md
[tcpseg]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/linux-openssl-3.5.10-tcp-segments.md
[wan]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/linux-openssl-3.5.10-wan.md
[compression]: https://github.com/Danix29/pq-tls-lab/blob/011f712/results/linux-openssl-3.5.10-compression.md
[rfc6928]: https://www.rfc-editor.org/rfc/rfc6928
[rfc7383]: https://www.rfc-editor.org/rfc/rfc7383
[rfc9242]: https://www.rfc-editor.org/rfc/rfc9242
[rfc9370]: https://www.rfc-editor.org/rfc/rfc9370
[rfc10024]: https://www.rfc-editor.org/rfc/rfc10024
[ikemlkem]: https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/09/
[ikeauth]: https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-pqc-auth/12/
