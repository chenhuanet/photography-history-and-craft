---
id: timelapse
collection: digital
site: photo
tier: A
title_zh: 延时
title_en: Timelapse
dek_zh: 延时把小时压缩成秒：时间单位从“瞬间”变成“间隔”。
dek_en: 'Timelapse compresses hours into seconds: the unit of time becomes the interval.'
difficulty: 进阶
hero: craft-timelapse-01
hero_caption_zh: A. Duro/ESO，《星轨堆栈（starstax）》，2014，维基共享资源。
hero_caption_en: A. Duro/ESO, Star trails (starstax).jpg, 2014, Wikimedia Commons.
hero_credit: A. Duro/ESO · CC BY 4.0 · 维基共享资源
figures:
- id: craft-timelapse-02
  kind: record
  record: craft-timelapse-02
  caption_zh: W.carter，《天线上空拱极星轨》，2024，维基共享资源。
  caption_en: W.carter, Circumpolar stars in star trails over antennas in Tuntorp, Brastad.jpg, 2024,
    Wikimedia Commons.
  credit: W.carter · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: 间隔与总时长决定帧数：秒数=时长×帧率÷间隔
  en: Frame count = duration × frame rate / interval
- zh: 固定曝光与白平衡是防闪变底线：自动参数是闪变主因
  en: Lock exposure and WB or flicker appears
- zh: 星轨与昼夜转换是两类极端：快门与间隔分别设计
  en: Star trails and day-to-night need separate designs
sources:
- title: Wikimedia Commons：Star trails (starstax).jpg
  url: https://commons.wikimedia.org/wiki/File:Star_trails_(starstax).jpg
- title: Wikimedia Commons：Circumpolar stars in star trails over antennas in Tuntorp, Brastad.jpg
  url: https://commons.wikimedia.org/wiki/File:Circumpolar_stars_in_star_trails_over_antennas_in_Tuntorp,_Brastad.jpg
related:
- type: gear
  id: tripod-support
  title: 三脚架与支撑
- type: exposure
  id: night-sky
  title: 夜空曝光
- type: exposure
  id: low-light
  title: 暗光拍摄
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

延时摄影把一串间隔固定的单帧连成视频，把小时或天压缩成秒。它的技术核心是三件事：间隔设计、曝光稳定、闪变控制。

### 间隔与帧数

帧数=总时长×目标帧率÷拍摄间隔。要做一段 10 秒（25 fps=250 帧）的 4 小时场景视频：间隔=4×3600÷250≈58 秒，即每 58 秒拍一帧。间隔取决于主体速度：流云 2–8 秒，城市车流 5–10 秒，星轨 10–30 秒，昼夜转换 20–60 秒。间隔太长视频卡顿，太短总时长失控。

### 曝光稳定

闪变是延时的头号敌人：自动曝光、自动白平衡、自动对焦各自在帧间切换参数，成片就会出现亮度与色彩跳动。解决办法是全手动：手动曝光（光圈快门 ISO 固定）、手动白平衡、手动对焦。光线变化场景（日落到夜）用相机的曝光渐变功能或后期去闪变软件。

### 特殊场景

星轨要求每帧长曝光（15–30 秒），间隔接近快门时间让轨迹连成线；昼夜转换跨度大，要么对天空曝光让地面剪影化，要么拍多组后期合成。运动主体（行人、车流）单帧内的运动模糊比凝固更自然。

{{figure:craft-timelapse-02}}

### 稳定与供电

相机必须固定：任何构图晃动在视频里都被放大。电力与卡容量按总时长计算；通宵拍摄用外接电源或假电池。

## English

Timelapse strings single frames at fixed intervals into video, compressing hours or days into seconds. Its technical core is three things: interval design, exposure stability and flicker control.

Frame count = duration × target frame rate ÷ shooting interval. For a 10-second clip at 25 fps (250 frames) from a four-hour scene: interval = 4×3600÷250 ≈ 58 seconds. The interval follows subject speed: moving clouds 2–8 s, city traffic 5–10 s, star trails 10–30 s, day-to-night 20–60 s. Too long stutters; too short makes total duration uncontrollable.

Flicker is the number-one enemy: auto exposure, auto white balance and auto focus each shift parameters between frames and the video jumps in brightness and colour. Go fully manual — fixed aperture, shutter, ISO, white balance and focus. In changing light (sunset to night) use the camera's exposure ramp or post deflicker software.

Star trails need long per-frame exposures (15–30 s) with intervals close to shutter time so trails connect. Day-to-night spans a huge dynamic range: expose for the sky and let ground go silhouette, or shoot sets and blend in post. Moving subjects look better with motion blur inside each frame than frozen.

Mount the camera rigidly — any shake is amplified in video. Plan power and card capacity for the whole duration; for overnight work use external power or a dummy battery.
