---
id: metadata
collection: glossary
site: photo
title_zh: 元数据
title_en: Metadata
---

## 中文

**定义**

描述图片的数据，包括 EXIF、IPTC、XMP、文件大小、色彩空间和版权。它让图片可检索、可授权、可追溯，也能泄露位置和设备。发布前按用途保留必要字段，删除隐私；归档时导出 CSV，别只依赖文件头。不同软件会重写元数据，交接要回读。扫描件要写来源、馆藏号和许可，不要只写扫描日期。批量改名不能代替元数据，文件名会丢；用校验值识别重复文件，用版本号区分修图。元数据标准要统一，团队才能交换，先定字段，再入库。

**常见误区**

批量改名代替元数据；交接不回读，元数据被重写；扫描件只写扫描日期不写来源。

**检查点**

先定字段再入库；交接回读检查；校验值查重；扫描件写来源馆藏号与许可。

拿到陌生图片先读元数据再下判断：来源、许可和拍摄参数往往比画面本身更能说明它能不能用。
---

## English

Metadata describes an image: EXIF capture data, IPTC editorial fields, XMP extensions, file size, colour space and rights. It makes pictures searchable, licensable and traceable, but it can also leak location and devices, so keep only the fields a use needs and strip the rest before publishing. Export a CSV for archives rather than relying on file headers alone. Software often rewrites metadata, so read fields back after transfers. Scanned material should record source, collection number and licence, not just the scan date. Batch renaming cannot replace metadata, since names get lost; use checksums to find duplicates and version numbers to track retouches. Standardise fields across a team before ingestion, because exchange depends on shared conventions and consistent spelling across tools.
