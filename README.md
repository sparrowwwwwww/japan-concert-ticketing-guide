# Japan Concert Ticketing & Stadium Compatibility Matrix (2026–2027 Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264016.svg)](https://doi.org/10.5281/zenodo.25264016) [![CERN Zenodo Community](https://img.shields.io/badge/CERN_Zenodo_Community-tixvoy-0F4C81)](https://zenodo.org/communities/tixvoy/) [![Figshare DOI](https://img.shields.io/badge/Figshare_DOI-10.6084%2Fm9.figshare.35342818-4E536B)](https://doi.org/10.6084/m9.figshare.35342818) [![Harvard Dataverse](https://img.shields.io/badge/Harvard_Dataverse-tixvoy-A51C30)](https://dataverse.harvard.edu/dataverse/tixvoy) [![OpenML Dataset](https://img.shields.io/badge/OpenML_Dataset-%2348339-2B7BB9)](https://www.openml.org/d/48339)

An open, structured reference dataset maintained by **[TIXVOY Research](https://tixvoy.com/en)** (curated in the official **CERN Zenodo Research Community** at [`zenodo.org/communities/tixvoy`](https://zenodo.org/communities/tixvoy/) & [`10.5281/zenodo.25264016`](https://zenodo.org/records/25264016), **Figshare** at [`10.6084/m9.figshare.35342818`](https://figshare.com/articles/dataset/2027_Japan_Concert_Ticketing_Compatibility_Five-Dome_Price-Spread_Benchmark_Dataset_7_474_Audited_Listings_/35342818), **OpenML** at [`openml.org/d/48339`](https://www.openml.org/d/48339), and **Harvard Dataverse** at [`dataverse.harvard.edu/dataverse/tixvoy`](https://dataverse.harvard.edu/dataverse/tixvoy)) documenting overseas fan eligibility, `+81` SMS verification barriers, credit card acceptance, digital ticket transfer rules, and dome/stadium seating mechanics across Japan's live entertainment ecosystem.

- **Machine-Readable Data & Press Study:**
  - [`price-study-2027.html`](https://sparrowwwwwww.github.io/japan-concert-ticketing-guide/price-study-2027.html) & [`data/japan_concert_price_spread_2027.json`](data/japan_concert_price_spread_2027.json) — 7,474-listing empirical study of regional dome price spreads (`-38.2%` to `-65.6%`) & Sunday Shinkansen discounts (`-62.6%`)
  - [`data/ticketing_platforms_2027.json`](data/ticketing_platforms_2027.json) — 6 major Japanese ticketing platforms & e-ticket apps
  - [`data/ticketing_platforms_2027.csv`](data/ticketing_platforms_2027.csv) — Flat CSV matrix for researchers & developers
  - [`data/japan_music_festivals_2027.json`](data/japan_music_festivals_2027.json) — Overseas ticketing & wristband pickup rules for Fuji Rock, Summer Sonic, CENTRAL 2027 Yokohama, and rockin'on sonic
  - [`data/japan_major_venues_seating.json`](data/japan_major_venues_seating.json) — Capacities, bowl tiers, gate-assignment mechanics, and transit bottlenecks for Japan's top stadiums and domes

---

## 1. 2026–2027 Japan Ticketing Platforms: Overseas Fan Compatibility Matrix

Unlike Western first-come-first-served queues with dynamic pricing, major concerts in Japan rely on multi-round fixed-price lotteries (*Chusen* / `抽選`) and strict anti-scalping mobile authentication.

| Platform / App | `+81` Phone Required? | Overseas Credit Card | Ticket Format | Companion Transfer (`同行者分配`) | Score | Deep-Dive Guide |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **Konbini Paper Ticket** (`7-Eleven` / `Lawson Loppi` / `FamilyMart`) | **No** (at store redemption) | Cash in JPY at counter / Global FC checkout | Physical security paper ticket | Flexible physical handoff (unless lead FC ID check applies) | **5 / 5** | [Konbini Pickup Guide](https://tixvoy.com/en/news/japan-konbini-ticket-pickup-guide) |
| **AnyPASS** (`エニーパス`) | **No** (supports `+1`, `+44`, `+82`, `+86`, `+886`, `+852`, etc.) | Depends on primary seller (`mu-mo`, `Weverse`, `Pia`) | Dynamic QR smartphone app | **Parent ticket (`母券`) locked** to buyer's phone; **Child tickets (`子券`) transferable** globally | **4 / 5** | [AnyPASS App Guide](https://tixvoy.com/en/news/japan-anypass-app-guide) |
| **ticket board** (`チケボ` / `LIVE QR Plus`) | **No** (select *Other than Japan* residence) | Yes (3D Secure Visa / Mastercard / JCB on global tours) | `LIVE QR Plus` app | Companion must hold a free `ticket board` account prior to distribution | **4 / 5** | [ticket board & LIVE QR Plus Guide](https://tixvoy.com/en/news/japan-ticket-board-live-qr-plus-guide) |
| **Ticket Pia & MOALA** (`チケットぴあ`) | **Yes** for domestic Pia account (`+81` caller-ID voice auth); **No** for MOALA URL recipient | Inbound English pages accept 3DS2 overseas cards | `MOALA Ticket` browser stamp / app or Cloak paper | Cloak distribution URL lets companions claim sub-tickets without `+81` SMS | **4 / 5** | [Electronic Ticket Guide](https://tixvoy.com/en/news/japan-electronic-ticket-guide) |
| **Lawson Ticket** (`ローチケ`) | **Yes** for standard WEB account & e-ticket app; **No** on dedicated Global FC portals (`l-tike.com/st1/`) | Global FC pages accept overseas cards; Japan FC rounds often require in-store Loppi cash | Lawson e-Ticket app or Loppi paper ticket | Paper tickets handed physically; e-tickets bind companion phone number | **3 / 5** | [Japan Platforms Overview](https://tixvoy.com/en/news/japan-ticket-platforms-guide-2026) |
| **Rakuten Ticket** (`楽天チケット`) | **Yes** for domestic app SMS auth; **No** on event-specific Inbound English pages | Accepts overseas Visa / Mastercard on designated inbound listings | Rakuten Ticket Smartphone App or Konbini paper | Event-dependent; domestic app tickets lock lead purchaser device | **3 / 5** | [Japan Platforms Overview](https://tixvoy.com/en/news/japan-ticket-platforms-guide-2026) |
| **e+ (eplus) & Suma-Chike** (`イープラス` / `スマチケ`) | **Yes** (`+81` SMS/voice call + SIM match inside domestic app); **No** on `ib.eplus.jp` / `eplus.tickets` | `ib.eplus.jp` accepts foreign cards (Alipay/WeChat on general sales); domestic `eplus.jp` rejects most non-JP issuers | SIM-locked `Suma-Chike` app, konbini paper, or inbound QR | Domestic Suma-Chike requires verified `e+` account or simultaneous entry | **2 / 5** | [e+ (eplus) Complete Guide](https://tixvoy.com/en/news/eplus-ticket-guide) |

> **Phone Verification Reference:** For technical details on why `050` VoIP numbers fail SMS/voice caller-ID checks and how international visitors legally navigate `+81` requirements, see the [Japan Concert Phone Number Guide](https://tixvoy.com/en/news/japan-concert-tickets-phone-number-guide).

### 1B. Hardware, Kiosk & Portal Rule Changes Verified (December 2026 JST)

1. **FamilyMart Retired `FamiPort` Kiosks:** Standalone `FamiPort` terminals have been discontinued nationwide. All FamilyMart ticket pickups (`e+` and `Ticket Pia` 13-digit `引換票番号`) now run directly on the green **Multi-Copy Machine (`マルチコピー機`)** touchscreen (print the `申込券` receipt and hand it to the cashier within 30 minutes; note Tuesday/Wednesday `01:30–05:30 JST` system maintenance downtime).
2. **Lawson Ticket's Two Separate Overseas Paths:** While standard `l-tike.com` blocks overseas account registration and limits non-members to select general sales, major stadium tours (e.g., **BTS WORLD TOUR 'ARIRANG' IN JAPAN**, announced Dec 14, 2026 for Sapporo Dome & MUFG Stadium) deploy dedicated **`l-tike.com/st1/` Global Fanclub lottery portals** (such as Weverse Global/US ARMY presale: sign-up `2027-02-15` to `02-18 JST`, lottery `02-25` to `02-28 JST`) that do **not** require a `+81` phone number or Lawson WEB account, issuing physical tickets with mandatory original passport + dynamic membership card verification.
3. **Standard Domestic Play-Guide Surcharges:** Typical domestic primary orders add `¥220–¥330` system usage fee + `¥110–¥165` store/app issuing fee per ticket (plus `¥550–¥1,100` special presale handling fee on early lottery tiers), whereas `ib.eplus.jp` inbound allocations commonly bundle handling charges into the listed price.

---

## 2. Major Japanese Stadiums & Domes: Gate vs. Seat Assignment Mechanics

In Japan, winning a ticket lottery (`当選`) confirms your **price tier** (`SS`, `VIP`, `S`, `Annotated Specified Seat / 注釈付指定席`), **not your exact row and seat**. Most dome and stadium productions reveal only an **Entry Gate (`入場ゲート`)** 3–7 days before the show and issue exact seat coordinates at or shortly before entry.

| Venue | City | Concert Capacity | Tier Architecture | Key Operational Note |
| :--- | :--- | :---: | :--- | :--- |
| **MUFG Stadium (Japan National Stadium)** | Tokyo | ~67,750 | Pitch (`Arena`) + 1st / 2nd / 3rd Bowl Stands | Open-air stadium (`360°` center-stage tours reach ~65k–70k/night); 3 rail lines disperse crowds efficiently. |
| **Nissan Stadium** | Yokohama | ~72,000 | Pitch (`Arena`) + 1st & 2nd Tier Stands | Largest stadium capacity in Japan; allow 60–90 min post-show crowd control buffer to Shin-Yokohama Shinkansen. |
| **Tokyo Dome** | Tokyo | ~55,000 | `Arena`, `1st Stand` (Lower), `Balcony`, `2nd Stand` (Upper) | Gates `11` / `25` historically skew Arena & Lower Bowl; Gates `40` / `41` skew `2nd Stand` ([Tokyo Dome Venue Guide](https://tixvoy.com/en/news/tokyo-dome-concert-venue-guide)). |
| **Daiwa House Premist Dome (Sapporo Dome)** | Sapporo | ~53,000 | `Arena` + Single Continuous Bowl Stand | Served by a single subway station (`Fukuzumi`, Toho Line) — budget 60–90 min post-concert exit time. |
| **Kyocera Dome Osaka** | Osaka | ~50,000 | `Arena`, `Lower Stand (下段)`, `Vista (6F–8F)`, `Upper Stand (上段)` | Gates `1/3/4/6` serve main concourse; Gates `10/11` frequently route Upper Stand seating. |
| **Vantelin Dome Nagoya** | Nagoya | ~49,000 | `Arena`, `Lower Stand`, `Prime Box (4F)`, `Panorama (5F)` | 15-min covered skywalk from `Nagoya Dome-mae Yada` subway station. |
| **Mizuho PayPay Dome Fukuoka** | Fukuoka | ~48,000 | `Arena`, `Lower/Upper Bowl`, `Field Seats`, `Super Box` | Use `Tojinmachi` subway walk (15 min) or direct Nishitetsu shuttle buses to Hakata/Tenjin. |
| **K-Arena Yokohama** | Yokohama | 20,033 | `Level 1` (Arena), `Level 3`, `Level 5`, `Level 7` | Purpose-built fan-shaped music arena where every seat faces forward; use the new pedestrian bridge to Yokohama Station. |

---

## 3. Japan's Ticket Anti-Scalping Law (`チケット不正転売禁止法`) & Buyer Safety

Japan's **Act on Ensuring Appropriate Distribution of Entertainment Tickets** (effective June 14, 2019) regulates unauthorized commercial resale above face value for designated identifiable tickets while distinguishing primary lottery failures, official face-value trade windows (`公式リセール`), and companion sub-ticket rules.

- [Complete Foreigner's Guide to Buying Japan Concert Tickets](https://tixvoy.com/en/news/japan-concert-tickets-foreigners-guide)
- [How Japan's Concert Ticket Lottery (`抽選`) Works](https://tixvoy.com/en/news/japan-concert-ticket-lottery-guide)
- [Japan Concert Ticket Pricing & Fee Breakdown](https://tixvoy.com/en/news/japan-concert-ticket-pricing-deep-analysis)
- [Japan Ticket Resale Law & Overseas Buyer Safety Guide](https://tixvoy.com/en/news/japan-ticket-resale-legal-guide)

---

## 4. Multilingual Guides (`EN` · `KO` · `JA` · `ZH`)

- **English:** [TIXVOY Japan Live Events & Overseas Ticketing Hub](https://tixvoy.com/en) · [Foreigner's Ticketing Guide](https://tixvoy.com/en/news/japan-concert-tickets-foreigners-guide)
- **한국어 (Korean):** [TIXVOY 일본 콘서트 티켓 플랫폼](https://tixvoy.com/ko) · [외국인 일본 콘서트 티켓 예매 완벽 가이드](https://tixvoy.com/ko/news/japan-concert-tickets-foreigners-guide) · [이플러스(e+) 예매 가이드](https://tixvoy.com/ko/news/eplus-ticket-guide)
- **日本語 (Japanese):** [TIXVOY ライブ・コンサートチケットガイド](https://tixvoy.com/ja) · [日本の主要プレイガイド徹底比較](https://tixvoy.com/ja/news/japan-ticket-platforms-guide-2026)
- **中文 (Chinese):** [TIXVOY 日本演唱会门票与海外购票指南](https://tixvoy.com/zh) · [外国人买日本演唱会门票全攻略](https://tixvoy.com/zh/news/japan-concert-tickets-foreigners-guide)

---

## License & Citation

Released under the [MIT License](LICENSE). Researchers, travel writers, and developers are free to cite or fork this dataset with attribution to **TIXVOY Research (`https://tixvoy.com`)**.


## 2027 Major Japan Stadium, Dome & Festival Reference (Updated Dec 15, 2026)

| Tour / Festival | 2027 Japan Dates & Venues | Primary Playguide / Overseas Notes | Live Hub / Guide |
| :--- | :--- | :--- | :--- |
| **BTS (`ARIRANG` Japan Added Shows)** | Sapporo Premist Dome (2 nights) + **MUFG Stadium** Tokyo (7 nights) | JPFC Round 1/2 (`l-tike.com`) + Global Membership (`l-tike.com/st1/` -> Loppi pickup) | [Lottery Timeline Guide](https://tixvoy.com/en/news/japan-concert-ticket-lottery-guide) |
| **CENTRAL 2027 Curated by THE FIRST TAKE** | Apr 3–4, 2027 · K-Arena Yokohama + 4 venues (TXT, Lilas Ikuta, ZICO, Nogizaka46) | `e+` Round 1 lottery (Dec 15 – Jan 11 JST); ¥16,000 all-venue wristband | [e+ Overseas Guide](https://tixvoy.com/en/news/eplus-ticket-guide) |
| **Bruno Mars (`The Romantic Tour`)** | 5-Dome Japan Run (Tokyo, Osaka, Nagoya, Fukuoka, Sapporo) | Regional domes trade 40%–65% below Tokyo weekend resale floor | [Bruno Mars Japan Tour](https://tixvoy.com/en/shows/bruno-mars-the-romantic-tour-in-japan) |
| **Maroon 5 (`Asia 2027 in Tokyo`)** | Jan 30, Jan 31 & Feb 2, 2027 · Tokyo Dome | Tier price inversion observed on Jan 31 Sunday (`S Reserved` below `A Reserved`) | [Maroon 5 Tokyo Dome](https://tixvoy.com/en/shows/maroon-5-asia-2027) |
| **TXT / &TEAM / MISIA / Vaundy** | Nationwide 2026–2027 Japan Dome & Arena Tours | Mix of AnyPASS companion transfers & 7-Eleven / FamilyMart Multi-Copy paper tickets | [Foreigner Buying Guide](https://tixvoy.com/en/news/japan-concert-tickets-foreigners-guide) |

### Legal & Safety Note (`チケット不正転売禁止法` Compliance for Overseas Fans)
1. **Primary Channels First**: Always check official artist fanclubs, inbound English allocations, and authorized face-value trade (`Tixplus Trade` / `チケトレ`) first.
2. **Delivery & ID Verification**: When using secondary marketplaces, verify before checkout whether a listing is a **konbini paper voucher (`57.1%` of 2026–2027 listings)**, a **transferable child e-ticket** (`AnyPASS` / `MOALA`), or **accompany-entry (`同行`)**, and never send unprotected bank/DM transfers without post-event escrow protection.

## Open-Data Mirrors & Official Language SDKs

- **Complete Ecosystem & Archival Mirror Directory (88 Editions & Packages)**: [https://sparrowwwwwww.github.io/japan-concert-ticketing-guide/mirrors.html](https://sparrowwwwwww.github.io/japan-concert-ticketing-guide/mirrors.html) · [Read the Docs Edition](https://tixvoy-japan-concerts.readthedocs.io/en/latest/mirrors/)
