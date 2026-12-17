---
id: srgb
collection: glossary
site: photo
tier: A
title_zh: sRGB
title_en: sRGB
dek_zh: 互联网默认的色彩空间：你拍的颜色能不能被别人正确看到，由它说了算。
dek_en: 'The internet''s default colour space: whether your colours survive depends on it.'
difficulty: 进阶
hero: craft-srgb-01
hero_caption_zh: Jacek Halicki，《2024 X-Rite ColorChecker Passport Photo 2 (1).jpg》，2024，维基共享资源。
hero_caption_en: Jacek Halicki, 2024 X-Rite ColorChecker Passport Photo 2 (1).jpg, 2024, Wikimedia Commons.
hero_credit: 维基共享资源 · CC BY-SA 4.0
figures:
- id: craft-srgb-01
  kind: record
  record: craft-srgb-01
  caption_zh: Jacek Halicki，《2024 X-Rite ColorChecker Passport Photo 2 (1).jpg》，2024，维基共享资源。
  caption_en: Jacek Halicki, 2024 X-Rite ColorChecker Passport Photo 2 (1).jpg, 2024, Wikimedia Commons.
  credit: 维基共享资源 · CC BY-SA 4.0
- id: craft-srgb-02
  kind: record
  record: craft-srgb-02
  caption_zh: Wolfgang Lonien from Moerfelden-Walldorf, Germany，《X-Rite ColorChecker Passport (detail).jpg》，2013，维基共享资源。
  caption_en: Wolfgang Lonien from Moerfelden-Walldorf, Germany, X-Rite ColorChecker Passport (detail).jpg,
    2013, Wikimedia Commons.
  credit: 维基共享资源 · CC BY-SA 2.0
key_facts:
- zh: sRGB 由惠普与微软在 1996 年制定，覆盖约 NTSC 色域的 72%
  en: sRGB was defined by HP and Microsoft in 1996, covering about 72% of the NTSC gamut
- zh: 不嵌配置的 JPEG 会被浏览器当作 sRGB 解释，颜色由不得你
  en: A JPEG without an embedded profile is read as sRGB by browsers
- zh: AdobeRGB 色域更宽，直接上传网络会发灰，必须先转 sRGB
  en: AdobeRGB is wider; uploaded as-is it looks washed out and must be converted
sources:
- title: 馆藏对象页：ColorChecker Passport 色卡
  url: https://commons.wikimedia.org/wiki/File:2024_X-Rite_ColorChecker_Passport_Photo_2_(1).jpg
- title: 馆藏对象页：ColorChecker 试拍细部
  url: https://commons.wikimedia.org/wiki/File:X-Rite_ColorChecker_Passport_(detail).jpg
related:
- type: glossary
  id: color-space
  title: 色彩空间
- type: glossary
  id: icc-profile
  title: ICC 配置
- type: glossary
  id: gamut
  title: 色域
- type: glossary
  id: color-checker
  title: 色卡
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

sRGB 是 1996 年由惠普和微软共同制定的标准色彩空间，目标是让不同厂商的显示器、打印机和浏览器看到同一份颜色。它覆盖了 NTSC 色域约 72%，比 AdobeRGB 窄，但赢在通用：Windows、浏览器、绝大多数相机默认都认它。对拍照的人来说，sRGB 是"交付标准"——照片最终在哪里被看，就决定了该用什么空间。

### 怎么用自己的色彩空间

相机里选 sRGB，JPEG 直出就是为屏幕准备的。RAW 没有这个问题，白平衡和色彩空间都是元数据，导出时再定。要出印刷品，用 AdobeRGB 或 ProPhoto RGB 保留更多青色和绿色，导出前再转 sRGB 或直接交印刷厂的配置。关键动作：发网络前确认文件嵌入的是 sRGB 配置。

### 不嵌配置会发生什么

浏览器和社交平台的默认行为是把"没有配置文件的图"按 sRGB 解释。一张 AdobeRGB 的图如果不转换就上传，颜色会被按 sRGB 重新解读，结果发灰发淡——不是平台bug，是色彩管理断链。识别方法：看文件属性里的色彩配置字段。

### 怎么校

用标准色卡（如 ColorChecker）在同一光源下拍一张，软件里对色块生成修正配置，比凭感觉调白平衡可靠得多。色卡二十多个色块里，中灰排和肤色排最有诊断价值。

{{figure:craft-srgb-02}}

### 延伸讲解

「sRGB」是摄影全科课程的速查词条（srgb）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「sRGB」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「sRGB」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「sRGB」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

## English
The default colour space of the web: a standard defined in 1996 by Hewlett-Packard and Microsoft so that displays, printers and browsers read one colour from another, covering about 72 percent of the NTSC gamut - narrower than AdobeRGB, universal in exchange. Windows, browsers and most cameras assume it, which makes sRGB the delivery standard. Shoot JPEG in it; RAW carries white balance and colour space only as metadata, decided at export. Print work keeps AdobeRGB or ProPhoto RGB for more cyan and green until export. A file without an embedded profile gets read as sRGB by default, so an unconverted AdobeRGB image turns flat - a broken colour chain, not a bug; check the colour profile field in file properties. Calibration: shoot a ColorChecker in the same light and build a correction profile from the patches.

### Extended note

srgb is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using srgb: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around srgb include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect srgb with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
