---
id: metadata
collection: digital
site: photo
tier: A
title_zh: 元数据
title_en: Metadata
dek_zh: 元数据是文件的身份档案：谁、何时、何地、何条件，全写在文件头里。
dek_en: 'Metadata is a file''s identity paper: who, when, where and how — all written into the header.'
difficulty: 入门
hero: craft-metadata-01
hero_caption_zh: Alistair Paterson from Dunedin, New Zealand，《索尼 Cyber-shot DSC-S650》，2010，维基共享资源。
hero_caption_en: Alistair Paterson from Dunedin, New Zealand, Sony Cyber-shot DSC-S650 face 2010-09-13.jpg,
  2010, Wikimedia Commons.
hero_credit: Alistair Paterson from Dunedin, New Zealand · CC BY-SA 2.0 · 维基共享资源
figures:
- id: craft-metadata-02
  kind: record
  record: craft-metadata-02
  caption_zh: Edward Xuereb，《TFT 屏幕特写》，2008，维基共享资源。
  caption_en: Edward Xuereb, LCD TFT Screen Closeup.jpg, 2008, Wikimedia Commons.
  credit: Edward Xuereb · Public domain · 维基共享资源
key_facts:
- zh: EXIF 记拍摄参数，IPTC/XMP 记描述信息：两套系统各司其职
  en: EXIF carries capture data; IPTC/XMP carry descriptive data
- zh: GPS 信息是隐私：发布前决定要不要去
  en: 'GPS is privacy: strip it before publishing if you choose'
- zh: 元数据会丢：部分平台上传时剥离，重要信息也写进文件名
  en: Some platforms strip metadata on upload — keep key info in the file name
sources:
- title: Wikimedia Commons：Sony Cyber-shot DSC-S650 face 2010-09-13.jpg
  url: https://commons.wikimedia.org/wiki/File:Sony_Cyber-shot_DSC-S650_face_2010-09-13.jpg
- title: Wikimedia Commons：LCD TFT Screen Closeup.jpg
  url: https://commons.wikimedia.org/wiki/File:LCD_TFT_Screen_Closeup.jpg
related:
- type: digital
  id: cataloguing
  title: 图库编目
- type: digital
  id: file-naming
  title: 文件命名
- type: digital
  id: archiving
  title: 数字存档
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

一张没有元数据的照片像一本没有版权页的书。EXIF 记录拍摄瞬间的参数（快门、光圈、ISO、焦距、镜头、日期时间）；IPTC 与 XMP 记录描述信息（标题、说明、关键词、版权、创作者）。两者都写在文件里，不依赖任何平台。

### 三类元数据

EXIF 由相机自动生成，手动修改无意义且可能破坏签名校验。IPTC/XMP 由摄影者写入：标题、描述、关键词、署名、权利声明。软件里可以批量写入几百个文件；导出后跟着文件走到任何系统。边车文件（.xmp）适合 RAW 工作流——元数据单独存放，不动原片。

### 隐私与发布

EXIF 的 GPS 字段记录拍摄地点。发布原片前决定去留：新闻纪实里位置信息可能涉及隐私与安全；家庭照片通常无所谓。很多平台上传时剥离元数据——这既是隐私保护也是版权风险：剥掉后权利信息就没了。

### 保存策略

元数据是存档的一部分：存档时把 XMP 与原片一起导出；编目时把关键词写进 IPTC 字段，软件才能搜到。不要依赖记忆或零散笔记——把信息写进文件本身。文件会被复制、移动、转手，元数据跟着走。

{{figure:craft-metadata-02}}

### 检查习惯

批量导出或传输后，抽查元数据是否还在。一些云转码、压缩工具与旧软件会悄悄剥离 XMP。把“检查元数据”做成流程里的一步，比事后发现版权信息丢失可靠。

## English

A photo without metadata is a book without a colophon. EXIF records capture parameters — shutter, aperture, ISO, focal length, lens, timestamp. IPTC and XMP carry descriptive data: title, caption, keywords, credit, rights. Both live inside the file and travel with it to any system.

EXIF is written automatically by the camera; editing it by hand is meaningless and can break signatures. IPTC/XMP is written by the photographer and can be batch-applied to hundreds of files in software. Sidecar .xmp files suit RAW workflows: metadata stays separate and never touches the original.

EXIF's GPS fields record where a shot was made. Decide before publishing originals: location data can raise privacy or safety issues in documentary work, and is usually unnecessary for family photos. Many platforms strip metadata on upload — that protects privacy but also erases rights information.

Metadata is part of the archive: export XMP alongside originals, and write keywords into IPTC so software can search them. Do not trust memory or scattered notes — write information into the file itself, because files get copied and moved while metadata travels along.

After batch export or transfer, spot-check that metadata survived. Some cloud conversions and old tools silently drop XMP. Making "check metadata" a process step beats discovering lost rights information afterwards.
