# CaLiF：标定引导的手机三摄原生采样密度融合

[English](README.md) · [完整演示](#demo) · [数据集介绍](#数据集介绍) · [数据集申请](#数据集共享) · [联系方式](#联系方式)

## 效果对比

每段动图都从实拍手机模组开始：箭头从三颗镜头分别指向各自拍摄的原图，随后展示融合全图，再推近看细节。点击动图可打开完整 MP4。下列焦距按**广角 / 主摄 / 长焦**排列，均为 **35 mm 等效焦距**；演示中的 **1×** 指完整广角视野。

### iPhone 18 Pro Max · 运动场

**14 / 24 / 100 mm。** 开场用编号标出三颗镜头，沿箭头可看到各自拍下的运动场和对应的 CaliF 融合全图。随后按原 demo 的节奏，左侧广角原图与右侧融合图同步推近和平移：**41×** 看人脸、**22×** 看窗格、**21×** 看球门网线，每次换位置前都退回全景。

<a href="demo.mp4"><picture><source type="image/avif" srcset="media/iphone-18-pro-max-hd.avif"><img src="media/iphone-18-pro-max.webp" width="640" alt="iPhone 18 Pro Max 实拍模组、三摄原图、融合全图及同位置推镜对比"></picture></a>

### iPhone 17 Pro Max · 自行车停车区

**14 / 24 / 100 mm。** 从同一张照片的完整视野分两路推进：左侧在主摄区域从 **1× 到 22×**，右侧在长焦区域从 **1× 到 36×**，可看到自行车坐垫的轮廓。

[![iPhone 17 Pro Max 模组与三摄原图，以及自行车停车区的两路推镜](media/iphone-17-pro-max.gif)](media/iphone-17-pro-max.mp4)

### vivo X200 Pro mini · 庭院铜像

**15 / 23 / 70 mm。** 左侧从全景推向主摄区域的白色灯罩，放大至 **22×**；右侧推向长焦区域的铜像面部，放大至 **30×**。

[![vivo 模组与三摄原图，以及向灯罩和铜像面部的推镜](media/vivo-x200-pro-mini.gif)](media/vivo-x200-pro-mini.mp4)

### 华为 Mate 80 Pro Max · 商铺题字

**13 / 24 / 96 mm。** 两个画面都从 **1×** 的店面全景出发，一路在主摄区域放大至 **19.2×** 看题字，另一路在长焦区域放大至 **25.6×** 看笔画。

[![华为模组与三摄原图，以及商铺题字的两处放大](media/mate-80-pro-max.gif)](media/mate-80-pro-max.mp4)

## 概览

CaliF 将同一场景呈现为一张可自由缩放的照片。完整视野交代环境，放大后可以观察运动场上的人脸或远处招牌的笔画。以上视频均为在静态照片上的观看路径。

## DEMO

[播放 iPhone 18 Pro Max 完整对比（MP4）](demo.mp4) · [iPhone 17 Pro Max](media/iphone-17-pro-max.mp4) · [vivo X200 Pro mini](media/vivo-x200-pro-mini.mp4) · [华为 Mate 80 Pro Max](media/mate-80-pro-max.mp4)

## 数据集介绍

五款手机共采集 **150 组三摄静态照片（450 张）**。每组使用同一部手机的三颗后置镜头拍摄同一场景。下图每行是一款手机的三组实拍；每组内从左到右依次为广角、主摄和长焦。

![五款手机的十五组三摄场景缩略图](media/capture-atlas.jpg)

### 采集形式

各设备分别采集不同场景。每组三幅照片保留各镜头的完整视野，可以直接观察同一主体随焦段变化的大小。

### 场景分布

| 拍摄环境 | 可观察的内容 |
|:---|:---|
| 运动场与开阔区域 | 场地标线、球网、远处的人物 |
| 街道与庭院 | 建筑外立面、树木、自行车和店铺招牌 |
| 室内 | 走廊、门框，以及远近不同的物体 |

### 设备构成

| 手机型号 | 静态照片组数 |
|:---|---:|
| iPhone 18 Pro Max | 42 |
| iPhone 17 Pro Max | 34 |
| iPhone 17 Pro | 18 |
| vivo X200 Pro mini | 22 |
| 华为 Mate 80 Pro Max | 34 |
| **合计** | **150** |

### 1. 场景照片

各组保留三个镜头各自的视场，本页仅展示缩略样例。

### 2. 标定照片

另有独立采集的 **714 张标定照片**，与 450 张场景照片分开计数。

### 3. 其他拍摄资料

iPhone 18 Pro Max 另有 **13 组三路录像（39 段）**，其中 5 组为夜景；1080p 视频模式的独立标定数据有 **28 组三摄帧（84 张）**。

## 数据集共享

**论文正式接收后开放申请。** CaLiF 数据集的版权归[凤凰眼视觉团队](https://www.phoenix-eye.com/)所有。如需使用，请将姓名、所属单位和研究用途发送至李静的邮箱 [jinglixd@mail.xidian.edu.cn](mailto:jinglixd@mail.xidian.edu.cn)。取得书面授权后，方可在获批的非商业研究范围内使用。禁止商用；未经团队书面许可，不得转发数据集或建立公开镜像。

## 联系方式

- [团队介绍](https://www.phoenix-eye.com/)
- 通讯作者：李静 · [jinglixd@mail.xidian.edu.cn](mailto:jinglixd@mail.xidian.edu.cn)

如在论文中使用本数据集，请引用：

```bibtex
@misc{calif,
  title  = {{CaLiF}: Calibration-Guided Native-Density Fusion for Smartphone Triple-Camera Imaging},
  url    = {https://github.com/xeewong/CaliF/},
  author = {Xi Wang and Jing Li and Ning Geng and Weihua Zhang and Yidan Zhang and Tao Yang}
}
```
