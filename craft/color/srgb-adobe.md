---
id: srgb-adobe
collection: color
site: photo
tier: A
title_zh: sRGB 与 Adobe RGB
title_en: sRGB and Adobe RGB
dek_zh: sRGB 是网络的通用语，Adobe RGB 是印刷的方言——选错会失真。
dek_en: sRGB is the web's common tongue, Adobe RGB print's dialect; pick wrong and colour fails.
difficulty: 入门
hero: craft-srgb-adobe-01
hero_caption_zh: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen，《潘通色卡裁切样本》，2015，维基共享资源。'
hero_caption_en: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen, Nuancier Pantone 2 (Cut
  out).jpg, 2015, Wikimedia Commons.'
hero_credit: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen · CC BY-SA 3.0 · 维基共享资源'
figures:
- id: craft-srgb-adobe-01
  kind: record
  record: craft-srgb-adobe-01
  caption_zh: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen，《潘通色卡裁切样本》，2015，维基共享资源。'
  caption_en: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen, Nuancier Pantone 2 (Cut out).jpg,
    2015, Wikimedia Commons.'
  credit: 'Unknown Unknown origial uploader: Céréales Killer derivative work: MagentaGreen · CC BY-SA 3.0 · 维基共享资源'
key_facts:
- zh: sRGB 色域窄但通用：所有浏览器与设备默认认它
  en: 'sRGB is narrow but universal: every browser and device defaults to it'
- zh: Adobe RGB 宽在青绿：印刷分色需要这些颜色
  en: 'Adobe RGB is wider in cyan-green: print separation needs those colours'
- zh: 导出错空间是最常见的色彩事故：颜色发灰或过饱和
  en: 'Exporting to the wrong space is the commonest colour accident: grey or oversaturated'
sources:
- title: Wikimedia Commons：Nuancier Pantone 2 (Cut out).jpg
  url: https://commons.wikimedia.org/wiki/File:Nuancier_Pantone_2_(Cut_out).jpg
- title: The Photography Book, Phaidon, 1997
related:
- type: color
  id: gamut
  title: 色域
- type: color
  id: color-management
  title: 色彩管理
- type: glossary
  id: srgb
  title: sRGB
review_status: ai_pre_review
updated: '2026-12-10'
---



## 中文

sRGB 与 Adobe RGB 是两种色彩空间，关系是包含：sRGB 的色域完全在 Adobe RGB 内部。差异集中在青绿区——Adobe RGB 能表示更多饱和的青与绿，红色区两者几乎一样。

### 各自的地盘

sRGB 是互联网与消费设备的通用标准：浏览器、手机屏幕、多数游戏与视频，默认都是 sRGB。往 sRGB 之外发内容，等于说一门别人听不懂的方言——颜色会被错误解释，表现为发灰或过饱和。Adobe RGB 的主场是印刷：CMYK 分色需要青绿区的分离度，Adobe RGB 保留这些颜色到印刷环节。

### 怎么选

输出是屏幕（网页、社交、视频）：拍摄与导出都用 sRGB，没有例外。输出是印刷（杂志、画册、艺术微喷）：拍摄用 Adobe RGB 或 ProRGB，导出交印前与印厂确认空间。混合作业：编辑全程用宽空间，导出时分别输出 sRGB 与 Adobe RGB 两个版本。

### 最常见的事故

把 Adobe RGB 文件直接传网络：浏览器按 sRGB 解释，照片发灰。把 sRGB 文件转 Adobe RGB 再交印：没有损失但也没有收益，还多一步转换风险。原则：空间跟着输出端走，转换只做一次。

### 一句话判断

问自己“这张片子最终在哪里被看”：屏幕就 sRGB，印刷就 Adobe RGB。这个问题答案清晰，空间选择就不会错。

## English

sRGB and Adobe RGB are colour spaces in a containment relation: sRGB sits entirely inside Adobe RGB. The difference concentrates in cyan-green — Adobe RGB represents more saturated cyans and greens; the reds are nearly identical.

sRGB is the standard of the internet and consumer devices: browsers, phones, games and video all default to it. Publishing outside sRGB means speaking a dialect others mishear, and the colour is misinterpreted as washed-out or oversaturated. Adobe RGB's home is print: CMYK separation needs cyan-green headroom, which Adobe RGB preserves.

Choose by output. Screens — web, social, video — mean sRGB for capture and export, without exception. Print — magazines, portfolios, fine-art giclée — means Adobe RGB or ProRGB at capture, with the export space confirmed with the print house. Mixed work: edit in the wide space, then export both versions.

The commonest accident: uploading an Adobe RGB file to the web, where browsers read it as sRGB and the photo turns grey. Converting sRGB to Adobe RGB gains nothing and adds a conversion risk. The rule: space follows output, convert once.
