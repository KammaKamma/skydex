---
id: roman-1046-five-eclipsing-pairs
name: Five eclipsing star pairs in a Roman test field, three with an orbit from old ZTF data
short_description: Five stars dip by 3 to 34% in Roman images of 11-13 December; old ZTF data give three orbits.
claim: Five stars near RA 65, Dec +77.5 dim in Roman images of 11 to 13 December 2026 the way star pairs do that
  eclipse each other. Archived ZTF images give orbits of 0.80684, 6.6467 and 6.7642 days for three of them. The
  last one corrects the 12.42 days listed in Gaia DR4. A fourth repeats every 20.1 hours in the Roman data.
claim_type: candidate detection
status: candidate
kind: eclipsing-binary
uat:
- Eclipsing binary stars
moving: false
batch_count: 5
discoverer: KammaKamma (@KammaKamma)
discovered_date: '2026-12-31'
viewer: data-plot
coords:
  ra_deg: 64.931357
  dec_deg: 77.484441
  epoch_mjd: 61386.4313
identifiers:
- Gaia DR3 551628183408172544
- Gaia DR3 551576948741168128
- Gaia DR3 551627702371845376
- Gaia DR3 551651719827822080
- Gaia DR3 551608838875671296
summary_rows:
- label: EB1
  value: every 0.80684 days
  dim: Gaia G 15.8 · 24% deep · two eclipses seen by Roman
- label: EB2
  value: every 6.6467 days
  dim: G 17.3 · 13% deep
- label: EB3
  value: every 6.7642 days
  dim: G 18.3 · 34% deep · Gaia DR4 lists 12.42 days
- label: EB4
  value: orbit unknown
  dim: G 20.2 · 26% deep · one eclipse seen
- label: EB5
  value: every 20.1 hours
  dim: G 18.5 · 3 to 4% deep · red, spotted star
reproduce:
  command: python3 findings/code/roman-1046-five-eclipsing-pairs/check.py
  files:
  - path: findings/code/roman-1046-five-eclipsing-pairs/check.py
    label: Recomputes the dips and tests the orbits
  - path: findings/code/roman-1046-five-eclipsing-pairs/catalog.csv
    label: The five stars
  - path: findings/code/roman-1046-five-eclipsing-pairs/light_curves.csv
    label: Roman light curves
  - path: findings/code/roman-1046-five-eclipsing-pairs/ztf.csv
    label: ZTF brightness measurements of the five stars
  - path: findings/code/roman-1046-five-eclipsing-pairs/lead_folded.csv
    label: EB1 folded on its orbit
  data_inputs: Public Level 2 images of Roman WFI program 1046 (F158, F129) from MAST; ZTF light curves from IRSA;
    Gaia DR3 and DR4
credit:
  observed_by: NASA Nancy Grace Roman Space Telescope, WFI program 1046; Zwicky Transient Facility
  measured_by: KammaKamma, with the AI system Claude (Anthropic)
  found_by: KammaKamma, with the AI system Claude (Anthropic)
data:
  survey: Roman WFI program 1046, ZTF
  release: Public data as of 31 December 2026
  usage_rules: Public data via MAST and IRSA
known_check:
  date: '2027-01-01'
  sources:
  - Gaia DR4 source table, eclipsing binary table, classes, rotation and short-timescale tables
  - All Skydex text and data tables, by position (copy of 31 December 2026)
  result: None is on Skydex. Gaia DR4 already sorts EB1 under eclipsing stars but gives no orbit, and lists EB3
    as an eclipsing pair with a period of 12.42 days. It flags EB2 and EB4 only as variable, and lists EB5 as a
    spotted star without eclipses. SIMBAD, VizieR, the AAVSO variable star index (VSX) and the published ZTF lists
    of variable stars could not be reached and were not checked, so some of these may already be known.
