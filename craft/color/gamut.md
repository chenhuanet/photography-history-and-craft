---
id: gamut
collection: color
site: photo
tier: A
title_zh: 色域
title_en: Gamut
dek_zh: 色域是色彩的地图边界：地图外的颜色，再艳也画不出来。
dek_en: 'Gamut is the map''s border: no colour outside it can ever be printed or shown.'
difficulty: 进阶
hero: craft-gamut-01
hero_caption_zh: Unknown author，《潘通色卡样本册》，2005，维基共享资源。
hero_caption_en: Unknown author, Nuancier Pantone 2.jpg, 2005, Wikimedia Commons.
hero_credit: Unknown author · CC BY-SA 3.0 · 维基共享资源
figures:
- id: craft-gamut-01
  kind: record
  record: craft-gamut-01
  caption_zh: Unknown author，《潘通色卡样本册》，2005，维基共享资源。
  caption_en: Unknown author, Nuancier Pantone 2.jpg, 2005, Wikimedia Commons.
  credit: Unknown author · CC BY-SA 3.0 · 维基共享资源
key_facts:
- zh: 色域是子集关系：sRGB ⊂ Adobe RGB ⊂ ProRGB
  en: 'Gamuts nest: sRGB inside Adobe RGB inside ProRGB'
- zh: 超色域颜色在输出时会被裁剪或压缩
  en: Out-of-gamut colours get clipped or compressed at output
- zh: 选空间看输出端：屏幕摄影用 sRGB，印刷用 Adobe RGB
  en: 'Choose by output: sRGB for screens, Adobe RGB for print'
sources:
- title: Wikimedia Commons：Nuancier Pantone 2.jpg
  url: https://commons.wikimedia.org/wiki/File:Nuancier_Pantone_2.jpg
- title: The Photography Book, Phaidon, 1997
related:
- type: color
  id: srgb-adobe
  title: sRGB 与 Adobe RGB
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

色域（gamut）是一种色彩空间能表示的颜色范围。把它想成地图：sRGB 是网页与屏幕的标准地图，Adobe RGB 是印刷行业更宽的地图，ProRGB 更宽。地图有边界，边界外的颜色存在（现实世界有），但地图画不出来。

### 包含关系

sRGB 覆盖人眼可见色约 35%，Adobe RGB 约 50%，差异主要在青色与绿色区域。这意味着：Adobe RGB 拍的文件直接当 sRGB 用，颜色会发灰（空间解释错误）；sRGB 的文件转 Adobe RGB 不会变好（没有新信息，只是重新包装）。

### 超色域怎么办

设计稿里的颜色超出输出色域时，转换引擎有两种处理：裁剪（clipping，直接映射到边界，色相保留但层次丢失）与压缩（perceptual，整体压进边界，关系保留但对比下降）。印刷打样就是超色域处理的最直观演示。

### 怎么选空间

输出是屏幕：sRGB，没有例外——浏览器与多数设备只认它。输出是印刷：Adobe RGB 或 ProRGB，保留青色与绿色的分离度。混合作业：编辑用宽空间，导出时转 sRGB。空间选择不是审美偏好，是输出端的物理约束。

## English

Gamut is the range of colours a space can represent. Think of maps: sRGB is the standard map for screens and the web, Adobe RGB a wider map for print, ProRGB wider still. Colours outside the border exist in the world but cannot be drawn on that map.

sRGB covers roughly a third of visible colour; Adobe RGB about half, with the difference concentrated in cyans and greens. Consequences: an Adobe RGB file shown as sRGB looks washed out; an sRGB file converted to Adobe RGB gains nothing — no new information, only repackaging.

Out-of-gamut colours are handled by clipping (mapped to the border, hue kept, gradation lost) or perceptual compression (everything squeezed in, relations kept, contrast reduced). Print proofing demonstrates both.

Choose by output: sRGB for screens, without exception; Adobe RGB or ProRGB for print. Edit in the wider space, export to sRGB. Space choice is physics, not taste.
