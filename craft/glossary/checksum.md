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

**历史与位置**

校验值思想与数据完整性检查同步发展，MD5、SHA 系列随互联网存储普及成为常规工具；在图片档案领域，它用于识别重复文件和确认复制完整。

**常见误区**

只复制不校验，几年后才发现坏文件；相信云同步等于校验；不写清单，无法追溯。

**检查点**

复制后立即比对校验值；哈希值写入清单；不同介质各存一份；定期抽查；保留日志与日期。
---

## English

A fixed-length value computed from file content by an algorithm, used to check whether a file has changed. MD5, SHA-1 and SHA-256 are all common; compute it after copying, migrating and backing up, and the values must match for the content to be intact. A checksum cannot prevent deliberate tampering, but it detects transfer errors and silent corruption. Compare immediately after copying rather than years later; if values differ, copy again rather than repairing the original. Write hashes into a manifest, check periodically, keep copies on different media, verify cloud storage too, and keep logs with dates. Checksum thinking grew with data-integrity checking and became routine with internet storage; in image archives it identifies duplicates and confirms copy integrity. Trust nothing unverified, and log every check.
