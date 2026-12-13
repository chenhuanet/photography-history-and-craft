---
id: gamut
collection: glossary
site: photo
title_zh: 色域
title_en: Gamut
---

## 中文

**定义**

设备或色彩空间能表示的颜色范围，英文常写作 gamut。sRGB 最小最通用，Adobe RGB 绿色更广，ProPhoto RGB 更大但易溢出。广色域文件在普通屏幕会偏灰，交付前转 sRGB。看 gamut 警告，不要盲目追大；打印色域由纸和墨水决定，软打样更可靠。

打印前把图片转成打印机 profile，看色域警告，饱和色会变灰；不要用显示器上的鲜艳当准。纸张和墨水决定最终范围，打小样最可靠。网页图统一 sRGB，别嵌 Adobe RGB。

**历史与位置**

色域概念随数字成像和印刷色彩管理在世纪之交成型，ICC 配置文件把设备色域写进文件；理解色域边界，是避免「屏幕鲜艳、输出发灰」的基本功。

**常见误区**

以为色域越大越好，交付时不转换；用未经校准的显示器判断颜色；打印不做软打样，成品偏灰。

**检查点**

网页图统一 sRGB；打印前软打样看色域警告；换纸重做 profile；校准显示器再判断颜色。
---

## English

A gamut is the range of colours a device or colour space can represent. sRGB is the smallest and most universal, Adobe RGB extends green and cyan for print, and ProPhoto RGB is larger still but prone to overflow. Wide-gamut files look washed out on ordinary screens, so convert to sRGB before web delivery. Watch the gamut warning rather than chasing the largest space blindly. Print gamuts are set by paper and inks, so soft-proof against the printer profile and accept that saturated colours will dull. Do not trust an uncalibrated display, and never embed Adobe RGB in web images. The screen is a poor judge of output; a small test print remains the most reliable check of what the final piece will look like.
