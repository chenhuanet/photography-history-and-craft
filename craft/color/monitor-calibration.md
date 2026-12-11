---
id: monitor-calibration
collection: color
site: photo
tier: A
title_zh: 显示器校准
title_en: Monitor Calibration
dek_zh: 校色仪不是玄学设备：它把显示器的“以为准”变成“ measured 准”。
dek_en: 'A calibrator is not voodoo: it turns a display''s assumed accuracy into measured accuracy.'
difficulty: 进阶
hero: craft-monitor-calibration-01
hero_caption_zh: MathieuMD，《ColorHug2 校色仪》，2017，维基共享资源。
hero_caption_en: MathieuMD, ColorHug2 - 03.jpg, 2017, Wikimedia Commons.
hero_credit: MathieuMD · CC BY-SA 4.0 · 维基共享资源
figures:
- id: craft-monitor-calibration-02
  kind: record
  record: craft-monitor-calibration-02
  caption_zh: © Ra Boe / Wikipedia Create the proper attribution for your usage by clicking on this button!
    This f，《显示器校准现场》，2010，维基共享资源。
  caption_en: © Ra Boe / Wikipedia Create the proper attribution for your usage by clicking on this button!
    This f, Monitor Calibration 2010-by-RaBoe-20.jpg, 2010, Wikimedia Commons.
  credit: © Ra Boe / Wikipedia Create the proper attribution for your usage by clicking on this button!
    This f · CC BY-SA 3.0 de · 维基共享资源
key_facts:
- zh: 显示器出厂不等于准：面板、灯管、年龄都会漂
  en: 'Factory settings are not accuracy: panels, backlight and age all drift'
- zh: 校准三参数：亮度、白点、gamma
  en: 'Calibration sets three things: luminance, white point and gamma'
- zh: 每月一校：色彩管理的地基是显示器
  en: 'Calibrate monthly: the display is the foundation of colour management'
sources:
- title: Wikimedia Commons：ColorHug2 - 03.jpg
  url: https://commons.wikimedia.org/wiki/File:ColorHug2_-_03.jpg
- title: Wikimedia Commons：Monitor Calibration 2010-by-RaBoe-20.jpg
  url: https://commons.wikimedia.org/wiki/File:Monitor_Calibration_2010-by-RaBoe-20.jpg
related:
- type: color
  id: color-management
  title: 色彩管理
- type: color
  id: srgb-adobe
  title: sRGB 与 Adobe RGB
- type: color
  id: color-checker
  title: 色卡校准
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

显示器校准解决一个根本问题：你看到的颜色，和其他人看到的颜色一样吗？出厂校色的专业显示器除外，多数显示器的白点偏蓝、亮度出厂拉满、gamma 漂移——你基于它做的所有色彩决策，都建立在一个不可靠的基准上。

### 校准三参数

亮度（cd/m²）：印刷与视频行业常规 80–120，网页设计 100–120。白点：D65（6500K）是通用标准，印刷行业偏好 D50。Gamma：sRGB 空间对应 2.2。校色仪吸附在屏幕上，测量屏幕实际输出，生成修正曲线与 ICC 特性文件，系统加载后显示器输出被拉回标准。

### 校准周期

LCD 背光随时间衰减与色漂，建议每月校准一次。新显示器先预热半小时再校。环境光也影响判断：校准环境保持常规照明，不要在暗室校完回亮室修图。

{{figure:craft-monitor-calibration-01}}

### 校准之后

校准显示器只是链条起点：还要配合修图软件的色彩空间设置、打印机的纸张特性文件。显示器是色彩管理的“最后一公里”，但前面的每一站都决定最终颜色。

## English

Monitor calibration answers a root question: does the colour you see match everyone else's? Except for factory-calibrated professional panels, most displays drift blue, run at factory-max brightness, and wander in gamma. Every colour decision built on such a baseline is unreliable.

Three parameters are set. Luminance: 80–120 cd/m² is the common range for print and web. White point: D65 (6500 K) is the general standard, D50 preferred in print. Gamma: 2.2 for sRGB. The calibrator clamps to the screen, measures actual output, and builds a correction curve and ICC profile the system loads, pulling the display back to standard.

Recalibrate monthly — LCD backlight decays and shifts. Warm the panel for half an hour first. Keep normal room lighting during calibration; do not calibrate in a dark room and edit in a bright one.

A calibrated display is only the last mile: software colour-space settings and printer paper profiles decide the final colour upstream.
