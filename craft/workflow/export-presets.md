---
id: export-presets
collection: workflow
site: photo
tier: A
title_zh: 导出预设
title_en: Export Presets
dek_zh: 预设不是偷懒，是把重复的决定一次做完。
dek_en: A preset is not laziness; it is deciding the repeated choices once.
difficulty: 入门
hero: craft-export-presets-01
hero_caption_zh: Gregory Lloyd，《超文本编辑系统控制台》，1969，维基共享资源。
hero_caption_en: Gregory Lloyd, HypertextEditingSystemConsoleBrownUniv1969.jpg, 1969, Wikimedia Commons.
hero_credit: Gregory Lloyd · CC BY 2.0 · 维基共享资源
figures:
- id: craft-export-presets-02
  kind: record
  record: craft-export-presets-02
  caption_zh: Sébastien Pourcel，《绿色荧光屏上的波形》，2026，维基共享资源。
  caption_en: Sébastien Pourcel, Greengate DS3 Apple II software audio waveform display.jpg, 2026, Wikimedia
    Commons.
  credit: Sébastien Pourcel · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: 按用途各存一套：网页、印刷、社交，尺寸与色彩空间都不同
  en: One preset per destination — web, print, social — each with its own size and colour space
- zh: 预设五件套：尺寸、色彩空间、格式、锐化、命名规则
  en: 'A preset holds five things: size, colour space, format, sharpening, naming'
- zh: 换了设备或纸种就回头改预设：别让旧配置拖着新现实
  en: When gear or paper changes, revisit the presets; stale settings drag new reality down
sources:
- title: Wikimedia Commons：HypertextEditingSystemConsoleBrownUniv1969.jpg
  url: https://commons.wikimedia.org/wiki/File:HypertextEditingSystemConsoleBrownUniv1969.jpg
- title: Wikimedia Commons：Greengate DS3 Apple II software audio waveform display.jpg
  url: https://commons.wikimedia.org/wiki/File:Greengate_DS3_Apple_II_software_audio_waveform_display.jpg
related:
- type: workflow
  id: delivery
  title: 交付
- type: digital
  id: file-naming
  title: 文件命名
- type: printing
  id: output-sharpening
  title: 输出锐化
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

同一个图库要发网页、印画册、传社交平台。每次导出都重设一遍尺寸、色彩空间、锐化，既慢又容易错。预设的意义：把这套决定做一次，存起来，以后一键执行。

### 按用途建档

网页：长边 2,048 像素、sRGB、jpg 质量 80 上下。印刷：按成品尺寸与目标 ppi 换算像素、adobeRGB 或 prophoto、tif 或高质量 jpg。社交：平台推荐的尺寸与压缩规则单独一档。三套预设分开存，名字写清用途，别用“导出 1”这种编号。

### 色彩空间别搞错

网页与社交只认 sRGB：发 adobeRGB 的图给浏览器，颜色会发灰。印刷给 adobeRGB 或 prophoto 留色域余量，由输出环节按剖面转换。预设里色彩空间写死，比每次手选可靠。

### 锐化与尺寸绑定

锐化量跟着输出尺寸走：网页小图轻锐或不锐，印刷大图按输出锐化的规矩来。把锐化参数和尺寸档绑在同一个预设里，拆开用就会出错。

### 批量与纪律

预设建好后，批量导出也按预设走：同一批文件同一套参数，不允许临时手改。要改，改预设本身——预设文件进版本管理，和照片档案存在一起。半年回头看预设清单：有没有哪套已经没人用、哪个参数已经过时。

{{figure:craft-export-presets-02}}

### 命名的配套

预设解决参数，命名解决身份：导出的每个文件按“项目、日期、用途、版本”自动加后缀。参数与命名都固定，导出这件事就从创作降级成了流水线。

## English

One library has to serve web pages, printed albums and social platforms. Resetting size, colour space and sharpening for every export is slow and error-prone. A preset's meaning: make the set of decisions once, save it, execute with one click afterwards.

Files by destination. Web: long edge 2,048 px, sRGB, jpg quality around 80. Print: pixels derived from finished size and target ppi, adobeRGB or prophoto, tiff or high-quality jpg. Social: its recommended sizes and compression as a separate tier. Save the three sets apart and name them by use — never "export 1".

Colour space is where presets earn their keep. Web and social expect sRGB: send an adobeRGB file to a browser and colours turn grey. Print wants adobeRGB or prophoto headroom, converted at output through the profile. Hard-code the space in the preset; it beats choosing by hand every time.

Sharpening travels with size. Sharpen amounts follow output dimensions: light or none for small web images, the full output-sharpening routine for large prints. Bind sharpening parameters to the same size tier inside one preset; split them and errors follow.

Batch and discipline. Once presets exist, batch exports follow them too: one batch, one parameter set, no ad-hoc tweaks. To change anything, change the preset itself — keep preset files in version control alongside the photo archive. Review the preset list twice a year: which tier is unused, which parameter is stale.

Presets fix parameters; naming fixes identity. Every exported file gets the project, date, use and version suffix automatically. With both fixed, exporting degrades from craft to an assembly line — in the best sense.