reported_to: not yet
viewer_data:
  plot:
    made_from: {"file": "findings/code/roman-1046-five-eclipsing-pairs/lead_folded.csv", "x": "orbit_fraction", "y": ["flux"], "err": "error"}
    mode: "scatter"
    x_label: "Fraction of the orbit"
    y_label: "Brightness (normal = 1)"
    series:
      - label: "Brightness (normal = 1)"
        style: points
        points:
          [[-0.2434, 0.9993, 0.0006], [-0.2417, 1.0059, 0.0007], [-0.2405, 0.9987, 0.0006], [-0.2376, 0.9985, 0.0006], [-0.2361, 1.0056, 0.0007], [-0.229, 0.9985, 0.0006], [-0.2262, 0.998, 0.0006], [-0.2257, 1.0052, 0.0007],
           [-0.2231, 0.9984, 0.0006], [-0.2202, 1.0056, 0.0007], [-0.2146, 0.9971, 0.0006], [-0.2117, 0.9974, 0.0006], [-0.21, 1.0057, 0.0007], [-0.2087, 0.997, 0.0006], [-0.2045, 1.0051, 0.0007], [-0.2003, 0.9979, 0.0006],
           [-0.1974, 0.9973, 0.0006], [-0.1949, 1.0065, 0.0007], [-0.1945, 0.9958, 0.0006], [-0.1893, 1.0069, 0.0007], [-0.1859, 0.9971, 0.0006], [-0.1832, 0.9958, 0.0006], [-0.1802, 0.9952, 0.0006], [-0.1764, 1.0071, 0.0007],
           [-0.1717, 0.9956, 0.0006], [-0.1709, 1.0078, 0.0007], [-0.1689, 0.9954, 0.0006], [-0.166, 0.995, 0.0006], [-0.1594, 1.0071, 0.0007], [-0.1574, 0.995, 0.0006], [-0.1544, 0.9949, 0.0006], [-0.1539, 1.007, 0.0007],
           [-0.1515, 0.995, 0.0006], [-0.1429, 0.9938, 0.0006], [-0.1399, 0.9947, 0.0006], [-0.1392, 1.0075, 0.0007], [-0.1371, 0.9932, 0.0006], [-0.1337, 1.007, 0.0007], [-0.1286, 0.9932, 0.0006], [-0.1258, 0.9933, 0.0006],
           [-0.1236, 1.0085, 0.0007], [-0.1229, 0.9927, 0.0006], [-0.1181, 1.0082, 0.0007], [-0.1146, 0.9928, 0.0006], [-0.1117, 0.9922, 0.0006], [-0.1087, 0.9934, 0.0006], [-0.1077, 1.0083, 0.0007], [-0.1021, 1.0076, 0.0007],
           [-0.0999, 0.9917, 0.0006], [-0.0971, 0.992, 0.0006], [-0.0942, 0.9926, 0.0006], [-0.0877, 1.0075, 0.0007], [-0.0856, 0.9916, 0.0006], [-0.0827, 0.9916, 0.0006], [-0.0821, 1.0085, 0.0007], [-0.0798, 0.9919, 0.0006],
           [-0.0715, 1.0085, 0.0007], [-0.0713, 0.991, 0.0006], [-0.0685, 0.9913, 0.0006], [-0.0658, 1.0068, 0.0007], [-0.0656, 0.991, 0.0006], [-0.057, 0.9806, 0.0006], [-0.0558, 0.9968, 0.0007], [-0.0542, 0.9739, 0.0006],
           [-0.0513, 0.964, 0.0006], [-0.0503, 0.9767, 0.0007], [-0.0429, 0.9291, 0.0006], [-0.0406, 0.9311, 0.0007], [-0.0399, 0.9143, 0.0006], [-0.0369, 0.8979, 0.0006], [-0.035, 0.8984, 0.0007], [-0.0284, 0.8567, 0.0006],
           [-0.0255, 0.8409, 0.0006], [-0.0226, 0.826, 0.0006], [-0.0203, 0.8148, 0.0007], [-0.0148, 0.788, 0.0007], [-0.0141, 0.7884, 0.0006], [-0.0111, 0.7769, 0.0006], [-0.0083, 0.7677, 0.0006], [-0.0052, 0.7561, 0.0007],
           [0, 0.7572, 0.0006], [0.0003, 0.7492, 0.0007], [0.003, 0.7575, 0.0006], [0.0059, 0.76, 0.0006], [0.0101, 0.7639, 0.0007], [0.0142, 0.7806, 0.0006], [0.0156, 0.783, 0.0007], [0.0171, 0.7911, 0.0006],
           [0.02, 0.8012, 0.0006], [0.0249, 0.8272, 0.0007], [0.0286, 0.8428, 0.0006], [0.0303, 0.8566, 0.0007], [0.0314, 0.8588, 0.0006], [0.0343, 0.8752, 0.0006], [0.0416, 0.9239, 0.0007], [0.0427, 0.917, 0.0006],
           [0.0456, 0.9301, 0.0006], [0.0473, 0.9524, 0.0007], [0.0484, 0.9425, 0.0006], [0.0571, 0.9762, 0.0006], [0.0601, 0.9836, 0.0006], [0.063, 0.9877, 0.0006], [0.0632, 1.0078, 0.0007], [0.0688, 1.0081, 0.0007],
           [0.0717, 0.9897, 0.0006], [0.0746, 0.9897, 0.0006], [0.0775, 0.9885, 0.0006], [0.0818, 1.0083, 0.0007], [0.0861, 0.9895, 0.0006], [0.0872, 1.0075, 0.0007], [0.0892, 0.9892, 0.0006], [0.0922, 0.9888, 0.0006],
           [0.0976, 1.0069, 0.0007], [0.1006, 0.9905, 0.0006], [0.1031, 1.0074, 0.0007], [0.1035, 0.9903, 0.0006], [0.1063, 0.9897, 0.0006], [0.1122, 1.0002, 0.0006], [0.1149, 0.9907, 0.0006], [0.1176, 1.0002, 0.0006],
           [0.1179, 0.9908, 0.0006], [0.1207, 0.9903, 0.0006], [0.1264, 0.9988, 0.0006], [0.1292, 0.9909, 0.0006], [0.1319, 0.9999, 0.0006], [0.1322, 0.9914, 0.0006], [0.1351, 0.9904, 0.0006], [0.1405, 0.9995, 0.0006],
           [0.1461, 1.0002, 0.0006], [0.1549, 0.9988, 0.0006], [0.1604, 0.9991, 0.0006], [0.1691, 0.9987, 0.0006], [0.1747, 0.9984, 0.0006], [0.1837, 0.9982, 0.0006], [0.1892, 0.9976, 0.0006], [0.1977, 0.9979, 0.0006],
           [0.2032, 0.9987, 0.0006], [0.2122, 0.9975, 0.0006], [0.2177, 0.9976, 0.0006], [0.2263, 0.9976, 0.0006], [0.2317, 0.997, 0.0006], [0.2406, 0.9968, 0.0006], [0.2408, 0.9944, 0.0007], [0.2437, 0.9943, 0.0007],
           [0.2461, 0.9967, 0.0006], [0.2467, 0.9949, 0.0007], [0.2549, 0.9953, 0.0007], [0.2579, 0.9956, 0.0007], [0.2608, 0.9954, 0.0007], [0.2691, 0.9952, 0.0007], [0.2721, 0.9958, 0.0007], [0.275, 0.9965, 0.0007],
           [0.2835, 0.9975, 0.0007], [0.2864, 0.9972, 0.0007], [0.2893, 0.9971, 0.0007], [0.298, 0.9972, 0.0007], [0.301, 0.9984, 0.0007], [0.304, 0.9984, 0.0007], [0.3125, 0.9984, 0.0007], [0.3153, 0.9984, 0.0007],
           [0.3182, 0.9994, 0.0007], [0.3265, 0.9995, 0.0007], [0.3295, 0.9998, 0.0007], [0.3325, 1.0001, 0.0007], [0.3409, 0.9994, 0.0007], [0.3439, 1.001, 0.0007], [0.3468, 0.9997, 0.0007], [0.3552, 1.0013, 0.0007],
           [0.3582, 1.0007, 0.0007], [0.3611, 1.0006, 0.0007], [0.4153, 0.984, 0.0007], [0.4157, 1.0125, 0.0006], [0.4187, 1.0129, 0.0006], [0.4209, 0.9853, 0.0007], [0.4216, 1.0128, 0.0006], [0.4298, 1.0126, 0.0006],
           [0.4329, 1.0126, 0.0006], [0.4349, 0.9858, 0.0007], [0.4358, 1.0123, 0.0006], [0.4405, 0.9865, 0.0007], [0.4443, 1.012, 0.0006], [0.4473, 1.0115, 0.0006], [0.4502, 0.9877, 0.0007], [0.4503, 1.0112, 0.0006],
           [0.4559, 0.9874, 0.0007], [0.4585, 1.011, 0.0006], [0.4615, 1.0111, 0.0006], [0.4644, 1.0106, 0.0006], [0.466, 0.9875, 0.0007], [0.4716, 0.9873, 0.0007], [0.4727, 1.0101, 0.0006], [0.4758, 1.0106, 0.0006],
           [0.4787, 1.0105, 0.0006], [0.4812, 0.989, 0.0007], [0.4868, 0.9892, 0.0007], [0.4869, 1.0098, 0.0006], [0.49, 1.0104, 0.0006], [0.4929, 1.01, 0.0006], [0.4963, 0.9905, 0.0007], [0.5013, 1.0102, 0.0006],
           [0.5017, 0.99, 0.0007], [0.5042, 1.0096, 0.0006], [0.5071, 1.0095, 0.0006], [0.5114, 0.9907, 0.0007], [0.5155, 1.0085, 0.0006], [0.5169, 0.9901, 0.0007], [0.5185, 1.0092, 0.0006], [0.5213, 1.0083, 0.0006],
           [0.5264, 0.9922, 0.0007], [0.5297, 1.0086, 0.0006], [0.5319, 0.9912, 0.0007], [0.5326, 1.0082, 0.0006], [0.5355, 1.0084, 0.0006], [0.5418, 0.993, 0.0007], [0.5437, 1.0068, 0.0006], [0.5467, 1.0084, 0.0006],
           [0.5473, 0.9935, 0.0007], [0.5496, 1.0079, 0.0006], [0.5565, 0.9931, 0.0007], [0.5579, 1.0073, 0.0006], [0.561, 1.0073, 0.0006], [0.5621, 0.9933, 0.0007], [0.5641, 1.0065, 0.0006], [0.5718, 0.9948, 0.0007],
           [0.5723, 1.0064, 0.0006], [0.5752, 1.0078, 0.0006], [0.5773, 0.9947, 0.0007], [0.5782, 1.0073, 0.0006], [0.5861, 0.9948, 0.0007], [0.5865, 1.0069, 0.0006], [0.5894, 1.0069, 0.0006], [0.5915, 0.9952, 0.0007],
           [0.5921, 1.0058, 0.0006], [0.6005, 1.0059, 0.0006], [0.6008, 0.9966, 0.0007], [0.6033, 1.0067, 0.0006], [0.6062, 1.0062, 0.0006], [0.6064, 0.9962, 0.0007], [0.6147, 1.0051, 0.0006], [0.616, 0.9979, 0.0007],
           [0.6177, 1.0055, 0.0006], [0.6205, 1.0049, 0.0006], [0.6215, 0.9982, 0.0007], [0.6289, 1.0052, 0.0006], [0.6318, 0.9987, 0.0007], [0.6319, 1.0045, 0.0006], [0.6348, 1.004, 0.0006], [0.6373, 0.9987, 0.0007],
           [0.643, 1.005, 0.0006], [0.6458, 1.0049, 0.0006], [0.6461, 1.0003, 0.0007], [0.6487, 1.004, 0.0006], [0.6515, 0.9992, 0.0007], [0.657, 1.0036, 0.0006], [0.66, 1.0042, 0.0006], [0.6622, 1.0003, 0.0007],
           [0.6629, 1.0039, 0.0006], [0.6678, 1.0002, 0.0007], [0.6715, 1.0032, 0.0006], [0.6744, 1.0032, 0.0006], [0.6772, 1.0029, 0.0006], [0.6793, 1.0012, 0.0007], [0.6847, 1.0019, 0.0007], [0.6854, 1.0022, 0.0006],
           [0.6883, 1.0025, 0.0006], [0.6911, 1.003, 0.0006], [0.6941, 1.0124, 0.0007], [0.6993, 1.0014, 0.0006], [0.6996, 1.0091, 0.0007], [0.7024, 1.0026, 0.0006], [0.7053, 1.0006, 0.0006], [0.7101, 1.0073, 0.0007],
           [0.7136, 1.0008, 0.0006], [0.7157, 1.0055, 0.0007], [0.7165, 1.0012, 0.0006], [0.7195, 1, 0.0006], [0.7278, 0.9996, 0.0006], [0.7308, 1.0015, 0.0006], [0.7314, 1.0047, 0.0007], [0.7339, 0.9997, 0.0006],
           [0.7411, 1.0056, 0.0007], [0.7421, 0.9994, 0.0006], [0.7452, 0.9983, 0.0006], [0.7467, 1.0042, 0.0007], [0.7481, 0.9994, 0.0006]]
