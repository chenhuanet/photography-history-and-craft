---
id: output-sharpening
collection: printing
site: photo
tier: A
title_zh: 输出锐化
title_en: Output Sharpening
dek_zh: 锐化按输出定：屏幕上刚好的一张，印到纸上一定过锐。
dek_en: 'Sharpen for the output: what looks right on screen always prints over-sharp.'
difficulty: 进阶
hero: craft-output-sharpening-01
hero_caption_zh: Franz van Duns，《白羽羽轴微距》，2021，维基共享资源。
hero_caption_en: Franz van Duns, Detail of white dove feather - rhachis with gap between barbs - DSG2101-1
  - 2021-04-04 (magnification ratio 3x - HiRes).jpg, 2021, Wikimedia Commons.
hero_credit: Franz van Duns · CC BY-SA 4.0 · 维基共享资源
figures:
- id: craft-output-sharpening-02
  kind: record
  record: craft-output-sharpening-02
  caption_zh: AswinMaheswaran，《花苞上的蚂蚁微距》，2025，维基共享资源。
  caption_en: AswinMaheswaran, Macro photograph of an ant foraging on a flower bud.jpg, 2025, Wikimedia
    Commons.
  credit: AswinMaheswaran · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: 先缩放到输出尺寸再锐化：量随尺寸与视距变化
  en: Resize to output dimensions first; the amount tracks size and viewing distance
- zh: 哑光纸要比光面纸锐得多：墨点扩散会吃掉一部分锐度
  en: 'Matte paper needs far more sharpening than glossy: ink spread eats sharpness'
- zh: 光晕是过锐的信号：屏幕看 100% 视图，纸面看试印
  en: 'Halos mean over-sharpening: check at 100% on screen, confirm on a test print'
sources:
- title: Wikimedia Commons：Detail of white dove feather - rhachis with gap between barbs - DSG2101-1 -
    2021-04-04 (magnification ratio 3x - HiRes).jpg
  url: https://commons.wikimedia.org/wiki/File:Detail_of_white_dove_feather_-_rhachis_with_gap_between_barbs_-_DSG2101-1_-_2021-04-04_(magnification_ratio_3x_-_HiRes).jpg
- title: Wikimedia Commons：Macro photograph of an ant foraging on a flower bud.jpg
  url: https://commons.wikimedia.org/wiki/File:Macro_photograph_of_an_ant_foraging_on_a_flower_bud.jpg
related:
- type: glossary
  id: unsharp-mask
  title: USM 锐化
- type: glossary
  id: sharpness
  title: 锐度
- type: printing
  id: test-print
  title: 试印
- type: printing
  id: paper-choice
  title: 相纸选择
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

屏幕上的照片是发光的，纸上的照片是反光的。同一个锐化量在两种载体上是两种效果：屏幕上提神的边缘，落到纸上会变成一圈脏白的轮廓。

### 屏幕与纸的差别

屏幕锐化是给人眼看的最后修饰，纸面锐化要对抗三件事：墨点扩散（尤其哑光纸）、纸张吸墨导致的边缘发虚、以及观看距离带来的细节衰减。所以输出锐化永远在缩放到目标尺寸之后做，而不是之前——先锐化再缩放，等于把量算错了对象。

### 按尺寸给量

小尺寸近看（相册、小幅摆台）：锐化量最小，半径 0.5 像素以内。中大幅近看：量中等，半径 1 到 2 像素。海报级远看：可以更狠，因为观看距离把颗粒与光晕都藏起来了。拿不准就从轻开始，打印出来再加。

### 光晕的警告

过锐的边缘会浮出一圈亮晕，白底画面上尤其显眼。检查两步：屏幕上看 100% 视图的边缘，纸面看试印的边缘。光晕一旦出现，降量重来，没有补救——锐化是破坏性操作。

{{figure:craft-output-sharpening-02}}

### 顺序固定下来

全局缩放 → 按输出锐化 → 局部微调（眼睛、边缘主体）→ 再全局轻锐。把这套顺序写进导出预设，每次输出执行同一套动作。锐化的最后一条纪律：锐化救不了失焦，失焦的图放大印只会更糟。

## English

On screen a photograph glows; on paper it reflects. The same sharpening amount is two different effects: edges that pop on a display become dirty white contours once ink sits in paper fiber.

Screen sharpening is the final cosmetic for human eyes. Print sharpening must fight three things: ink spread (especially on matte paper), edge softness from ink absorption, and detail falloff at viewing distance. So output sharpening always happens after resizing to target dimensions, never before — sharpen then downscale computes the amount against the wrong object.

Amounts by size. Small work viewed close (albums, tabletop frames): minimal sharpening, radius under 0.5 px. Mid-size and large viewed close: medium amount, radius 1–2 px. Poster distance: bolder, because viewing distance hides grain and halos. When unsure, start light and add on the test print.

Halos are the warning. Over-sharpened edges float a bright ring, obvious on light backgrounds. Check twice: at 100% on screen, and on the printed test. Once halos appear, dial back and redo — sharpening is destructive; there is no cure.

Fix the order: global resize, output sharpening, local refinement (eyes, key edges), then a light global pass. Save this sequence into your export presets so every output runs the same moves. One last discipline: sharpening cannot rescue missed focus — an out-of-focus frame only prints worse when enlarged.
