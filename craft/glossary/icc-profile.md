---
id: icc-profile
collection: glossary
site: photo
title_zh: ICC 配置文件
title_en: ICC Profile
---

## 中文

**定义**

描述设备如何把颜色数值映射到色空间的配置文件。显示器、打印机、扫描仪各有 profile；嵌入文件让其他软件正确解释颜色。转换时选感知或相对比色，黑场补偿会影响暗部。不要随意删除 profile，打印前软打样，定期校准。

显示器 profile 随亮度、环境光和面板老化变化，建议每月校一次；打印机换纸必须重做。转换时保留原文件，另存副本，别把 profile 当滤镜反复套。网页图只嵌 sRGB，广色域会偏色，先转再缩，最后锐化。

**常见误区**

删除文件里的 profile 以为「干净」；把 ICC 转换当滤镜反复叠加；换纸不换 profile。

**常见误区**

删除文件里的 profile 以为「干净」；把 ICC 转换当滤镜反复叠加；换纸不换 profile。

**检查点**

显示器每月校准；换纸重做 profile；转换另存副本；网页图只嵌 sRGB，先转再缩最后锐化。

**历史与位置**

ICC 配置文件随世纪之交的桌面印刷色彩管理普及，把显示器、扫描仪、打印机连成一条可预期色彩链路；理解它是数字影像 workflow 的基本功。
---

## English

An ICC profile describes how a device maps colour values into a colour space, covering displays, printers and scanners. Embedding the profile lets other software interpret colours correctly, so never strip it casually. When converting, choose perceptual or relative colorimetric intent, and remember that black point compensation affects shadow handling. Display profiles drift with brightness, ambient light and panel ageing, so calibrate monthly; printer profiles must be rebuilt whenever paper changes. Convert to a copy rather than overwriting the original, and never treat profiles as filters to stack. Web images should carry only sRGB, since wide-gamut files shift colour on untagged displays. Convert first, resize last, then sharpen, and keep records of the settings used for each delivery so results can be reproduced.
