# DSN Assure — sealed seat calls

SHA-256 fingerprints of DSN Assure's Grid Seat forecasts. Each forecast is sealed before CTUIL's compliance date and opens after the date shown. The opened file must hash to the fingerprint below, character for character.

| Edition | Compliance date | Sealed (IST) | Substations | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 31.12.2026 | 26.11.2026, 10:37 | 27 | 30.06.2027 | `92df8c8c0a07169ad3a1c6c2467efcf74191a153c72de180dc3cb9834f3d7503` |
| 1 | 30.01.2027 | 26.11.2026, 10:37 | 2 | 30.07.2027 | `eaf166276e08653793e31685e567fc64290258486e95bdbedc05bab4af3663f0` |
| 2 | 31.12.2026 | 27.11.2026, 11:05 | 27 | 30.06.2027 | `b9c7e9e97f68ea7d29fb6507effb856ed6b4033a88dc8a901a7453e85fa02b2a` |
| 2 | 30.01.2027 | 27.11.2026, 11:05 | 2 | 30.07.2027 | `826305f20d888fe48c95099c7760bf66c158e67bc3d372c2f751b01a11ec1829` |

## Sealed document findings

Defects found in public tender documents (arithmetic, units, definitions, cross-references, conflicts between documents) before the issuer corrects them. Each set is a canonical JSON file (sorted keys, no whitespace) that opens after the date shown and must hash to the fingerprint below.

| Set | Findings | Tenders | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 17 | 5 | 05.12.2026, 20:05 | 31.12.2026 | `ac2036a49eb0db9aa4af544bc916c221fc87b6de1b6eecb34498c74f19de72b3` |

## Sealed event forecasts

Forecasts of public events in India's power sector (regulations, tenders, Gazette notices, CTUIL lists). Each question resolves from the issuer's own document. The file opens after the date shown and must hash to the fingerprint below.

| Edition | Questions | Resolve between | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 50 | 07.12.2026 – 15.04.2027 | 05.12.2026, 18:02 | 15.04.2027 | `796a124ea93778cbb92637b03a7610dec1e897e11cf918b325493885cd8cd64e` |
| 2 | 10 | 14.12.2026 – 18.01.2027 | 11.12.2026, 12:06 | 19.01.2027 | `acd40d559c76a7ee7b9f65e7017046430af66aa07185e55c0473f04eb71ffb2f` |

## Sealed grid seat auction calls

Calls on the auction of surrendered inter-State connectivity under CERC Order 11/SM/2026: whether a seat is auctioned and whether it clears above the base price. Each call resolves from CTUIL's own notices. The file opens after the date shown and must hash to the fingerprint below.

| Edition | Calls | Resolve by | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 49 | 30.06.2027 | 08.12.2026, 10:21 | 30.06.2027 | `926c091930664a54b6db93f52f539602b526b7b5682af3e5772bab8ec816ef9d` |

## Sealed order-timing calls

Calls on whether the Central Electricity Regulatory Commission issues its order in pending petitions by a fixed date. Each call resolves from the Commission's own orders. The file opens after the date shown and must hash to the fingerprint below.

| Edition | Calls | Resolve by | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 126 | 31.03.2027 | 07.12.2026, 13:48 | 31.03.2027 | `1679f9233c61974e7e9ceca91f652afb535799006dba24787d0eb26361a983f9` |
| 2 | 555 | 31.03.2027 | 11.12.2026, 12:06 | 31.03.2027 | `b0eaf3008bf86e82b57253ec1000e48f6f6edd40046bdb6b7ce8c8453690a360` |

## Sealed revocation outcome calls

Calls on how the Central Electricity Regulatory Commission decides pending disputes over the revocation of inter-State connectivity: whether the connectivity is kept, and whether keeping it carries a payment. Each call resolves from the Commission's own orders. The file opens after the date shown and must hash to the fingerprint below.

| Edition | Calls | Resolve by | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|
| 1 | 12 | 30.06.2027 | 08.12.2026, 12:50 | 30.06.2027 | `8da26514143d7dd123b1ed62bef43a4b0729b682ef76edbfa7b50e4ffe1ac98d` |

## Sealed power-readiness calls

Calls on when announced data-centre campuses get grid access and power. Each call resolves from CTUIL's own lists or the regulator's own orders. The file opens after the date shown and must hash to the fingerprint below.

| Edition | Area | Calls | Resolve by | Sealed (IST) | Opens after | SHA-256 |
|---|---|---|---|---|---|---|
| 1 | Maharashtra | 4 | 31.12.2028 | 17.12.2026, 12:11 | 30.04.2029 | `5aecfa7c94bbc4507773e9e5c9080043ceee84307f9945ca9b5319a8d5ad3306` |

Page: https://dsnikam.in/grid-seats/proof · Machine-readable: `seals.json`
