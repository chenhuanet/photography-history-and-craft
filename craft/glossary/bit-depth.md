---
id: bit-depth
collection: glossary
site: photo
title_zh: 位深
title_en: Bit Depth
---

## 中文

**定义**

每个颜色通道用多少位记录亮度。8 位每通道 256 级，16 位 65536 级，32 位浮点更适合 HDR 和合成。位深决定后期有多少调整空间，不决定分辨率。把 8 位文件转成 16 位不会凭空增加信息，只会在编辑时少产生断层。

16 位 TIFF 适合扫描和合成，8 位 JPEG 适合交付；把 8 位转 16 位只是在文件里补零。调整曲线时看直方图有没有断层，输出前再定，不要反复存 JPEG，保留原始 RAW，别过度锐化。

**历史与位置**

位深概念随数字成像和桌面印刷发展：从早期 8 位扫描到今天的 16 位工作流，位深决定了曲线和合成的容错空间。

**常见误区**

把 8 位转 16 位当画质提升；反复保存 JPEG 累积压缩损失；用 8 位做大幅拉 curve 出现断层。

**检查点**

编辑用 16 位，交付用 8 位；调整时看直方图断层；保留原始 RAW；输出前再定格式；别过度锐化。
---

## English

The number of bits used to record brightness in each colour channel. Eight bits give 256 levels per channel, sixteen give 65,536, and 32-bit floating point suits HDR and compositing. Bit depth decides how much adjustment room the file has, not its resolution. Converting an 8-bit file to 16-bit adds no information; it only reduces banding during editing. Sixteen-bit TIFF suits scanning and compositing, 8-bit JPEG delivery. Watch the histogram for banding when adjusting curves, convert at the end, never save JPEG repeatedly, keep the original RAW, and avoid over-sharpening. The concept grew with digital imaging and desktop printing: from early 8-bit scanning to today's 16-bit workflows, bit depth decides the tolerance of curves and composites. Work in 16-bit for editing and export 8-bit only at delivery.
