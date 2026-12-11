---
id: file-naming
collection: digital
site: photo
tier: A
title_zh: 文件命名
title_en: File Naming
dek_zh: 文件名是最便宜的元数据：它跟着文件到处走，不需要软件就能读。
dek_en: 'A file name is the cheapest metadata: it travels with the file and needs no software to read.'
difficulty: 入门
hero: craft-file-naming-01
hero_caption_zh: Luke Chesser lukechesser，《桌面工作区》，2014，维基共享资源。
hero_caption_en: Luke Chesser lukechesser, Desk Setup (Unsplash).jpg, 2014, Wikimedia Commons.
hero_credit: Luke Chesser lukechesser · CC0 · 维基共享资源
figures:
- id: craft-file-naming-02
  kind: record
  record: craft-file-naming-02
  caption_zh: Jeff Sheldon ugmonk，《俯拍工作区》，2017，维基共享资源。
  caption_en: Jeff Sheldon ugmonk, Overhead desktop workspace (Unsplash).jpg, 2017, Wikimedia Commons.
  credit: Jeff Sheldon ugmonk · CC0 · 维基共享资源
key_facts:
- zh: 可排序命名：日期在前用 YYYYMMDD，自然序即时间序
  en: 'Sortable names: YYYYMMDD first puts files in time order'
- zh: 避免空格与特殊字符：跨系统与传输的麻烦之源
  en: Avoid spaces and special characters across systems
- zh: 命名约定要写下来：共识比约定本身重要
  en: Write the convention down; shared understanding beats the rule itself
sources:
- title: Wikimedia Commons：Desk Setup (Unsplash).jpg
  url: https://commons.wikimedia.org/wiki/File:Desk_Setup_(Unsplash).jpg
- title: Wikimedia Commons：Overhead desktop workspace (Unsplash).jpg
  url: https://commons.wikimedia.org/wiki/File:Overhead_desktop_workspace_(Unsplash).jpg
related:
- type: digital
  id: cataloguing
  title: 图库编目
- type: digital
  id: metadata
  title: 元数据
- type: digital
  id: raw-workflow
  title: RAW 流程
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

文件命名的成本是零，收益是长期。一个好名字让你一眼认出文件的日期、主题与版本；一个坏名字让你每次都要打开文件或者靠记忆。命名约定是照片管理链条里成本最低的一环。

### 可排序性

把最重要的排序字段放在最前。日期在前（YYYYMMDD），文件自然按时间排好；然后主题、然后序号：20261003_tokyo_street_012.jpg。序号用两到三位，保证 009 与 010 排序正确。系列拍摄加卷号在序号前，防止跨卷乱序。

### 字符纪律

只用小写字母、数字、下划线或连字符。空格在 URL 里变成 %20，给网页发布埋雷；中文与特殊字符在跨系统传输时乱码；大写与小写在某些服务器上大小写敏感混用。版本号用 v02、v03，永远不用“final”“really-final”——后者一定会错。

### 约定文档

个人工作，把约定写进备忘录；团队工作，写进入职文档。约定的要点是三件事：字段顺序、分隔符、日期格式。约定不是越多越好——每多一个字段，就多一个要填的东西、一个可能错的环节。

{{figure:craft-file-naming-02}}

### 迁移成本

改名是图库管理里最贵的操作：所有引用（Lightroom 目录、链接、元数据）都可能断。所以约定要在大规模拍摄前定好，而不是拍完之后。真要改，用软件的批量重命名并同步更新引用，不要手改单个文件。

## English

A file name costs nothing and pays for years. A good name reveals date, subject and version at a glance; a bad one forces you to open the file or trust memory. Naming is the cheapest link in the whole photo-management chain.

Put the most important sort field first. A leading date (YYYYMMDD) orders files chronologically by itself; then subject, then serial: 20261003_tokyo_street_012.jpg. Keep serials two or three digits so 009 sorts before 010, and add a roll number for series work so cross-roll order never scrambles.

Use only lowercase letters, digits, underscores or hyphens. Spaces become %20 in URLs and break web publishing; non-ASCII characters mojibake across systems; mixed case collides on case-sensitive servers. Number versions v02, v03 — never "final" or "really-final," which is always wrong.

Write the convention down. For solo work, a note; for teams, an onboarding doc. Fix three things: field order, separator, date format. More fields are not better — each one is another thing to fill and another thing to get wrong.

Renaming is the costliest operation in library management: catalogues, links and metadata references all break. Settle the convention before mass shooting. If you must change, use batch rename with reference updates — never hand-edit one by one.
