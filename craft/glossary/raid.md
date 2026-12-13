---
id: raid
collection: glossary
site: photo
title_zh: 磁盘阵列
title_en: RAID
---

## 中文

**定义**

独立磁盘冗余阵列，把多块硬盘组合成更大、更快或更安全的存储。RAID 1 镜像，RAID 5/6 带校验，RAID 0 只提速无冗余。它不是备份，误删和病毒会同步。照片库建议 RAID 1 或 5 加离线备份，定期查硬盘健康。重建阵列时别断电，容量越大重建越久；硬盘同批次可能同时坏。用 NAS 要配 UPS，记录硬盘型号和更换日期；RAID 不是归档，重要文件还要异地副本。监控 SMART 警告，别等亮红灯。定期换盘，做恢复测试，留日志，别省。

RAID 思想在 20 世纪 80 年代提出，此后成为家用与工作室存储的基础方案。它与备份的区别：RAID 防硬盘故障，不防误删、病毒与灾难；备份才是第二份数据。常见误区：把 RAID 当备份、买了就安心；或同批次买多块盘，老化时间接近，同时损坏概率高。练习建议：为照片库设计 3-2-1 方案（三 copies、两种介质、一份异地），并定期做恢复演练，确认真能找回文件。

---

## English

**Definition**

RAID (Redundant Array of Independent Disks) combines multiple drives into one larger, faster or safer storage system. RAID 1 mirrors, RAID 5/6 uses parity, RAID 0 stripes without redundancy. It is not a backup: deleted files and viruses propagate. For photo libraries use RAID 1 or 5 plus offline backups, and check drive health regularly. Never power down during rebuild; large arrays take long, and drives from the same batch may fail together. Use UPS with NAS, monitor SMART warnings, and run restore tests. The idea was proposed in the 1980s and became a standard for home and studio storage. Design a 3-2-1 plan for any photo library — three copies, two media, one off-site — and rehearse a real restore. Rehearse a full restore once a year, because an untested backup is only a hope.

