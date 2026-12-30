# Smart Greenhouse for Phage Research

> Planning stage: this is documentation and a concept illustration, not a finished design, firmware, CAD, or measured results. The documents and illustration were prepared with AI assistance.

## Goal and why

I’m Allan, a first-year electrical and computer engineering student. My college phage discovery program searches soil samples for bacteriophages. I want to build a benchtop greenhouse monitor to explore how soil conditions relate to phage recovery, while learning electronics. A sensor cannot detect phages: the lab’s approved assay determines recovery separately. A pilot can suggest questions, not prove a cause.

## Planned system

```text
Soil moisture sensor + soil temperature probe at consistent depth --+
Air temperature/humidity sensor + light sensor ---------------------+--> ESP32 Feather V2
                                                                           |
                                                              Planned interface and sample log
Soil sample --> lab pH method --> pH record
Soil sample --> approved lab phage assay --> recovery result
Optional later: ESP32 --> relay + separate low-voltage supply --> pump
```

Moisture readings are relative until calibrated in the actual soil; keep raw values. Check soil pH using the lab method. If a pH probe is added, validate its spot readings against that method rather than claiming continuous validated pH. Check electrical limits and pump protection before wiring.

## Parts and estimated prices

The original seven-item core totals **$66.00**. A dedicated soil-temperature probe adds **$9.95**, making monitoring **$75.95**. The full optional staged list is **$226.64**, before tax and shipping; the earlier $216.69 list omitted the probe. Prices need reconfirming; the listed probe was out of stock when checked November 28, 2026. Enclosures, vessels, lab supplies, tax and shipping are not included.

| Part | Qty | Estimate | Phase |
|---|---:|---:|---|
| ESP32 Feather V2 with headers | 1 | $20.95 | Monitoring |
| USB-A to USB-C cable | 1 | $2.95 | Monitoring |
| Breadboard and jumper kit | 1 | $9.95 | Monitoring |
| 300 mm STEMMA QT/Qwiic cable | 3 | $3.75 | Monitoring |
| Capacitive soil moisture sensor | 1 | $9.95 | Monitoring |
| SHT31-D air temperature and humidity | 1 | $13.95 | Monitoring |
| BH1750 light sensor | 1 | $4.50 | Monitoring |
| Waterproof DS18B20 soil temperature probe | 1 | $9.95 | Monitoring addition |
| 10k ohm resistor pack | 1 | $0.75 | Optional pH |
| Gravity spear-tip pH kit SEN0249 | 1 | $99.00 | Optional pH |
| pH calibration buffers | 1 | $7.59 | Optional pH |
| STEMMA non-latching relay | 1 | $6.95 | Optional irrigation |
| Relay cable | 1 | $1.25 | Optional irrigation |
| 5.25V pump supply | 1 | $8.25 | Optional irrigation |
| Micro-USB breakout | 1 | $1.95 | Optional irrigation |
| 5–6V peristaltic pump | 1 | $24.95 | Optional irrigation |

See [BOM.csv](BOM.csv) for suppliers, product links and notes. The pH buffer price is a historical estimate, not a verified quote.

## First test — proposed

With lab and mentor approval, compare soil held near **pH 6.0** with soil experiencing **pH 5.5–6.5** fluctuations. Agree on a feasible way to establish and verify those conditions first; the proposed monitor does not itself control pH. Use replicated, labeled samples, keep the soil source and assay as consistent as feasible, and record moisture, temperature, pH method, timing and deviations. Compare recovery through the approved lab workflow and report uncertainty. A separate later comparison may consider soil with and without mushroom compost; neither test has been run.

## Planned build timeline

1. Confirm scope, lab protocol, parts availability and Forge eligibility.
2. Assemble the monitoring core and dedicated soil probe; check sensors and power on the bench.
3. Calibrate moisture, check soil temperature against a reference, and document lab pH checks.
4. Design an original enclosure, wiring, local interface and sample-aware log; document work and limitations.
5. Obtain mentor approval, run the agreed exploratory pilot, and share permissible results.

These are milestones, not completed work or committed dates. Forge funding is not guaranteed.

[Devlog 01](docs/devlog-01.md) · [Concept illustration](cover.png), not a photo of a completed build.

## License

Licensed under the Apache License, Version 2.0 (see [LICENSE](LICENSE)).

