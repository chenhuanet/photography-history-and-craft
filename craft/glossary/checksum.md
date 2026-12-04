---
id: checksum
collection: glossary
site: photo
title_zh: 校验值
title_en: Checksum
---

## 中文

**定义**

用算法对文件内容算出的固定长度值，用来检查文件有没有被改动。MD5、SHA-1、SHA-256 都常用；复制、迁移、备份后各算一次，值一致才说明内容完整。校验值不能防止有意篡改，但能发现传输错误和静默损坏。

复制完成后立刻比对，不要等文件归档几年后才发现坏；发现不一致就重新复制，不要修原文件。哈希值要写在清单里，定期抽查，不同介质各存一份，云盘也要校验，别只信同步，保留日志，写日期，可追溯。

留日志。

---

## English

**Definition**

A fingerprint that detects file changes.
