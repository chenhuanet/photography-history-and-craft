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

### 延伸讲解

「Adobe RGB」是摄影全科课程的速查词条（adobe-rgb）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「Adobe RGB」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「Adobe RGB」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「Adobe RGB」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

## English

A wide-gamut RGB working space defined by Adobe, whose green and cyan range is larger than sRGB, widely used for print and retouching. It exists only in 8-bit; an untagged file will look washed out on ordinary web pages, so it must be converted to sRGB before online delivery. Choosing it in the camera does not make images better by itself; the chain must support the gamut end to end, and incoming files should be checked by their embedded ICC profile rather than their names. If the client only views screens, convert to sRGB before delivery. Adobe RGB emerged in the 1990s to cover much of what CMYK printing can reproduce, so it remains a standard working space beside sRGB for print and commercial output; the two are complements, not competitors. Common mistakes are treating the setting as a quality upgrade, or posting untagged wide-gamut files that appear desaturated online. Before delivery confirm the target use, embed the profile, and check the gamut warning first.

### Extended note

adobe-rgb is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using adobe-rgb: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around adobe-rgb include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect adobe-rgb with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
