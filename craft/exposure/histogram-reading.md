---
id: histogram-reading
collection: exposure
site: photo
tier: A
title_zh: 读直方图
title_en: Reading the Histogram
dek_zh: 直方图是曝光的心电图：横轴亮度，纵轴像素数，一眼看出爆没爆。
dek_en: 'The histogram is the exposure ECG: brightness across, pixel count up, clipping at a glance.'
difficulty: 入门
hero: craft-histogram-reading-01
hero_caption_zh: Franz van Duns，《索尼 A7R IV 背面视图》，2021，维基共享资源。
hero_caption_en: Franz van Duns, Sony Alpha 7R IV rear view from elevated position, display extended.jpg,
  2021, Wikimedia Commons.
hero_credit: Franz van Duns · CC BY-SA 4.0 · 维基共享资源
figures:
- id: craft-histogram-reading-02
  kind: record
  record: craft-histogram-reading-02
  caption_zh: Shixart1985，《手持引闪器设置屏》，2020，维基共享资源。
  caption_en: Shixart1985, Detailed view of a camera flash trigger held in hand with settings displayed
    on screen.jpg, 2020, Wikimedia Commons.
  credit: Shixart1985 · CC BY 2.0 · 维基共享资源
key_facts:
- zh: 左端堆积是死黑，右端堆积是溢出，中间是安全区
  en: Piling at the left is blocked shadows, at the right clipped highlights
- zh: 直方图看的是分布不是形状：场景决定形状
  en: Read the distribution, not the shape; the scene decides the shape
- zh: 屏幕上的直方图是 JPEG 预览算的，RAW 还有余量
  en: On-screen histograms come from the JPEG preview; RAW holds more
sources:
- title: Wikimedia Commons：Sony Alpha 7R IV rear view from elevated position, display extended.jpg
  url: https://commons.wikimedia.org/wiki/File:Sony_Alpha_7R_IV_rear_view_from_elevated_position,_display_extended.jpg
- title: Wikimedia Commons：Detailed view of a camera flash trigger held in hand with settings displayed
    on screen.jpg
  url: https://commons.wikimedia.org/wiki/File:Detailed_view_of_a_camera_flash_trigger_held_in_hand_with_settings_displayed_on_screen.jpg
related:
- type: exposure
  id: ettr
  title: 向右曝光
- type: exposure
  id: exposure-basics
  title: 曝光基础
- type: exposure
  id: common-errors
  title: 常见曝光错误
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

直方图把一张照片的亮度分布画成柱状图：横轴从纯黑到纯白分 256 级，纵轴是该亮度级的像素数量。它是曝光判断的客观工具——取景器会骗人，眼睛会适应，直方图不会。

### 怎么读

三种基本形态：山型（大部分像素在中间调，常见于平光场景）、左堆型（暗场景或欠曝，如夜景）、右堆型（亮场景或过曝，如雪景）。判断曝光好坏的标准只有一条：两端有没有堆积。左端撞墙=暗部死黑，右端撞墙=高光溢出。中间的分布形状没有好坏，那是场景自己的长相。

### 场景例外

雪景、沙滩、白纸场景的直方图天然右堆，这不是过曝，是场景亮。逆光剪影天然左堆，也不是欠曝。读直方图前先问：这个场景应该长什么样。

{{figure:craft-histogram-reading-01}}

### RAW 的余量

屏幕直方图由 JPEG 预览计算，已经过机内 tone curve 处理。RAW 文件的宽容度大于直方图显示：轻微溢出在 RAW 里可能还救得回来。但别依赖这个余量——拍摄时的直方图纪律，永远比后期的抢救便宜。

## English

The histogram plots brightness from black to white across 256 levels, with pixel counts rising vertically. It is the objective exposure tool: the viewfinder lies, eyes adapt, the histogram does not.

Three basic shapes: a central mound for flat light, a left pile for dark scenes or underexposure, a right pile for bright scenes or overexposure. Only one rule judges quality: piling at either end. Left wall means blocked shadows; right wall means clipped highlights. The shape in between belongs to the scene, not to the exposure.

Beware scene exceptions — snow and beaches pile right naturally; backlit silhouettes pile left naturally. Ask what the scene should look like before judging. On-screen histograms are computed from the JPEG preview; RAW files hold extra margin, but shooting discipline is always cheaper than rescuing.
