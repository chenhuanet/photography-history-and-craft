---
id: hdr
collection: exposure
site: photo
tier: A
title_zh: HDR 合成
title_en: HDR Merging
dek_zh: HDR 不是把照片调艳，是把多帧合成成一张宽容度更高的底片。
dek_en: HDR is not oversaturated colour; it is merging frames into a wider-latitude negative.
difficulty: 进阶
hero: craft-hdr-01
hero_caption_zh: Daniel Kraft，《Felsenegg 日出 HDR》，2020，维基共享资源。
hero_caption_en: Daniel Kraft, Felsenegg sunrise HDR 20200115.jpg, 2020, Wikimedia Commons.
hero_credit: Daniel Kraft · CC BY-SA 3.0 · 维基共享资源
figures:
- id: craft-hdr-02
  kind: record
  record: craft-hdr-02
  caption_zh: Daniel Schwen，《帝国大厦全景 HDR》，2008，维基共享资源。
  caption_en: Daniel Schwen, Empire State Building pano.jpg, 2008, Wikimedia Commons.
  credit: Daniel Schwen · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: HDR 的本质是数据合并：暗帧保高光，亮帧保暗部
  en: 'HDR merges data: dark frames keep highlights, bright frames keep shadows'
- zh: 重影是最大杀手：三脚架+短间隔+后期对齐
  en: 'Ghosting is the main killer: tripod, short interval, post alignment'
- zh: 色调映射决定观感：自然派与戏剧派两条路
  en: 'Tone mapping decides the look: naturalistic or dramatic'
sources:
- title: Wikimedia Commons：Felsenegg sunrise HDR 20200115.jpg
  url: https://commons.wikimedia.org/wiki/File:Felsenegg_sunrise_HDR_20200115.jpg
- title: Wikimedia Commons：Empire State Building pano.jpg
  url: https://commons.wikimedia.org/wiki/File:Empire_State_Building_pano.jpg
related:
- type: exposure
  id: bracketing
  title: 包围曝光
- type: exposure
  id: high-contrast
  title: 高反差场景
- type: glossary
  id: tiff
  title: TIFF
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

HDR（高动态范围）合成的第一步是承认局限：一次曝光只能记录有限的亮度范围。解决办法是拍一组包围曝光——暗帧保住天空，亮帧捞回阴影——再把多帧对齐合成为一张 32 位文件。32 位文件本身不是照片，它是底片，还要经过色调映射才能变成 8 位成片。

### 合成的前提

对齐是第一关。三脚架 + 短间隔能解决大部分重影；风吹树动、人流穿场，合成软件的对齐与去重影功能要顶上。曝光差以 1–2EV 为宜，差太大会引入噪点断层。

### 色调映射的两条路

自然派的目标是“看起来像当时看到的”：压缩高光、提亮暗部、保持色彩克制。戏剧派把 HDR 当风格工具：局部对比拉满、饱和拉高、光晕明显。两条路没有对错，但同一张片子混着两条路的参数调，一定失败。

{{figure:craft-hdr-01}}

### HDR 与包围曝光的分工

包围曝光是拍摄技术，HDR 是后期技术。前者解决“拍得到”，后者解决“看得全”。只用其中一半，光比问题只解决了一半。

## English

HDR merging starts from an admission: one exposure cannot hold the scene's full brightness range. Shoot a bracketed series — dark frames keep the sky, bright frames recover the shadows — and merge aligned frames into a 32-bit file. That file is a negative, not a picture; tone mapping turns it into an 8-bit image.

Alignment is the first gate. A tripod and short intervals solve most ghosting; moving foliage and passing crowds require the merge software's deghosting. Exposure steps of one to two EV work best; larger steps introduce banding.

Tone mapping splits into two camps. The naturalistic camp compresses highlights and lifts shadows until the frame looks like what the eye saw. The dramatic camp uses HDR as style: local contrast maxed, saturation pushed, halos visible. Mixing parameters from both camps in one frame always fails.

Bracketing is a capture technique; HDR is a post technique. One solves "can be recorded", the other "can be seen". Half of each leaves the dynamic-range problem half solved.
