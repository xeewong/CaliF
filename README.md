# CaLiF: Calibration-Guided Native-Density Fusion for Smartphone Triple-Camera Imaging

[中文](README.zh-CN.md) · [Demo](#demo) · [Dataset](#dataset-description) · [Dataset access](#dataset-access) · [Contact](#contact)

## Qualitative Comparisons

Each preview starts with the phone itself. Arrows connect its three lenses to their original photographs; the clip then shows the fused view and zooms into it. Click a preview for its full MP4. Focal lengths are **35 mm equivalents**, listed as **ultra-wide / main / telephoto**. Here **1×** means the full ultra-wide field of view.

### iPhone 18 Pro Max — Sports field

**14 / 24 / 100 mm.** Follow the numbered lenses to the three views of the field, then to the full CaliF photograph. The comparison plays at the original demo speed: the ultra-wide photograph (left) and the fused view (right) zoom and pan together across the portrait at **41×**, the windows at **22×**, and the goal net at **21×**. Both views return to the full field between stops.

<a href="demo.mp4"><picture><source type="image/avif" srcset="media/iphone-18-pro-max-hd.avif"><img src="media/iphone-18-pro-max.webp" width="640" alt="iPhone 18 Pro Max lenses, original views, fused field, and matched zoom comparison"></picture></a>

### iPhone 17 Pro Max — Bicycle parking

**14 / 24 / 100 mm.** Two views zoom into different parts of a single result: **1× → 22×** in the main-camera region and **1× → 36×** toward the bicycle saddles in the telephoto region.

[![iPhone 17 Pro Max lenses and original photographs, followed by two zooms into the bicycle parking scene](media/iphone-17-pro-max.gif)](media/iphone-17-pro-max.mp4)

### vivo X200 Pro mini — Courtyard sculpture

**15 / 23 / 70 mm.** From the same courtyard view, the left panel follows the white lampshades to **22×**; the right panel follows the bronze figure's face to **30×**.

[![vivo camera module and three original photographs, followed by zooms to the lampshades and sculpture](media/vivo-x200-pro-mini.gif)](media/vivo-x200-pro-mini.mp4)

### HUAWEI Mate 80 Pro Max — Shopfront lettering

**13 / 24 / 96 mm.** Both panels start at **1×**. One moves to lettering in the main-camera region at **19.2×**; the other shows individual brushstrokes in the telephoto region at **25.6×**.

[![Mate 80 Pro Max camera module and three original photographs, followed by two zooms into the shopfront lettering](media/mate-80-pro-max.gif)](media/mate-80-pro-max.mp4)

## Overview

CaliF presents a scene as one zoomable photograph. The full view shows the surroundings; zooming in reveals details such as a face across a playing field or lettering on a distant sign. The clips above are camera moves over still photographs, not recordings of moving scenes.

## DEMO

[Watch the full iPhone 18 Pro Max comparison (MP4)](demo.mp4) · [iPhone 17 Pro Max](media/iphone-17-pro-max.mp4) · [vivo X200 Pro mini](media/vivo-x200-pro-mini.mp4) · [HUAWEI Mate 80 Pro Max](media/mate-80-pro-max.mp4)

## Dataset Description

The still collection contains **150 scene triplets (450 photographs)** from five smartphones. Each triplet shows one scene through three rear cameras. The plate shows three different captures per phone. Read each group of three from left to right: ultra-wide, main, telephoto.

![Fifteen scene triplets from five phones. Each group shows the three camera views.](media/capture-atlas.jpg)

### Capture profile

Each phone contributes its own set of scenes. The complete camera views show how the same subject changes in scale from one lens to the next.

### Environmental diversity

| Setting | Visible in the photo collection |
|---|---|
| Sports grounds and open spaces | Field markings, goal nets and distant people |
| Streets and courtyards | Building facades, vegetation, bicycles and shopfronts |
| Interiors | Corridors, door frames and objects at different distances |

### Device composition

| Smartphone | Still-photo triplets |
|:---|---:|
| iPhone 18 Pro Max | 42 |
| iPhone 17 Pro Max | 34 |
| iPhone 17 Pro | 18 |
| vivo X200 Pro mini | 22 |
| HUAWEI Mate 80 Pro Max | 34 |
| **Total** | **150** |

### 1. Photographs

The three photographs in each set retain the fields of view of the original cameras. Only reduced-size examples are shown here.

### 2. Calibration photographs

A separate collection contains **714 calibration photographs**, counted independently of the 450 scene photographs.

### 3. Additional recordings

The iPhone 18 Pro Max collection also includes **13 three-camera recordings (39 clips)**, including five nighttime sets, and **28 separate calibration triplets (84 frames)** for the 1080p configuration.

## Dataset Access

**Access by request after the paper is accepted.** The [Phoenix-Eye team](https://www.phoenix-eye.com/) holds the copyright to the CaLiF dataset. To request access, email Jing Li at [jinglixd@mail.xidian.edu.cn](mailto:jinglixd@mail.xidian.edu.cn) with your name, affiliation, and intended research use. Written authorization is required before use and covers only the approved non-commercial research. Commercial use is prohibited. Do not redistribute the dataset or publish a mirror without the team's written permission.

## Contact

- [Team Introduction](https://www.phoenix-eye.com/)
- Corresponding author: Jing Li · [jinglixd@mail.xidian.edu.cn](mailto:jinglixd@mail.xidian.edu.cn)

If you use the dataset in a publication, please cite:

```bibtex
@misc{calif,
  title  = {{CaLiF}: Calibration-Guided Native-Density Fusion for Smartphone Triple-Camera Imaging},
  url    = {https://github.com/xeewong/CaliF/},
  author = {Xi Wang and Jing Li and Ning Geng and Weihua Zhang and Yidan Zhang and Tao Yang}
}
```
