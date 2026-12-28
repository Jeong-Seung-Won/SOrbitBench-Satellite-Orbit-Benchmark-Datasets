# SOrbitBench

Official repository for **“SOrbitBench: A Large-Scale Multi-Regime Benchmark and Evaluation Pipeline for Satellite Orbit Prediction.”**

This repository provides a sample subset of SOrbitBench, a large-scale satellite orbit benchmark dataset constructed from Two-Line Element (TLE) data across seven orbital regimes, propagated using high-fidelity propagators such as Orekit or SDP4.

The full dataset is about 3.5 TB, so only a sample is published here. It holds 14 satellites, two chosen at random from each of the seven regimes, with every available segment of each one. After the paper is accepted, we plan to release the full dataset on Dataverse with access for research and education.

## Sample contents

| Regime | Satellites (NORAD ID) | Interpolated segments | Cleaned segments |
|---|---|---:|---:|
| LEO | COSMOS 1998 (19789), MIRATA (43015) | 11 | 6 |
| MEO | O3B FM11 (40349), O3B FM15 (43231) | 135 | 127 |
| NSO | COSMOS 1989 / ETALON 1 (19751), COSMOS 2374 / GLONASS (26566) | 317 | 293 |
| GEO | AT&T T-16 (44333), SIRIUS 2 / GE-1E (25049) | 302 | 302 |
| IGO | SDO (36395), SHIYAN 29 (65486) | 211 | 206 |
| EGO | CHINASAT 20 (28082), RADUGA 1-1 (20083) | 408 | 406 |
| HAO | IBEX (33401), OPS 3674 / VELA 4 (837) | 52 | 7 |

## Directory Structure

```
src/
├── Original/               # Raw TLE data collected from Space-Track
│   ├── _metadata/              # NORAD ID lists and satellite name mappings
│   │   ├── leo_payload_norads.txt
│   │   ├── non_leo_payload_norads.txt
│   │   └── norad_to_name.json
│   ├── LEO/                    # Low Earth Orbit satellites
│   ├── MEO/                    # Medium Earth Orbit satellites
│   ├── NSO/                    # Navigation Satellite Orbit satellites
│   ├── GEO/                    # Geostationary Earth Orbit satellites
│   ├── IGO/                    # Inclined Geosynchronous Orbit satellites
│   ├── EGO/                    # Extended Geostationary Orbit satellites
│   └── HAO/                    # High Altitude Orbit satellites
│
├── Interpolated/   # Orekit-propagated GCRF trajectories (1-min interval)
│   ├── LEO/
│   ├── MEO/
│   ├── NSO/
│   ├── GEO/
│   ├── IGO/
│   ├── EGO/
│   └── HAO/
│
└── Cleaned/        # Mission orbit extracted trajectories
    ├── LEO/
    ├── MEO/
    ├── NSO/
    ├── GEO/
    ├── IGO/
    ├── EGO/
    └── HAO/
```

## Data Format

Each trajectory file, `<satellite>_<NORAD ID>_part_<k>.npy`, contains a `(N, 6)` float64 NumPy array with the following columns:

| Index | Variable | Unit |
|-------|----------|------|
| 0 | x | km |
| 1 | y | km |
| 2 | z | km |
| 3 | vx | km/s |
| 4 | vy | km/s |
| 5 | vz | km/s |

Every segment outside LEO has a matching `_epochs_ms.npy` file with the `N` timestamps as `int64` Unix time in milliseconds. `src/Original/` holds one CSV per satellite with the raw TLE lines and the orbital elements parsed from them.

```python
import numpy as np

folder = "src/Cleaned/HAO/"
states = np.load(folder + "IBEX_33401_part_163.npy")                            # (4301, 6)
epochs = np.load(folder + "IBEX_33401_part_163_epochs_ms.npy").astype("datetime64[ms]")
position_km, velocity_km_s = states[:, :3], states[:, 3:]
```

The files take about 3 GB. To download one regime only:

```bash
git clone --filter=blob:none --sparse https://github.com/Jeong-Seung-Won/SOrbitBench-Satellite-Orbit-Benchmark-Datasets.git
cd SOrbitBench-Satellite-Orbit-Benchmark-Datasets
git sparse-checkout set src/Cleaned/LEO
```

## Orbital Regimes

| Regime | Description | Altitude Range |
|--------|-------------|----------------|
| LEO | Low Earth Orbit | 160 – 2,000 km |
| MEO | Medium Earth Orbit | 2,000 – 35,786 km |
| NSO | Navigation Satellite Orbit | 18,000 – 25,000 km |
| GEO | Geostationary Earth Orbit | ~35,786 km |
| IGO | Inclined Geosynchronous Orbit | ~35,786 km, i > 1° |
| EGO | Extended Geostationary Orbit | > 35,786 km |
| HAO | High Altitude Orbit | > 35,786 km |

## Additional TLE histories

`TLE/` holds the 250 TLE histories from our survey in IEEE Access. They are documented in the [survey repository](https://github.com/Jeong-Seung-Won/-IEEE-Access-Toward-Data-Driven-Satellite-Orbit-Prediction).

## License

The [MIT License](LICENSE) covers the original material in this repository. The TLE data come from [Space-Track.org](https://www.space-track.org) and remain subject to its user agreement. Cite Space-Track.org as the source when you use or share them.
