---
id: tiff
collection: glossary
site: photo
tier: A
title_zh: TIFF
title_en: TIFF
dek_zh: 无损、带标签、适合印刷与存档的位图格式：大、稳、通用。
dek_en: 'Lossless, tag-based and archive-friendly: big, steady, universal.'
difficulty: 入门
figures:
- id: tiff-diagram
  kind: diagram
  src: /assets/diagrams/pixel-scale.svg
  caption_zh: 示意图：像素是图像的最小单位，TIFF 把每个像素的颜色原样存下，不丢数据。非历史照片，用于说明概念。
  caption_en: 'Diagram: pixels are the smallest units of an image; TIFF stores each pixel''s colour as-is.
    Not a historical photograph.'
  credit: 本站绘制 · 示意图
key_facts:
- zh: TIFF 由 Aldus 与 Microsoft 于 1986 年为桌面出版开发
  en: TIFF was developed by Aldus and Microsoft in 1986 for desktop publishing
- zh: 标签式结构：缩略图、ICC 配置、多页都能塞进一个文件
  en: Its tag structure can hold thumbnails, ICC profiles and even multiple pages
- zh: 4500 万像素 8 位 RGB 的 TIFF 超过 130MB，这是“无损”的代价
  en: A 45MP 8-bit RGB TIFF exceeds 130MB; that is the price of lossless
sources: []
related:
- type: glossary
  id: dng
  title: DNG
- type: glossary
  id: jpeg
  title: JPEG
- type: glossary
  id: bit-depth
  title: 位深
- type: glossary
  id: raw
  title: RAW
review_status: ai_pre_review
updated: '2026-12-10'
---

## 中文

TIFF（Tagged Image File Format）是标签式位图格式：图像数据按"标签"组织，分辨率、位深、色彩配置、甚至缩略图都写进文件里。1986 年由 Aldus 和 Microsoft 为桌面出版开发，目标是让排版软件读到一致的图片。它无损（或用 LZW 无损压缩），因此印刷、存档、医学影像都认它。

### 什么时候用

三个场景：一，RAW 导出后的中间文件——给修图软件留最大信息量；二，印刷交付——印刷厂通常要 TIFF 或带 ICC 配置的等效格式；三，长期存档——TIFF 6.0 规范公开、无专利费、几十年来软件都能读。8 位还是 16 位：修图过程用 16 位保层次，交付用 8 位省空间。

### 常见错误

最大的错误是拿 TIFF 当传输格式：一封邮件、一次上传，几十上百兆的文件谁都受不了。网上发照片用 JPEG 或 WebP，TIFF 只留在本地和印刷链。第二个错误是"存档=安全"：TIFF 无损不代表安全，文件会坏、磁盘会死，存档要配校验和与多副本。第三个是忽视变体：TIFF 规范允许厂商自定义标签，老软件读新软件写的文件可能报错，跨软件流转时选"基线 TIFF"最稳。

### 一个数字

一张 4500 万像素、8 位 RGB 的 TIFF 约 130MB；16 位约 260MB。这是无损的代价，也是它存在的理由：每一个像素都还在。

{{figure:tiff-diagram}}

### 延伸讲解

「TIFF」是摄影全科课程的速查词条（tiff）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「TIFF」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「TIFF」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「TIFF」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

## English
A lossless format for print and archive: Tagged Image File Format stores resolution, bit depth, colour profile and even a thumbnail as tagged records. Developed in 1986 by Aldus and Microsoft for desktop publishing, it is lossless - or LZW-compressed losslessly - so print, archives and medical imaging accept it. Use it as the working file after a RAW export, for print delivery (usually TIFF or an equivalent with an ICC profile), and for long-term storage: the 6.0 specification is public, royalty-free and readable for decades. Work in 16 bit, deliver in 8. Never treat TIFF as a transfer format - a 45-megapixel file runs to roughly 130 MB at 8 bit, 260 at 16; that cost is also its reason for being: every pixel is still there. Lossless is not safe: keep checksums and copies. For cross-software flows pick baseline TIFF, since vendor tags can trip older readers.

### Extended note

tiff is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using tiff: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around tiff include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect tiff with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
