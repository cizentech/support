# Deserializer

**Deserializer (DES) and camera input boards for the MIG frame grabbers.** Select the input board to match the camera interface and grabber model. GMSL / FPD-Link DES boards recover the camera-side serializer (SER) signal as MIPI CSI-2; other input boards are shown separately below.

## Board Gallery

Board photographs and 360° views are provided for visual identification. Confirm the board revision, camera interface and connector configuration when ordering or configuring a grabber.

<div class="product-grid">
  <article class="product-card"><div class="product-media"><img src="media/des-s2-ti954-max9296.png" alt="MIG-S2 TI954 / MAX9296 V2.1 board, component side" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2 · TI954 / MAX9296</strong><p>V2.1 · 82 × 70 mm</p><span>GMSL / FPD-Link input board</span><p><a href="models/des-s2-ti954-max9296.html" target="_blank" rel="noopener">Open 360° board view ↗</a></p></div></article>
  <article class="product-card"><div class="product-media"><img src="media/des-s2-ti954-utp.png" alt="MIG-S2 TI954 UTP V1.0 board, component side" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2 · TI954 UTP</strong><p>V1.0 · 82 × 72 mm</p><span>FPD-Link input board</span><p><a href="models/des-s2-ti954-utp.html" target="_blank" rel="noopener">Open 360° board view ↗</a></p></div></article>
  <article class="product-card"><div class="product-media"><img src="media/des-s6-max9296.png" alt="MIG-S6 MAX9296 V1.1 board, component side" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S6 · MAX9296</strong><p>V1.1 · 109 × 92 mm</p><span>GMSL input board</span><p><a href="models/des-s6-max9296.html" target="_blank" rel="noopener">Open 360° board view ↗</a></p></div></article>
  <article class="product-card"><div class="product-media"><img src="media/des-s2-va7044.png" alt="MIG-S2 VA7044 V1.1 board, component side" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2 · VA7044</strong><p>V1.1 · 85 × 72 mm</p><span>A-PHY input board</span><p><a href="models/des-s2-va7044.html" target="_blank" rel="noopener">Open 360° board view ↗</a></p></div></article>
</div>

### Related Input Board — TP2860

The TP2860 board is listed separately from the SerDes boards to help identify the required camera input configuration.

<div class="product-grid">
  <article class="product-card"><div class="product-media"><img src="media/des-s2-tp2860.png" alt="MIG-S2 TP2860 V1.1 BNC input board, component side" loading="lazy"></div><div class="product-info"><strong class="product-name">MIG-S2 · TP2860</strong><p>V1.1 · 82 × 72 mm</p><span>BNC input board</span><p><a href="models/des-s2-tp2860.html" target="_blank" rel="noopener">Open 360° board view ↗</a></p></div></article>
</div>

In the viewer, drag to rotate, use the wheel to zoom, and select a preset for the front, back or connector side. The models are based on board photographs; some component shapes and positions are approximate. Use confirmed mechanical drawings for enclosure or mounting design.

## What is GMSL?

**GMSL (Gigabit Multimedia Serial Link)** is an automotive SerDes (Serializer/Deserializer) technology. A camera-side **serializer (SER)** serializes video, control, and power into one signal carried over a **single coax or STP cable**, and a grabber-side **deserializer (DES)** recovers it back into MIPI-CSI-2 video.

Its control channel is bidirectional, so sensor, SER, and DES registers are configured over I2C on the same cable, and PoC (Power over Coax) even feeds power to the camera. A single cable reaches roughly 15 m, making it well suited to vehicle harnesses.

Link speeds by generation are **GMSL1 (up to ~3.12 Gbps)**, **GMSL2 (up to ~6 Gbps)**, and **GMSL3 (up to ~12 Gbps)**, with newer DES parts offering backward-compatible modes. TI's **FPD-Link III / IV** is the equivalent alternative SerDes family.

## Deserializers We Provide

-   **MAX9296A** — ADI (Maxim) GMSL2/GMSL1 dual-link deserializer. Confirm the fitted DES board for your grabber configuration.
-   **MAX96724** — ADI (Maxim) GMSL2/GMSL1 quad-link deserializer supporting up to 4-channel camera input.
-   **DS90UB954** — TI FPD-Link III deserializer supporting up to 2-channel camera input.
-   **DS90UB9702** — TI FPD-Link IV deserializer with backward-compatible FPD-Link III mode.
-   **VA7044** — A-PHY input option shown in the board gallery. Contact us with the camera and grabber model to confirm the required configuration.

## Verified Combinations

| Maker | DES        | SER       | Type         |
|-------|------------|-----------|--------------|
| ADI   | MAX9296A   | MAX96717  | GMSL2        |
| ADI   | MAX9296A   | MAX9295D  | GMSL2        |
| ADI   | MAX9296A   | MAX96789F | GMSL2        |
| ADI   | MAX9296A   | MAX96717F | GMSL1        |
| ADI   | MAX9296A   | MAX9283   | GMSL1        |
| ADI   | MAX96724   | MAX96717  | GMSL2        |
| ADI   | MAX96724   | MAX96789F | GMSL2        |
| TI    | DS90UB954  | DS90UB953 | FPD-Link III |
| TI    | DS90UB9702 | DS90UB971 | FPD-Link IV  |

> The table lists combinations CIZEN TECH has verified in-house; many additional SER/DES combinations are also supported. Contact us for your specific camera / SerDes pairing.

## Selecting the Deserializer

Use the Grabber terminal to select which onboard deserializer is active:

-   `DES_INDEX_SEL 1` // select ADI (Maxim) deserializer
-   `DES_INDEX_SEL TI` // select TI deserializer

## Resources

-   [VA7044 / VA7000 family overview](https://www.valens.com/product-va7000/) — manufacturer reference for the A-PHY deserializer.
-   [Ask about a combination](mailto:contact@cizentech.com) — contact@cizentech.com