---

## Plain-language summary

Many stars come in pairs. If we see the orbit from the side, the two stars take turns blocking each other's light. Roman stared at one field for a day and a half and caught five stars doing this. For three of them, seven years of older images from the ground show how often it happens.

## Introduction

From 11 to 13 December 2026, Roman took about 300 test images of 134 seconds each of a field near RA 65.5, Dec +77.3 (program 1046, filters F158 and F129). They span 35 hours with gaps. The images are deliberately out of focus, so stars look like rings about 75 pixels wide and the normal source catalogues cannot be used.

## Methods

I measured about 4,800 Gaia stars in this field by fitting the ring shape, which was learned from bright stars in the same images. Changes common to all stars on a detector were removed. I then searched each light curve for dips, and ran the same search on upside-down light curves to see how many false dips to expect. The five stars here are far above that level.

One Roman eclipse gives the shape and the exact time, but not the orbit. For that I used ZTF images from 2018 to 2025: with shape, depth and time fixed by Roman, I tried every orbit between about 8 hours and 12 days and asked which one makes the ZTF points dim at the right moments.

## Results

| Star | Depth | Orbit | ZTF significance | ZTF points in eclipse |
|---|---|---|---|---|
| EB1 | 24% | 0.80684 d | 46 | 46 |
| EB2 | 13% | 6.6466 d | 28 | 30 |
| EB3 | 34% | 6.7643 d | 18 | 10 |
| EB4 | 26% | unknown | | |
| EB5 | 3 to 4% | 20.1 h | not seen in ZTF | |

The chart shows EB1. Its two Roman eclipses are 19.4 hours apart, which agrees with the ZTF orbit.

For EB3, the 12.42-day period in Gaia DR4 reaches a significance of only 5 in the same test, against 18 for 6.764 days.

EB5 is a red star of about 3,700 K. It shows two different eclipses in turn, and its brightness also swings by about 8% in step with the orbit, most likely because of large star spots.

## Discussion

EB3 rests on ten ZTF points. Half its period, 3.382 days, is less likely because the eclipses would then have to be half as deep on average in ZTF, but it is not excluded if a second, shallower eclipse exists. The EB5 period rests on two orbits seen by Roman alone. EB4 needs more data.

There are no spectra, so the masses are unknown. The Roman times are not corrected to the Sun's centre, a shift of a few minutes that does not change the periods.

## Corrections

None so far.
