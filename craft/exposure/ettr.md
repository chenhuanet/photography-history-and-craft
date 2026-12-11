---
id: ettr
collection: exposure
site: photo
tier: A
title_zh: 向右曝光
title_en: Expose to the Right
dek_zh: 向右曝光：在不溢出的前提下把数据尽量往右推，暗部噪点最少。
dek_en: 'Expose to the right: push the data as far right as clipping allows for the cleanest shadows.'
difficulty: 进阶
hero: craft-ettr-01
hero_caption_zh: marsupium photography，《手持测光表实拍》，2011，维基共享资源。
hero_caption_en: marsupium photography, Jack and the light meter (5659601382).jpg, 2011, Wikimedia Commons.
hero_credit: marsupium photography · CC BY-SA 2.0 · 维基共享资源
figures:
- id: craft-ettr-02
  kind: record
  record: craft-ettr-02
  caption_zh: Raimond Spekking，《Gossen Sixtar 测光表》，2020，维基共享资源。
  caption_en: Raimond Spekking, Gossen Sixtar-7592.jpg, 2020, Wikimedia Commons.
  credit: Raimond Spekking · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: ETTR 的本质是信噪比：曝光越足，暗部信号越强
  en: 'ETTR is about signal-to-noise: more exposure strengthens shadow signal'
- zh: 直方图贴右缘但不碰壁是操作定义
  en: 'Operationally: histogram hard against the right edge, but not clipped'
- zh: 高光一旦溢出无法救回，所以宁欠勿爆
  en: Clipped highlights are unrecoverable, so err dark, not bright
sources:
- title: Wikimedia Commons：Jack and the light meter (5659601382).jpg
  url: https://commons.wikimedia.org/wiki/File:Jack_and_the_light_meter_(5659601382).jpg
- title: Wikimedia Commons：Gossen Sixtar-7592.jpg
  url: https://commons.wikimedia.org/wiki/File:Gossen_Sixtar-7592.jpg
related:
- type: exposure
  id: histogram-reading
  title: 读直方图
- type: exposure
  id: exposure-basics
  title: 曝光基础
- type: glossary
  id: spot-meter
  title: 点测光
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

向右曝光（Expose to the Right，ETTR）是数码摄影的曝光策略：在直方图不碰右缘的前提下，把整体曝光尽量推亮。原理很直接——传感器的噪声集中在暗部，曝光越足，暗部接收的光子越多，信噪比越高，后期压暗时噪点越少。

### 怎么操作

用手动挡或曝光补偿，让直方图主体贴近右缘但不堆积在边缘。观察取景器或回放直方图：右侧爬坡陡升、最右端留一条缝，就是对的。逆光与大光比场景不适用 ETTR，因为高光会先溢出。

### ETTR 与“宁欠勿爆”

两条原则看似矛盾，其实分工明确：ETTR 管的是数据分布，宁欠勿爆管的是高光安全。实操顺序是先看高光——高光不溢出前提下尽量推亮；如果推亮必爆高光，就回到测光值，接受暗部噪点稍多。

{{figure:craft-ettr-01}}

### 后期配合

ETTR 拍出的文件偏亮，后期要拉回正常亮度。这一步不损失质量——RAW 文件 14 位数据经得起 ±3EV 的拉拽。胶片时代没有 ETTR，因为反转片的肩部太脆；数码负片才是 ETTR 成立的前提。

## English

Expose to the right pushes overall exposure as far toward the right edge of the histogram as clipping allows. The principle is signal-to-noise: sensor noise concentrates in the shadows, and more exposure means more photons there, so shadow detail stays clean when the file is pulled back down.

Operate it in manual or with exposure compensation, watching that the histogram climbs steeply to the right without piling into the edge. In high-contrast scenes ETTR does not apply — highlights clip first, and clipped highlights cannot be recovered.

The two rules, ETTR and "expose dark rather than blow highlights", have separate jobs: ETTR governs data distribution, highlight safety governs the ceiling. Check highlights first; if pushing brighter would clip them, return to the metered value. ETTR files come out bright and are pulled back in post; RAW files tolerate several stops of correction without quality loss.
