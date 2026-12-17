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

### 延伸讲解

「校验值」是摄影全科课程的速查词条（checksum）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「校验值」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「校验值」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「校验值」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

## English

A fixed-length value computed from file content by an algorithm, used to check whether a file has changed. MD5, SHA-1 and SHA-256 are all common; compute it after copying, migrating and backing up, and the values must match for the content to be intact. A checksum cannot prevent deliberate tampering, but it detects transfer errors and silent corruption. Compare immediately after copying rather than years later; if values differ, copy again rather than repairing the original. Write hashes into a manifest, check periodically, keep copies on different media, verify cloud storage too, and keep logs with dates. Checksum thinking grew with data-integrity checking and became routine with internet storage; in image archives it identifies duplicates and confirms copy integrity. Trust nothing unverified, and log every check.

### Extended note

checksum is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using checksum: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around checksum include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect checksum with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
