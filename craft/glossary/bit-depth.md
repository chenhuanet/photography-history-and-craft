---
id: bit-depth
collection: glossary
site: photo
title_zh: 位深
title_en: Bit Depth
sources:
- title: The Oxford Companion to the Photograph, 2005
- title: The Photography Book, Phaidon, 1997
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

### 延伸讲解

「位深」（bit-depth）是摄影全科课程的速查词条。它的核心不是背一句定义：在拍摄前用它明确要解决的问题、需要观察的线索和可调整的设置；在拍摄后用同一个概念解释结果，判断哪些地方达到了预期，哪些地方仍需重拍。

使用「位深」时先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

围绕「位深」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、百分之百放大与拍摄现场条件，必要时补拍对照图而不是争论名词。

「位深」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读，形成完整的知识网络。

练习「位深」可以设计成固定场景的对比实验：同一主体拍三张，分别改变一个相关变量，其余参数保持一致。回到屏幕后并排比较差异，记录哪一张更接近意图，以及差异是否真的来自所调整的变量。

## English



The number of bits used to record brightness in each colour channel. Eight bits give 256 levels per channel, sixteen give 65,536, and 32-bit floating point suits HDR and compositing. Bit depth decides how much adjustment room the file has, not its resolution. Converting an 8-bit file to 16-bit adds no information; it only reduces banding during editing. Sixteen-bit TIFF suits scanning and compositing, 8-bit JPEG delivery. Watch the histogram for banding when adjusting curves, convert at the end, never save JPEG repeatedly, keep the original RAW, and avoid over-sharpening. The concept grew with digital imaging and desktop printing: from early 8-bit scanning to today's 16-bit workflows, bit depth decides the tolerance of curves and composites. Work in 16-bit for editing and export 8-bit only at delivery.

<!-- auto-expanded-20261217 -->
