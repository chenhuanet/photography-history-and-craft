---
id: print-resolution
collection: printing
site: photo
tier: A
title_zh: 输出分辨率
title_en: Print Resolution
dek_zh: 分辨率跟着视距走：300 不是铁律，放大也不是原罪。
dek_en: 'Resolution follows viewing distance: 300 ppi is not a law, and enlarging is not a sin.'
difficulty: 入门
hero: craft-print-resolution-01
hero_caption_zh: Harris & Ewing, photographer，《雕刻印刷局的圣诞加班》，1939，维基共享资源。
hero_caption_en: Harris & Ewing, photographer, Christmas 'spirits' rush hits Bureau of Engraving and Printing.
  Washington, D.C., Nov. 8. In anticipation of an unusual Christmas 'spirits' rush, the U.S. Bureau of
  Engraving and Printing is LCCN2016876575.jpg, 1939, Wikimedia Commons.
hero_credit: Harris & Ewing, photographer · Public domain · 维基共享资源
figures:
- id: craft-print-resolution-02
  kind: record
  record: craft-print-resolution-02
  caption_zh: Harris & Ewing Collection，《明信片印刷机》，1905，维基共享资源。
  caption_en: Harris & Ewing Collection, Gov't. Printing Office, postal card printing machine LOC hec.14451.jpg,
    1905, Wikimedia Commons.
  credit: Harris & Ewing Collection · Public domain · 维基共享资源
key_facts:
- zh: 视距定 ppi：相册近看要 300 以上，海报远看 150 就够
  en: 'Viewing distance sets ppi: albums viewed close want 300+, posters seen from afar take 150'
- zh: 放大的代价是观看距离变远，不是像素不够
  en: 'Enlarging trades viewing distance, not pixels: bigger prints get seen from farther away'
- zh: 原生像素是硬约束：先数清像素，再决定放多大
  en: 'Native pixels are the hard constraint: count them before deciding the print size'
sources:
- title: Wikimedia Commons：Christmas 'spirits' rush hits Bureau of Engraving and Printing. Washington,
    D.C., Nov. 8. In anticipation of an unusual Christmas 'spirits' rush, the U.S. Bureau of Engraving
    and Printing is LCCN2016876575.jpg
  url: https://commons.wikimedia.org/wiki/File:Christmas_%27spirits%27_rush_hits_Bureau_of_Engraving_and_Printing._Washington,_D.C.,_Nov._8._In_anticipation_of_an_unusual_Christmas_%27spirits%27_rush,_the_U.S._Bureau_of_Engraving_and_Printing_is_LCCN2016876575.jpg
- title: Wikimedia Commons：Gov't. Printing Office, postal card printing machine LOC hec.14451.jpg
  url: https://commons.wikimedia.org/wiki/File:Gov%27t._Printing_Office,_postal_card_printing_machine_LOC_hec.14451.jpg
related:
- type: printing
  id: output-sharpening
  title: 输出锐化
- type: printing
  id: inkjet
  title: 艺术微喷
- type: glossary
  id: resolution
  title: 分辨率
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

买打印机的人几乎都问过同一个问题：到底要多少像素才够印？答案不在打印机说明书里，在观众站多远。

### 视距决定 ppi

ppi 是每英寸像素数。它该多大，取决于眼睛离照片多远：相册摆在桌上半米内看，要 250 到 300；墙面作品一臂距离（一米左右），150 到 200 足够；海报在三米外看，100 上下也看不出颗粒。距离每翻一倍，需要的 ppi 大约减半——这是光学规律，不是厂商话术。

### 300 不是铁律

“300 ppi”来自印刷与近距离观看的经验，被到处抄成了铁律。大幅输出恰恰相反：画幅越大，观众站得越远，ppi 反而可以越低。一张两米的风景印到 150 ppi，远看比小图 300 ppi 更有气势。反过来，小尺寸近看的作品，ppi 低于 240 就露馅。

### 放大的代价

放大的真实代价有两样：插值软件虚构的细节是软的，边缘发糊；同时把噪点一起放大。所以放大前先做两件事——用原生像素够得着的最大尺寸做基准，再决定要不要软件放大；放大的幅度超过一倍半时，先做降噪与锐化的预案。

### 尺寸怎么算

一笔账记牢：2,400 万像素（6000×4000）在 300 ppi 下印 50×33 厘米，在 150 ppi 下印 100×67 厘米。差一倍尺寸，只差一倍视距。先问观众站哪，再算纸多大，最后才看文件够不够。

{{figure:craft-print-resolution-02}}

### 顺序别反

先定观看场景，再定输出尺寸，再算所需像素，最后才谈插值。顺序反了——拿着文件问能印多大——就会被人云亦云的“越大越好”带进低质量放大。

## English

Nearly everyone who buys a printer asks the same question: how many pixels do I need? The answer is not in the manual; it is in how far the viewer stands.

Viewing distance sets ppi. Pixels per inch should match distance: an album on a table, seen within half a metre, wants 250–300; a wall print at arm's length takes 150–200; a poster read from three metres away looks clean even near 100. Every doubling of distance roughly halves the ppi you need — optics, not marketing.

300 is not a law. The "300 ppi" dogma comes from print media viewed up close and gets copied everywhere as gospel. Large output works the other way round: the bigger the print, the farther the viewer, the lower the ppi can go. A two-metre landscape at 150 ppi reads more imposing from across a room than a small file at 300. For small work viewed closely, below 240 shows.

The real price of enlarging: software-invented detail is soft, edges blur, and noise gets magnified along with the image. So before enlarging, do two things — establish the largest size your native pixels support, then decide whether software upscaling is needed at all; beyond 150 percent magnification, plan denoise and sharpening first.

Keep one calculation in mind: 24 megapixels (6000×4000) prints 50×33 cm at 300 ppi, and 100×67 cm at 150 ppi. Twice the size costs only twice the distance. Ask where the viewer stands, then pick the paper, then check the file.

Never reverse the order. Start from the viewing scenario, fix the output size, compute the pixels needed, and only then discuss interpolation. Flip it — "how big can this file print?" — and the folklore of "bigger is always better" will drag you into low-quality enlargement.
