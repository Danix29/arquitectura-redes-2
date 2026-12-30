# Computer Networks II — UAH (`arquitectura-redes-2`)

**Enterprise dynamic routing (OSPF) & post-quantum network-layer analysis** (*Arquitectura de Redes II · Universidad de Alcalá, GII · 2025–26*) — real **5-router Cisco 2620XM OSPF Area 0** lab verifying SPF path selection, failover convergence, ECMP load balancing and non-preemptive DR/BDR elections, paired with a quantified **PQC impact study** (`docs/pqc-network-impact.md`).

![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-2620XM_OSPF-0284C7?style=flat-square&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-.pkt_Lab-0F172A?style=flat-square)
![PQC](https://img.shields.io/badge/PQC_Analysis-RFC_10024_%2F_9370_%2F_6928-059669?style=flat-square)
![UAH](https://img.shields.io/badge/UAH-GII_2025--26-085041?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

---

## Real PL2 topology — OSPF Area 0

Drawn directly from the lab report [`PL2DanielDelNogalBuchanan.pdf`](PL2DanielDelNogalBuchanan.pdf) (`R1`–`R5`, Switch `2950-24`, `PC1`–`PC5`), showing real subnets, serial link bandwidths, OSPF cost calculations (`C = ⌊100 Mbps / BW⌋`), and the three DR/BDR election outcomes:

![Real 5-Router OSPF Topology, Link Costs and DR/BDR Elections](docs/assets/ospf-topology-metrics.png)

### Addressing & link cost table

| Segment | Subnet | Bandwidth / Medium | OSPF Cost | Connected Devices |
|---|---|---|--:|---|
| LAN 1 | `1.0.0.0/24` | 100 Mbps FastEthernet | `1` | `R1` (`.1`), `PC1` (`.2`) |
| LAN 2 | `2.0.0.0/24` | 100 Mbps FastEthernet | `1` | `R2` (`.1`), `PC2` (`.2`) |
| LAN 4 | `4.0.0.0/24` | 100 Mbps FastEthernet | `1` | `R4` (`.1`), `PC4` (`.2`) |
| LAN 5 | `5.33.33.0/24` | 100 Mbps FastEthernet | `1` | `R5` (`.1`), `PC5` (`.2`) |
| Shared Broadcast LAN | `34.5.0.0/24` | 100 Mbps Switch `2950-24` | `1` | `R3` (`.3`), `R4` (`.4`), `R5` (`.5`) |
| WAN R1–R2 | `12.0.0.0/30` | 512 Kbps Serial | `195` | `R1` (`S0/1` `.2`), `R2` (`S0/0` `.1`) |
| WAN R1–R3 | `13.0.0.0/30` | 1,544 Kbps Serial | `128` → **`131`** | `R1` (`S0/0` `.1`), `R3` (`S0/1` `.2`) |
| WAN R2–R3 | `23.0.0.0/30` | 1,544 Kbps Serial | `64` | `R2` (`S0/1` `.2`), `R3` (`S0/0` `.1`) |
| Loopback (Stage 3) | `100.0.0.1/32` | Virtual `Loopback0` | — | `R4` (forces Router ID `100.0.0.1`) |

---

## Verified lab experiments

1. **SPF path selection (`193 < 196`):** from `PC1` to `PC2` (`2.0.0.2`), OSPF selects **`PC1 → R1 → R3 → R2 → PC2`** (4 hops, cost `128 + 64 + 1 = 193`) over the direct 512 Kbps link (`195 + 1 = 196`).
2. **Link failure & reconvergence:** shutting down `R1 Serial0/0` forces OSPF to recompute and install the direct `R1 → R2` route (cost `196`, 3 hops), verified via `tracert 2.0.0.2`.
3. **ECMP equal-cost load balancing:** setting `ip ospf cost 131` on both ends of `R1–R3` equalizes both paths (`131 + 64 + 1 = 196` vs `195 + 1 = 196`), installing **both** next hops in `R1` and `R2` routing tables simultaneously.
4. **Non-preemptive DR/BDR election (`34.5.0.0/24`):**
   - **Default boot order (all pri=1):** `R3` (`34.5.0.3`) boots first → **DR**, `R4` (`34.5.0.4`) → **BDR**, `R5` (`34.5.0.5`) → **DROTHER**.
   - **Reload with `R4 Loopback0 = 100.0.0.1`:** `R4` wins **DR** via highest loopback Router ID; `R5` beats `R3` for **BDR**.
   - **Priority override (`R5 ip ospf priority 100`):** `R5` wins **DR** by priority, while `R3` claims **BDR** ahead of `R4` during sequential boot — proving OSPF does not preempt already-elected DR/BDR roles.

<details>
<summary><strong>Real Cisco IOS CLI snippets from the PL2 lab</strong></summary>

```bash
! R1 — OSPF Area 0 process
R1(config)# router ospf 1
R1(config-router)# network 12.0.0.0 0.0.0.3 area 0
R1(config-router)# network 13.0.0.0 0.0.0.3 area 0
R1(config-router)# network 1.0.0.0 0.0.0.255 area 0

! Equalize R1-R3 cost to trigger ECMP (both ends)
RX(config)# interface serial X/X
RX(config-if)# ip ospf cost 131

! Stage 3: override Router ID via Loopback on R4
R4(config)# interface loopback 0
R4(config-if)# ip address 100.0.0.1 255.255.255.255

! Stage 4: force DR on LAN segment via interface priority on R5
R5(config)# interface fastEthernet 0/0
R5(config-if)# ip ospf priority 100

! Verification
R3# show ip ospf neighbor
R1# show ip route
```

</details>

---

## Post-quantum impact on the network — [`docs/pqc-network-impact.md`](docs/pqc-network-impact.md)

Technical analysis pairing **measured TLS 1.3 data from [`pq-tls-lab`](https://github.com/Danix29/pq-tls-lab)** with **header-exact MTU, tunnel and IKEv2 calculations** across modern IETF standards:

| Layer / Mechanism | Key Finding | Standard |
|---|---|---|
| **Hybrid TLS `ClientHello`** | `1,395 B` (Win OpenSSL 3.5.6) / `1,388 B` (Linux 3.5.10) fits plain PPPoE (MTU `1,492`, MSS `1,452`), **splits into 2 TCP segments** on WireGuard (`1,420`) and IPv6 min MTU (`1,280`) | [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024) |
| **IPsec `IKEv2` + ML-KEM** | `IKE_INTERMEDIATE` request (`1,297 B` over IPv6) exceeds `1,280 B`, requiring encrypted IKE fragmentation (`RFC 7383`) instead of `IKE_SA_INIT` IP fragments; `ML-DSA-65` + 1 CA ≈ `14.6 KB` (~13 IPv6 fragments) | [RFC 9370](https://www.rfc-editor.org/rfc/rfc9370) · [RFC 7383](https://www.rfc-editor.org/rfc/rfc7383) |
| **TCP `IW10` cliff** | Measured `ML-DSA-65` leaf + 1 CA (`15,837 B`) exceeds `14,600 B`, jumping handshake median from **`208.0 ms` → `306.6 ms`** at `100 ms` RTT (+1 full RTT) | [RFC 6928](https://www.rfc-editor.org/rfc/rfc6928) |

Read the full document: **[`docs/pqc-network-impact.md`](docs/pqc-network-impact.md)**.

---

## Repository structure

```text
arquitectura-redes-2/
├── docs/
│   ├── pqc-network-impact.md             # PQC MTU/TCP/IKEv2/IW10 analysis
│   └── assets/
│       └── ospf-topology-metrics.png     # Real PL2 OSPF schematic & experiments
├── Ejercicio6.2.pkt                      # Cisco Packet Tracer scenario
├── PL2DanielDelNogalBuchanan.pdf         # Submitted OSPF lab report (17 pages)
└── LICENSE                               # MIT License
```

---

<sub>Arquitectura de Redes II · Grado en Ingeniería Informática · Universidad de Alcalá (2025–26) · [MIT License](LICENSE)</sub>
