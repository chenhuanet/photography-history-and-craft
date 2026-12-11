---
id: bw-conversion
collection: color
site: photo
tier: A
title_zh: 黑白转换
title_en: Black-and-White Conversion
dek_zh: 黑白不是去掉颜色，是把红绿蓝重新加权成灰阶——权重就是创作。
dek_en: Black and white is not colour removed; it is red, green and blue re-weighted into grey.
difficulty: 入门
hero: craft-bw-conversion-01
hero_caption_zh: Ansel Adams，《特顿山与蛇河（亚当斯）》，1942，维基共享资源。
hero_caption_en: Ansel Adams, Adams The Tetons and the Snake River.jpg, 1942, Wikimedia Commons.
hero_credit: Ansel Adams · Public domain · 维基共享资源
figures:
- id: craft-bw-conversion-02
  kind: record
  record: craft-bw-conversion-02
  caption_zh: Ansel Adams，《亚当斯：农工与威廉姆森山》，1943，维基共享资源。
  caption_en: Ansel Adams, Ansel Adams - Farm workers and Mt. Williamson.jpg, 1943, Wikimedia Commons.
  credit: Ansel Adams · Public domain · 维基共享资源
key_facts:
- zh: 转换的核心是通道权重：红压暗天空，绿提亮植被
  en: 'Conversion is channel weighting: red darkens sky, green lifts foliage'
- zh: 单色不等于灰：对比与影调分区才是黑白语言
  en: 'Monochrome is not grey: contrast and tonal zones are the language'
- zh: 先拍好彩色，再谈转换：RAW 给了二次选择权
  en: Shoot good colour first; RAW keeps the second choice
sources:
- title: Wikimedia Commons：Adams The Tetons and the Snake River.jpg
  url: https://commons.wikimedia.org/wiki/File:Adams_The_Tetons_and_the_Snake_River.jpg
- title: Wikimedia Commons：Ansel Adams - Farm workers and Mt. Williamson.jpg
  url: https://commons.wikimedia.org/wiki/File:Ansel_Adams_-_Farm_workers_and_Mt._Williamson.jpg
related:
- type: glossary
  id: tonality
  title: 影调
- type: color
  id: split-toning
  title: 分离调色
- type: glossary
  id: toning
  title: 调色
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

黑白转换的本质是灰阶重组：彩色文件里每个像素有红绿蓝三个值，转换就是按权重把它们合成一个亮度值。红通道压暗蓝天、绿通道提亮植被、蓝通道提亮天空——权重方案不同，同一场景可以出几种完全不同的黑白。

### 权重的直觉

想要天空沉、云层厚：压低蓝通道。想要植被透气：提绿通道。想要肤色干净：红通道微提。后期软件的单色混色器把这些权重做成滑杆，边拖边看直方图，比背公式有效。

### 区域曝光的思路

亚当斯的区域系统把影调分 0–10 级：纯黑到纯白。黑白片的质感来自影调分区是否丰富——大面积中间灰是平庸，暗部有细节、高光有层次才是好黑白。转换时盯着直方图两端：不撞墙、不空洞。

{{figure:craft-bw-conversion-01}}

### 为什么先拍彩色

RAW 文件的黑白转换是非破坏性的：同一张底片可以出几种权重方案，慢慢挑。直接机内拍黑白就放弃了这个权利。黑白是摄影的母语之一，但母语 fluency 从彩色素材的规范拍摄开始。

## English

Black-and-white conversion is a re-weighting of grey. Each pixel carries red, green and blue values; conversion blends them into one luminance by weights. Red darkens blue sky, green lifts foliage, blue brightens sky — different weights, different pictures from the same scene.

The intuitions: push blue down for a heavy sky, lift green for breathing foliage, nudge red for clean skin. The monochrome mixer in post makes these weights draggable sliders; watch the histogram while you drag.

The Zone System divides tone into steps; good monochrome has rich tonal zoning — detail in the darks, structure in the highlights, no hollow greys. Shoot RAW so conversion stays non-destructive: one negative, several monochrome choices. Monochrome fluency begins with disciplined colour capture.
