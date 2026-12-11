---
id: panorama
collection: digital
site: photo
tier: A
title_zh: 接片
title_en: Panorama
dek_zh: 接片的本质不是“多拍几张拼起来”，是用一致几何还原一个视角。
dek_en: Stitching is not simply more photos joined; it reproduces one perspective with consistent geometry.
difficulty: 进阶
hero: craft-panorama-01
hero_caption_zh: Christian David，《死亡谷全景》，2026，维基共享资源。
hero_caption_en: Christian David, Badlands from Zabriskie Point, panorama, Death Valley National Park,
  California.jpg, 2026, Wikimedia Commons.
hero_credit: Christian David · CC BY-SA 4.0 · 维基共享资源
figures:
- id: craft-panorama-02
  kind: record
  record: craft-panorama-02
  caption_zh: Diego Delso，《冰岛 Dyrhólaey 全景》，2014，维基共享资源。
  caption_en: Diego Delso, Dyrhólaey, Suðurland, Islandia, 2014-08-17, DD 149-151 PAN.JPG, 2014, Wikimedia
    Commons.
  credit: Diego Delso · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: 绕无视差点旋转是关键：视差错位会让前景背景剪切
  en: Rotate about the no-parallax point or foreground and background shear
- zh: 相邻帧重叠三成：够软件对齐，留构图余量
  en: About 30% overlap gives software enough to align
- zh: 手动曝光与白平衡全程一致：自动参数造成色块接缝
  en: Lock exposure and white balance or bands appear
sources:
- title: Wikimedia Commons：Badlands from Zabriskie Point, panorama, Death Valley National Park, California.jpg
  url: https://commons.wikimedia.org/wiki/File:Badlands_from_Zabriskie_Point,_panorama,_Death_Valley_National_Park,_California.jpg
- title: Wikimedia Commons：Dyrhólaey, Suðurland, Islandia, 2014-08-17, DD 149-151 PAN.JPG
  url: https://commons.wikimedia.org/wiki/File:Dyrh%C3%B3laey,_Su%C3%B0urland,_Islandia,_2014-08-17,_DD_149-151_PAN.JPG
related:
- type: digital
  id: compositing
  title: 合成
- type: glossary
  id: wide-angle
  title: 广角
- type: digital
  id: focus-stacking
  title: 焦点堆栈
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

全景接片把多帧合成一张宽视角或 360 度图像。现代软件的对齐成功率很高，但成片质量仍由拍摄纪律决定：几何、曝光、色彩要在整个序列里一致。

### 无视差点

拍近景时，相机绕机身轴旋转而不是绕镜头入射光瞳旋转，前景与背景会产生相对位移（视差错位），软件无法修复——错位是物理的。解决办法是绕无视差点（NPP）旋转：全景云台上把旋转轴对准镜头入射光瞳；手持拍摄时前后移动相机找到前景不相对漂移的位置。远景风景可以忽略视差。

### 序列纪律

相邻帧重叠 30%：够软件找到连接点，又留构图裁切余量。曝光、白平衡、对焦全部手动固定——任何自动参数在帧间切换，成片就会出现亮度与色块接缝。横拍时相机保持水平，软件可以做地平线校正，但倾斜过度会损失细节。

### 投影选择

全景有不同的投影方式：圆柱投影适合宽幅横卷，等距柱状投影适合 360 度 VR，Lanczos 适合一般用途。投影选择看输出：180 度宽卷用圆柱，360 度环境图用等距柱状。投影选错，边缘会严重拉伸。

{{figure:craft-panorama-02}}

### 拼接与收尾

软件拼接后检查接缝：高反差边缘的光晕、运动物体（行人、水波）的鬼影。运动物体要么重拍，要么多帧合成去除。色彩统一在整体上做，不要逐帧调。

## English

A panorama merges several frames into one wide or 360-degree image. Software alignment is now highly reliable, but the result is still set by shooting discipline: geometry, exposure and colour must stay consistent across the sequence.

With close foreground, rotating about the camera body instead of the lens entrance pupil causes foreground and background to shift relative to each other — parallax error, which no software can repair because the misalignment is physical. Rotate about the no-parallax point (NPP): on a pano head, align the rotation axis with the entrance pupil; handheld, slide the camera to where foreground stops drifting. For distant landscapes, parallax is negligible.

Keep about 30% overlap between frames: enough tie points for software, room left for cropping. Lock exposure, white balance and focus manually — any auto parameter that shifts between frames creates brightness and colour bands. Level the camera when panning; software can correct tilt but extreme angles lose detail.

Projection depends on output: cylindrical for wide horizontal scrolls, equirectangular for 360 VR, Lanczos for general use. A wrong projection stretches edges severely.

After stitching, inspect seams: halos on high-contrast edges, ghosting on moving objects (pedestrians, water). Reshoot moving subjects or remove them by multi-frame merging. Unify colour across the whole sequence, not frame by frame.
