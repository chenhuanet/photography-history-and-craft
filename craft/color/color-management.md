---
id: color-management
collection: color
site: photo
tier: A
title_zh: 色彩管理
title_en: Color Management
dek_zh: 色彩管理是让同一个红色在屏幕、纸张、投影仪上都是同一个红。
dek_en: Color management makes one red stay one red across screen, paper and projector.
difficulty: 进阶
hero: craft-color-management-01
hero_caption_zh: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri，《印刷商印记（1653）》，1653，维基共享资源。
hero_caption_en: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri, Nikolaes
  Heinsius the Elder, Poemata (Elzevier 1653), Druckermarke.jpg, 1653, Wikimedia Commons.
hero_credit: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri · Public
  domain · 维基共享资源
figures:
- id: craft-color-management-01
  kind: record
  record: craft-color-management-01
  caption_zh: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri，《印刷商印记（1653）》，1653，维基共享资源。
  caption_en: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri, Nikolaes
    Heinsius the Elder, Poemata (Elzevier 1653), Druckermarke.jpg, 1653, Wikimedia Commons.
  credit: Scanned by Aristeas (Roman Eisele). Book printed by the Officina Elseviriorum (Elzevier/Elsevier pri · Public domain
    · 维基共享资源
key_facts:
- zh: 色彩管理=特性文件+转换引擎：ICC 描述空间，CMM 做换算
  en: 'Color management is profiles plus engine: ICC describes, CMM converts'
- zh: 链路最短原则：拍摄-修图-输出用同一条链路
  en: 'Keep the chain short: capture, edit and output on one profile path'
- zh: 设备特性文件要定期校准，墨水纸张都影响输出
  en: 'Recalibrate regularly: ink and paper shift output too'
sources:
- title: Wikimedia Commons：Nikolaes Heinsius the Elder, Poemata (Elzevier 1653), Druckermarke.jpg
  url: https://commons.wikimedia.org/wiki/File:Nikolaes_Heinsius_the_Elder,_Poemata_(Elzevier_1653),_Druckermarke.jpg
- title: The Photography Book, Phaidon, 1997
related:
- type: color
  id: monitor-calibration
  title: 显示器校准
- type: color
  id: srgb-adobe
  title: sRGB 与 Adobe RGB
- type: color
  id: gamut
  title: 色域
review_status: ai_pre_review
updated: '2026-12-10'
---



## 中文

色彩管理的目标一句话：同一个红色，在相机屏幕、修图显示器、印刷品、投影仪上看起来是同一个红。实现手段是特性文件（ICC profile）：每种设备、每种色彩空间都有一份“方言词典”，描述自己的三原色与灰阶特性；色彩管理引擎（CMM）在设备间做翻译。

### 链路的三站

输入站（相机/扫描仪）：拍摄时嵌入 sRGB 或 Adobe RGB。处理站（修图软件）：在固定色彩空间里编辑，显示器先校准。输出站（打印机/印刷）：按纸张与墨水特性打印。三站各说各的方言，CMM 负责逐站翻译——链路越长，误差累积越多。

### 常见翻车点

最常见错误：修图软件把 sRGB 图片当作 Adobe RGB 显示，颜色发灰；或者打印机驱动做了双重转换，颜色过饱和。原则是“只转换一次”：从嵌入空间到输出空间，中途不重复翻译。

### 校准的周期

显示器每月校准一次，打印机换墨或换纸后重新打印校样。色彩管理不是一次性设置，是维护习惯。

## English

Color management has one goal: the same red looks like the same red on camera screen, editing display, print and projector. The mechanism is the ICC profile — a "dictionary" describing each device or colour space's primaries and grey behaviour — plus a conversion engine that translates between them.

The chain has three stations. Input: the camera embeds sRGB or Adobe RGB. Processing: edit in a fixed space on a calibrated display. Output: print against paper-and-ink profiles. Each station speaks a dialect; the engine translates station to station, and every extra hop accumulates error.

Classic failures: editing software misreading an sRGB file as Adobe RGB (washed-out colour), or a printer driver double-converting (oversaturated colour). The rule is convert once: embedded space to output space, no repeated translation.

Calibration is maintenance, not setup: display monthly, printer proofing after ink or paper changes.
