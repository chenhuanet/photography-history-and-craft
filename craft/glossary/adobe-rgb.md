---
id: adobe-rgb
collection: glossary
site: photo
title_zh: Adobe RGB
title_en: Adobe RGB
---

## 中文

**定义**

Adobe 制定的广色域 RGB 工作空间，绿色和青色范围比 sRGB 大，适合印刷和后期。它只有 8 位版本，文件在普通网页里会显得偏灰，必须先转 sRGB 再发布。相机里选 Adobe RGB 并不会自动让照片更好，关键是后期和输出是否全程支持。拿到别人的文件，先看嵌入的 ICC 配置文件，不要凭文件名猜。

如果客户只看网页，交付前转 sRGB 并嵌入配置文件；否则浏览器会把广色域当成 sRGB 显示，颜色发灰。

**历史与位置**

这个色彩空间由 Adobe 公司在 1990 年代提出，目标是覆盖印刷四分色能表现的大部分颜色，与 sRGB 同时期普及，至今仍是印刷和商业输出的常用工作空间。sRGB 面向屏幕，Adobe RGB 面向油墨，两者不是新旧替代关系。

**常见误区**

一是把「选 Adobe RGB」当成画质提升；二是把未嵌入配置文件的广色域图直接发到网页，结果饱和发灰；三是反复在不同空间之间转换而丢失色域。

**检查点**

交付前确认用途：网页用 sRGB，印刷问清输出商要的配置文件；导出时嵌入 ICC；用软件看色域警告，再决定怎么转。
---

## English

A wide-gamut RGB working space defined by Adobe, whose green and cyan range is larger than sRGB, widely used for print and retouching. It exists only in 8-bit; an untagged file will look washed out on ordinary web pages, so it must be converted to sRGB before online delivery. Choosing it in the camera does not make images better by itself; the chain must support the gamut end to end, and incoming files should be checked by their embedded ICC profile rather than their names. If the client only views screens, convert to sRGB before delivery. Adobe RGB emerged in the 1990s to cover much of what CMYK printing can reproduce, so it remains a standard working space beside sRGB for print and commercial output; the two are complements, not competitors. Common mistakes are treating the setting as a quality upgrade, or posting untagged wide-gamut files that appear desaturated online. Before delivery confirm the target use, embed the profile, and check the gamut warning first.
