---
id: backup-321
collection: digital
site: photo
tier: A
title_zh: 三二一备份
title_en: Backup 321
dek_zh: 3-2-1 原则听起来像口号，它是防全灭的最低成本结构。
dek_en: 3-2-1 sounds like a slogan; it is the minimum cost structure against total loss.
difficulty: 入门
hero: craft-backup-321-01
hero_caption_zh: Evan-Amos，《外接机械硬盘》，2010，维基共享资源。
hero_caption_en: Evan-Amos, USB-Hard-Drive.jpg, 2010, Wikimedia Commons.
hero_credit: Evan-Amos · Public domain · 维基共享资源
figures:
- id: craft-backup-321-02
  kind: record
  record: craft-backup-321-02
  caption_zh: Hämmerle S，《网络存储设备（NAS）》，2007，维基共享资源。
  caption_en: Hämmerle S, Network Attached Storage.jpg, 2007, Wikimedia Commons.
  credit: Hämmerle S · CC BY-SA 2.5 · 维基共享资源
key_facts:
- zh: 三份副本、两种介质、一份异地：三个条件缺一不可
  en: Three copies, two media types, one offsite — none is optional
- zh: 备份解决丢失，存档解决退化：两者不能混谈
  en: Backup fights loss; archiving fights decay
- zh: 没演练过恢复的备份只是心理安慰
  en: A backup you have never restored from is reassurance, not protection
sources:
- title: Wikimedia Commons：USB-Hard-Drive.jpg
  url: https://commons.wikimedia.org/wiki/File:USB-Hard-Drive.jpg
- title: Wikimedia Commons：Network Attached Storage.jpg
  url: https://commons.wikimedia.org/wiki/File:Network_Attached_Storage.jpg
related:
- type: digital
  id: archiving
  title: 数字存档
- type: digital
  id: file-naming
  title: 文件命名
- type: gear
  id: memory-cards
  title: 存储卡
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

3-2-1 原则：数据保留三份副本，落在两种不同介质上，其中一份放在异地。它不复杂，但覆盖了大多数全灭场景：误删、硬件故障、被盗、火灾、勒索软件。

### 为什么是两种介质

三份副本全用同品牌同批次的硬盘，一次电涌或一批坏盘就能让它们一起失效。两种介质（如外置硬盘+NAS，或硬盘+光盘/云）意味着不同的故障模式。冗余的本质不是数量，是失效的独立性。

### 为什么是一份异地

火灾、水浸、盗窃都作用于同一个地点。异地副本可以是亲友家、保险箱或云存储。云是最省心的异地，但注意：云存的是你的副本，账号与双重验证也是备份的一部分——账号丢了，异地副本一样形同虚设。

### 演练恢复

最常被忽略的一步：从没演练过恢复。备份的价值只有在“能从某个日期拉回一套完整文件”时才被证明。建议季度演练：随机挑一个文件夹，从备份恢复，校验校验值与文件能否打开。没恢复过的备份只是心理安慰。

{{figure:craft-backup-321-02}}

### 自动化

手动备份靠记得，记得总会忘。用软件自动化：系统盘用时间机器/文件历史，指定文件夹用同步工具，NAS 用定时任务 rsync。自动化不是奢侈品，是原则能成立的前提。

## English

The 3-2-1 rule: three copies of data, on two different media types, one kept offsite. It is simple but covers most total-loss scenarios — accidental deletion, hardware failure, theft, fire, ransomware.

Two media types matter because three drives of the same brand and batch can fail together from one power surge or bad batch. Redundancy means independent failure modes, not mere quantity.

One offsite copy survives fire, flood and theft, which act on a single location. It can be a relative's house, a safe deposit box or cloud storage. Cloud is the easiest offsite, but the account and two-factor authentication are part of the backup: lose account access and the offsite copy is gone too.

The most overlooked step is restoration drills. A backup's value is proven only when you can pull a complete folder set from a given date. Drill quarterly: restore a random folder, verify checksums, open files. An untested backup is reassurance.

Finally, automate. Manual backups depend on memory, and memory fails. Use Time Machine or File History on the system drive, sync tools for chosen folders, scheduled rsync to the NAS. Automation is the precondition that makes the rule hold.
