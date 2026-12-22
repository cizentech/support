# Frame Grabber

**MIG Series Frame Grabber — MIG-S2 / MIG-S2 Pro / MIG-S3 / MIG-S6**

A compact, highly compatible MIPI-interface image capture card for automotive camera module systems. It supports GMSL / FPD-Link / Clockless Link / MIPI and is designed for AI/ADAS algorithm development after camera activation and for in-line camera image-quality testing.

[Download MIG Series Catalog](https://cizentech-my.sharepoint.com/:b:/r/personal/mason_cizentech_com/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fmason%5Fcizentech%5Fcom%2FDocuments%2F%EC%99%B8%EB%B6%80%EA%B3%B5%EC%9C%A0%2F%28CIZENTECH%29%20MIG%20Series%20Frame%20Grabber%2D20261218%2DENG%2DRev2%281%29%2Epdf&parent=%2Fpersonal%2Fmason%5Fcizentech%5Fcom%2FDocuments%2F%EC%99%B8%EB%B6%80%EA%B3%B5%EC%9C%A0&share=cQrv0lT5nynZSKoHhKu8bsrJEgUDNhmAAQYdoFKqU5Vg6acYUw)

>   Pairs with the [CameraMaster](CameraMaster.md) software for module bring-up, configuration, and live capture.

## 1. Overview

<div class="product-grid">
  <article class="product-card"><div class="product-media"><img src="img/MIG-S2.png" alt="MIG-S2 frame grabber" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2</strong><p>USB 3.0 · 5 Gbps</p><span>Compact MIPI capture</span></div></article>
  <article class="product-card"><div class="product-media"><img src="img/MIG-S2Pro.png" alt="MIG-S2 Pro frame grabber" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2 Pro</strong><p>USB 3.0 · HDMI output</p><span>Capture and display</span></div></article>
  <article class="product-card"><div class="product-media"><img src="img/MIG-S3.png" alt="MIG-S3 frame grabber" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S3</strong><p>USB 3.2 Gen 2 · 10 Gbps</p><span>Compact Type-C interface</span></div></article>
  <article class="product-card"><div class="product-media"><img src="img/MIG-S6.png" alt="MIG-S6 frame grabber" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S6</strong><p>Thunderbolt 3 · 40 Gbps</p><span>Four camera connections</span></div></article>
</div>

The MIG-S2 / MIG-S2 Pro is a compact, highly compatible, and reliable MIPI-interface image capture card designed for automotive camera module systems. With a streamlined design and ease of use, it supports image acquisition for most modules on the market. Its scalability and stable testing environment make it ideal for AI/ADAS algorithm development post-camera activation and for in-line camera image-quality testing.

-   **Activation Experience** — 500+ modules
-   **Broad System Compatibility** — Windows and Linux, plus [macOS SDK support for MIG-S2 and MIG-S3](macOS.md) on Apple silicon (macOS 13 or later)
-   **High-Speed Data Transfer** — USB 3.2 Gen 1 (5 Gbps), USB 3.2 Gen 2 (10 Gbps), Thunderbolt 3 (40 Gbps)
-   **Wide Power Range** — 1–20 V module power supply
-   **Deserializer Compatibility** — Supports GMSL / A-PHY / FPD-Link deserializer boards
-   **HDMI Display** — MIG-S2 Pro: 2K@60p , MIG-S3: 4K@30p

## 2. Key Features

| \# | Feature                     | Description                                                                                                            |
|----|-----------------------------|------------------------------------------------------------------------------------------------------------------------|
| 01 | **Interface**               | For Windows 10 or higher. I2C camera control, link configuration, and sensor power sequencing.                         |
| 02 | **Ser/Des Support**         | Supports deserializers from many major global manufacturers.                                                           |
| 03 | **CameraMaster™ Software**  | Dedicated image-testing program providing operation and control for various cameras.                                   |
| 04 | **Compact Size**            | MIG-S2 offers a compact size with powerful performance, and basically includes a dual FAKRA deserializer (Maxim & TI). |
| 05 | **Development Environment** | Various SDKs to meet diverse developer needs — SDK for C/C++ and SDK for Python.                                       |

## 3. Models

### MIG-S2

-   MIPI interface
-   USB 3.0 interface
-   Maximum transfer speed: 5 Gbps
-   [macOS SDK](macOS.md) for Apple silicon (macOS 13 or later)
-   Supports GMSL, FPD-Link and other SerDes interfaces
-   MAX9296A deserializer board included, FPD-Link III selectable

### MIG-S2 Pro

-   MIPI interface
-   USB 3.0 interface
-   Supports GMSL, FPD-Link and other SerDes interfaces
-   MAX9296A deserializer board included, FPD-Link III selectable
-   Supports HDMI video output: 2K@60p

### MIG-S3

-   MIPI interface
-   USB 3.2 Gen 2 Type-C interface
-   Maximum transfer speed: 10 Gbps
-   Supports HDMI video output: 4K@30p
-   [macOS SDK](macOS.md) for Apple silicon (macOS 13 or later)
-   Supports GMSL, FPD-Link and other SerDes interfaces
-   Compact design: 107 × 86 × 49 mm

### MIG-S6

-   MIPI interface
-   Thunderbolt 3 interface
-   Maximum transfer speed: 40 Gbps
-   Supports GMSL, FPD-Link and other SerDes interfaces
-   MAX9296A deserializer board included, FPD-Link III selectable

## 4. Specifications

| Item                       | MIG-S2                                                 | MIG-S2 Pro                                             | MIG-S3                                                 | MIG-S6                                                  |
|----------------------------|--------------------------------------------------------|--------------------------------------------------------|--------------------------------------------------------|---------------------------------------------------------|
| **Model Name**             | MIG-S2                                                 | MIG-S2 Pro                                             | MIG-S3                                                 | MIG-S6                                                  |
| **Dimension**              | 134 × 92 × 50 (mm)                                     | 134 × 92 × 50 (mm)                                     | 107 × 86 × 49 (mm)                                     | 165 × 114 × 60 (mm)                                     |
| **MIPI Interface**         | MIPI-CSI-2, 1/2/4-lane D-PHY rated at 2.5 Gbps/lane    | MIPI-CSI-2, 1/2/4-lane D-PHY rated at 2.5 Gbps/lane    | MIPI-CSI-2, 1/2/4-lane D-PHY rated at 2.5 Gbps/lane    | MIPI-CSI-2, 1/2/4-lane D-PHY rated at 2.5 Gbps/lane     |
| **Supported Video Format** | 8-bit to 16-bit RAW, YUV422, RGB888                    | 8-bit to 16-bit RAW, YUV422, RGB888                    | 8-bit to 16-bit RAW, YUV422, RGB888                    | 8-bit to 16-bit RAW, YUV422, RGB888                     |
| **DPS**                    | 2CH, 1–20 V forcing voltage, 0–2 A current measurement | 2CH, 1–20 V forcing voltage, 0–2 A current measurement | 2CH, 1–20 V forcing voltage, 0–2 A current measurement | 4CH, 1–20 V forcing voltage, 0–2 A current measurement  |
| **Supported Ser/Des**      | GMSL1, GMSL2/1, GMSL3/2, FPD-Link III                  | GMSL1, GMSL2/1, GMSL3/2, FPD-Link III                  | GMSL1, GMSL2/1, GMSL3/2, FPD-Link III / IV             | GMSL1, GMSL2/1, GMSL3/2, FPD-Link III                   |
| **Input Interface**        | 2× FAKRA connection                                    | 2× FAKRA connection                                    | FAKRA Z connector                                      | 4× FAKRA connection                                     |
| **Output Interface**       | USB 3.0 Type-B connector (max. transfer speed 5 Gbps)  | USB 3.0 Type-B connector; HDMI video output 2K@60p | USB 3.2 Gen 2 Type-C connector (max. 10 Gbps); HDMI video output 4K@30p | Thunderbolt 3, C-Type (max. 40 Gbps, effective 22 Gbps) |
| **Power In**               | 12 V / 5 A DC adaptor                                  | 12 V / 5 A DC adaptor                                  | 12 V / 5 A DC adaptor                                  | 12 V / 5 A DC adaptor                                   |

>   *All specifications are typical values and subject to change without notice.*

## 5. Development Environment

The MIG series provides various SDKs to meet diverse developer needs:

-   SDK for C/C++
-   SDK for Python

See the [MIG Grabber SDK](MIG_Grabber_SDK.md) page for API usage.

***

**CIZEN TECH Co., Ltd.**

624, 6F, 118 LS-ro 116beon-gil, Dongan-gu, Anyang-si, Gyeonggi-do, Republic of Korea

contact@cizentech.com

https://www.cizentech.com/
