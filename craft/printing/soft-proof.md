---
id: soft-proof
collection: printing
site: photo
tier: A
title_zh: 软打样
title_en: Soft Proof
dek_zh: 软打样是在屏幕上预支一张纸：先看清墨水的极限，再决定印不印。
dek_en: 'Soft proofing spends a sheet of paper on screen first: see the ink''s limits before you print.'
difficulty: 进阶
hero: craft-soft-proof-01
hero_caption_zh: Boston Public Library (BPL)，《啤酒广告彩色打样》，2007，维基共享资源。
hero_caption_en: Boston Public Library (BPL), Color proof of Alley beer advertisement.jpg, 2007, Wikimedia
  Commons.
hero_credit: Boston Public Library (BPL) · CC BY-SA 2.0 · 维基共享资源
figures:
- id: craft-soft-proof-02
  kind: record
  record: craft-soft-proof-02
  caption_zh: Unknown artist Unknown artist，《花卉印花布试印样张》，1790，维基共享资源。
  caption_en: Unknown artist Unknown artist, Print, Trial Proof for a Flower Chintz, 1790–1800 (CH 18102903).jpg,
    1790, Wikimedia Commons.
  credit: Unknown artist Unknown artist · Public domain · 维基共享资源
key_facts:
- zh: 三件齐全才叫软打样：打印机剖面、纸张剖面、渲染意图
  en: 'Three ingredients make a soft proof: printer profile, paper profile, rendering intent'
- zh: 纸上的黑比屏幕浅、彩度更低：纸张白点就是天花板
  en: 'Expect weaker blacks and lower saturation: the paper white point is the ceiling'
- zh: 肤色、深色、高饱和色必须软打样：关键色不赌
  en: Skin tones, deep shadows and saturated hues must be soft proofed; critical colors are never gambled
sources:
- title: Wikimedia Commons：Color proof of Alley beer advertisement.jpg
  url: https://commons.wikimedia.org/wiki/File:Color_proof_of_Alley_beer_advertisement.jpg
- title: Wikimedia Commons：Print, Trial Proof for a Flower Chintz, 1790–1800 (CH 18102903).jpg
  url: https://commons.wikimedia.org/wiki/File:Print,_Trial_Proof_for_a_Flower_Chintz,_1790%E2%80%931800_(CH_18102903).jpg
related:
- type: printing
  id: icc-profile
  title: ICC 与打样
- type: printing
  id: test-print
  title: 试印
- type: color
  id: gamut
  title: 色域
- type: color
  id: color-management
  title: 色彩管理
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

屏幕是自发光体，纸是反光体：屏幕的峰值亮度是纸的好几倍，纸的白点又是另一种白。软打样就是把这两种物理差异提前算给你看。

### 屏幕模拟的原理

软打样做一件事：暂时用“打印机剖面加纸张剖面”替换显示器剖面来渲染文件。你看到的不再是显示器的能力，而是墨与纸的链路能交出的颜色。屏幕色域装不下的地方，模拟会告诉你哪里被压缩、哪里被裁掉。

### 渲染意图

两种主要意图选一个。可感知：把整个超色域的颜色一起压缩，整体关系保住，饱和度略降。相对色度：色域内的颜色原样保留，超出的裁到纸最近的可再现色——白点跟着纸走。照片常用可感知，品牌色、印刷色准场景用相对色度。

### 预期落差

第一次软打样总会吓一跳：黑不够黑（纸的黑位低于屏幕峰值），亮部发闷（纸白点压着高光），鲜艳的红蓝变灰（色域外）。这些落差不是故障，是物理。软打样的价值恰在于此：在废掉一箱纸之前，先看清这些落差落在画面哪个位置。

{{figure:craft-soft-proof-02}}

### 何时必须软打样

四条红线：肤色（纸上的肤色偏移最刺眼）、深黑与暗部细节、高饱和的红蓝、大面积渐变（色带在纸上的显影比屏幕上明显）。客户交付前，关键图至少软打样一次。

### 练习环境

环境光调暗到接近展陈亮度，屏幕亮度降到 80 到 100 尼特，50% 视图看模拟。软打样后再打一张实体试印对比：模拟与实物的差距，就是下一次要调的曝光与饱和。

## English

Screens emit light; paper reflects it. A display's peak brightness is several times a paper's, and the paper's white is a different white. Soft proofing calculates that physical gap for you in advance.

How simulation works: soft proofing temporarily renders the file with the printer-plus-paper profile replacing the display profile. What you see is no longer what the monitor can do, but what the ink-and-paper chain can deliver. Where the screen gamut exceeds the print gamut, the simulation shows what gets compressed and what gets clipped.

Rendering intent picks one of two modes. Perceptual compresses every out-of-gamut colour together, preserving relationships at slightly reduced saturation. Relative colorimetric keeps in-gamut colours exact and clips out-of-gamut ones to the paper's nearest reproducible colour, with the white point following the paper. Photographs usually want perceptual; brand-accurate work wants relative colorimetric.

Expect the first proof to alarm you: blacks shallower than the screen's peak, highlights duller under the paper white point, vivid reds and blues turned grey outside gamut. None of it is malfunction — it is physics. The value of soft proofing is precisely this: seeing where those gaps land on your image before a whole box of paper is wasted.

Four red lines demand soft proofing: skin tones (shifts are most visible on skin), deep shadows and shadow detail, saturated reds and blues, and large gradients (banding develops on paper more than on screen). Soft proof every critical image before client delivery.

Set the practice environment: dim ambient light toward gallery levels, drop screen brightness to 80–100 cd/m², view the simulation at 50 percent. Then print one physical test and compare — the gap between simulation and paper is exactly what your next exposure and saturation decisions should adjust.
