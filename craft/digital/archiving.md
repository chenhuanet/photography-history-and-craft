---
id: archiving
collection: digital
site: photo
tier: A
title_zh: 数字存档
title_en: Archiving
dek_zh: 存档是与时间对赌：纸张能撑百年，硬盘只有五年。
dek_en: 'Archiving is a fight against time: paper lasts a century, a drive lasts five years.'
difficulty: 进阶
hero: craft-archiving-01
hero_caption_zh: Maggie Jones，《伦敦博物馆库房》，2011，维基共享资源。
hero_caption_en: Maggie Jones, General view of the box storage area, London Museum Stores.jpg, 2011, Wikimedia
  Commons.
hero_credit: Maggie Jones · Public domain · 维基共享资源
figures:
- id: craft-archiving-02
  kind: record
  record: craft-archiving-02
  caption_zh: Unknown author Unknown author . Antonio Gramsci，《档案文献与照片》，1938，维基共享资源。
  caption_en: Unknown author Unknown author . Antonio Gramsci, Antonio Gramsci - Archive documents and
    photos.jpg, 1938, Wikimedia Commons.
  credit: Unknown author Unknown author . Antonio Gramsci · Public domain · 维基共享资源
key_facts:
- zh: 两份异地副本加校验值：存档完整性的底线
  en: Two copies in different locations plus checksums are the baseline of archival integrity
- zh: 介质每三到五年迁移一次：格式过时比介质老化更快
  en: Migrate media every three to five years; formats age faster than media
- zh: 保存副本用 TIFF/PNG，浏览副本用 JPEG：两者分开
  en: Keep archival TIFF/PNG for preservation and JPEG for access
sources:
- title: Wikimedia Commons：General view of the box storage area, London Museum Stores.jpg
  url: https://commons.wikimedia.org/wiki/File:General_view_of_the_box_storage_area,_London_Museum_Stores.jpg
- title: Wikimedia Commons：Antonio Gramsci - Archive documents and photos.jpg
  url: https://commons.wikimedia.org/wiki/File:Antonio_Gramsci_-_Archive_documents_and_photos.jpg
related:
- type: digital
  id: backup-321
  title: 三二一备份
- type: digital
  id: cataloguing
  title: 图库编目
- type: glossary
  id: tiff
  title: TIFF
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

数字存档的核心一句话：假设任何一份副本都会丢。纸质照片在合适温湿度下能撑百年，硬盘会出坏道、SSD 长期断电会漏电、光盘会氧化。答案不是买更贵的介质，而是建冗余与例程。

### 3-2-1 与校验值

三份副本、两种介质、一份异地，这是备份的底线。但备份不等于存档：存档还要加校验值（SHA-256 等），确认文件没有悄悄变化。每年跑一次校验，与上次的记录比对，不一致就说明介质在退化或传输出了错，要立刻修复。

### 介质迁移

磁介质与光介质以三到五年为周期退化，而格式过时比介质老化更快：软盘→光盘→DVD→USB→云。每隔几年要把档案迁移到当期的介质与格式。迁移的第一步不是拷贝，而是完整读取旧介质并校验。

### 保存副本与浏览副本

保存副本用无损轻量格式（TIFF、PNG 或带元数据的 raw），浏览副本用 JPEG 快速预览。两者分开：永远不要直接在保存副本上编辑。每个文件都要带元数据（作者、日期、地点、版权），因为元数据是未来找文件的索引。

{{figure:craft-archiving-02}}

### 环境与纪律

实体档案怕光、怕潮、怕酸；数字档案怕单点故障与遗忘。把存档例程固定进日历：季度校验备份、年度评估迁移、新介质出现就加一份副本。存档不是一次性工程，是习惯。

## English

Digital archiving starts from one assumption: any single copy will be lost. Paper photographs last a century under stable temperature and humidity; drives develop bad sectors, SSDs leak charge when unpowered for years, discs oxidize. The answer is not better media but redundancy and routine.

Three copies, two media types, one offsite is the backup baseline; archiving adds checksums (e.g. SHA-256) to detect silent corruption. Verify yearly against previous values; a mismatch means degraded media or a transfer error and must be repaired at once.

Migrate every three to five years — formats age faster than media. Migration starts with a full read and checksum verification of the old media, not a blind copy. Keep preservation copies in lossless TIFF/PNG and access copies in JPEG; never edit a preservation copy. Attach author, date, place and rights metadata to every file, because metadata is the index that finds files years later.

Archiving is not a project but a habit: quarterly verification, annual migration review, and a new copy whenever new media appears.
