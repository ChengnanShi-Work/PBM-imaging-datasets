# Multiscale Imaging Datasets of Porous Building Materials

[![License](https://img.shields.io/badge/License-see%20LICENSE-blue.svg)](LICENSE)
[![Paper: CBM 2025](https://img.shields.io/badge/Paper-Constr.%20Build.%20Mater.%202025-informational)](https://doi.org/10.1016/j.conbuildmat.2025.140181)
[![Paper: NDT&E 2026](https://img.shields.io/badge/Paper-NDT%26E%20International%202026-informational)](https://doi.org/10.1016/j.ndteint.2026.103709)

Representative 2D slices from 3D images of **ceramic brick** and **calcium silicate insulation**. The images were acquired by **X-ray computed tomography (XCT)**, **X-ray microscopy (XRM)** and **focused ion beam–scanning electron microscopy (FIB-SEM)** during doctoral research at KU Leuven, and together they cover pore structures from millimetres down to about 10 nm.

![Representative slices of ceramic brick and calcium silicate insulation across imaging scales](docs/overview.png)

## Dataset overview

### Ceramic brick

| Method | Instrument / site | Voxel size | Specimens |
| --- | --- | --- | --- |
| XCT | TESCAN UniTOM HR, KU Leuven | 4.8, 2.4, 1.2, 0.6, 0.3 µm | 18 folders: 6 specimen-size / voxel-size combinations × 3 specimens |
| XRM | ZEISS Xradia Versa, University of Manchester | 315 nm, 158 nm | 2 |
| XRM | ZEISS Xradia Ultra (LFOV / HRES), Aachen and Manchester | see acquisition settings | 6 |
| FIB-SEM | — | — | 3 |

XCT folders are named `CB_<specimen size>_<voxel size>_<specimen>`. For example, `CB_1.5mm_0.3um_1` is a 1.5 mm specimen scanned at a 0.3 µm voxel size (specimen 1).

📁 [`ceramic-brick/`](ceramic-brick/)

### Calcium silicate insulation

| Method | Voxel size | Specimens |
| --- | --- | --- |
| XCT | 500 nm, 75 nm | 1 each |
| XRM (ZEISS Xradia Ultra) | see acquisition settings | 2 |
| FIB-SEM | 30 nm, 10 nm | 1 / 3 |

📁 [`calcium-silicate-insulation/`](calcium-silicate-insulation/)

Acquisition settings are stored next to the scans where they are available.

## Full 3D datasets

This repository holds selected slices only. The full 3D volumes can be requested from **Prof. Hans Janssen** (KU Leuven, hans.janssen@kuleuven.be). Please state the material, imaging method and voxel size or specimen folder you need.

## Related work

- Shi C, Soete J, Janssen H (2025). Characterizing the pore structure of a porous building material: impacts of image acquisition, image denoising and image segmentation choices. *Construction and Building Materials* 464, 140181. [doi:10.1016/j.conbuildmat.2025.140181](https://doi.org/10.1016/j.conbuildmat.2025.140181)
- Shi C, Janssen H (2026). Stochastic full-scale pore network generation for porous building materials: case study on ceramic brick. *NDT & E International* 161, 103709. [doi:10.1016/j.ndteint.2026.103709](https://doi.org/10.1016/j.ndteint.2026.103709)
- Code that uses these data: [pore-network-generator](https://github.com/ChengnanShi-Work/pore-network-generator) · [bwfpnm](https://github.com/ChengnanShi-Work/bwfpnm)

## Acknowledgements

Imaging was carried out at the KU Leuven XCT Core Facility, the Leuven NanoCentre, the University of Manchester and Martin Luther University Halle-Wittenberg.

## License

See [LICENSE](LICENSE).
