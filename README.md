> ## 📦 ARCHIVED — 통합되었습니다 / Consolidated
>
> **이 Showcase 레포는 [`JuneBay/JuneBay`](https://github.com/JuneBay) 메인 포트폴리오로 통합되었습니다.**
> This Showcase repo has been consolidated into the [`JuneBay/JuneBay`](https://github.com/JuneBay) main portfolio.
>
> 👉 **케이스 스터디 / Case study**: [projects/farm-studio.md](https://github.com/JuneBay/JuneBay/blob/main/projects/farm-studio.md)
> 👉 **외주 문의 / Project inquiries**: [Upwork](https://www.upwork.com/freelancers/~01b49808a51af3b53c) · [Fiverr](https://www.fiverr.com/sellers/junebay) · [크몽](https://kmong.com/@JuneBay) · [위시켓](https://www.wishket.com/partners/p/somster/)
>
> *(이 레포는 history 보존을 위해 archive 처리되었습니다 / Archived for history preservation.)*

---

# FarmStudio — Architecture Showcase

**Remote IoT Monitoring System | SMTP-as-Backend**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-junebay-blue?style=flat&logo=linkedin)](https://linkedin.com/in/junebay)

---

## Overview

Serverless IoT data collection system for remote farm monitoring. Collects sensor and image data from a farm 100km+ away with 3 ESP32 sensor units (farm and indoor) and 2 camera units, using email (SMTP/IMAP) as the data transport layer — no dedicated server infrastructure.

It logged about 4,900 temperature/humidity and 4,400 water-temperature readings on our own farm from **October 2024 to November 2025**, with gaps.

### At a Glance

| Item | Detail |
|------|--------|
| **Devices** | 3 ESP32 sensor units, 2 camera units |
| **Distance** | 100km+ remote |
| **Transport** | SMTP/IMAP (email-based pipeline) |
| **Server Cost** | $0/month |
| **Records** | Oct 2024 – Nov 2025, with gaps (longest 26 days) |
| **Data Reliability** | High delivery reliability |

---

## Architecture

```
┌──────────────┐     SMTP      ┌──────────────┐
│  Sensor 1    │──────────────▶│              │
│  Sensor 2    │──────────────▶│   Gmail      │
│  Sensor 3    │──────────────▶│   (SMTP)     │
│  Camera 1    │──────────────▶│              │
│  Camera 2    │──────────────▶│              │
└──────────────┘               └──────┬───────┘
                                      │ IMAP
                               ┌──────▼───────┐
                               │  Data Parser │
                               │  (Python)    │
                               │  - Regex     │
                               │  - Normalize │
                               │  - Interpolate│
                               └──────┬───────┘
                                      │
                               ┌──────▼───────┐
                               │  Dashboard   │
                               │  (Streamlit) │
                               └──────────────┘
```

**Why email?**
- ESP32 can send SMTP natively — no custom protocol needed
- Gmail provides free, reliable store-and-forward
- Works in unstable rural networks where HTTP connections drop
- Zero server costs, zero maintenance

---

## Key Technical Decisions

### SMTP-as-Backend
- Email as asynchronous, resilient data transport
- Store-and-forward: data survives network outages automatically
- No server to maintain, no database to manage
- Result: no separate collection server to pay for

### Self-Healing Data Pipeline
- Regex normalization handles inconsistent sensor output formats
- Time-series interpolation fills gaps from missed transmissions
- Multi-format sensor data standardized into unified schema

### OTA Firmware Updates
- Remote firmware deployment to devices 100km+ away
- Zero-touch maintenance — no physical site visits required

### Network Resilience
- High data-delivery reliability in unstable rural environments
- Automatic retry built into SMTP protocol
- No dependency on stable HTTP connections

---

## Tech Stack

- **ESP32** — sensor data collection, SMTP transmission
- **Python** — data parsing, normalization, interpolation
- **Streamlit** — monitoring dashboard
- **SMTP/IMAP** — data transport layer (Gmail)
- **Flask** — lightweight API endpoints

---

## Related

- **Profile**: [github.com/JuneBay](https://github.com/JuneBay)
- **LinkedIn**: [linkedin.com/in/junebay](https://linkedin.com/in/junebay)

- **Web**: [work.macrobay.kr](https://work.macrobay.kr)
