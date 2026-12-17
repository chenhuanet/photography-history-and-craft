---
id: color-space
collection: glossary
site: photo
title_zh: 色彩空间
title_en: Colour Space
---

## 中文

**定义**

描述颜色范围的数学模型，比如 sRGB、Adobe RGB、ProPhoto RGB。色域越大，能表示的高饱和颜色越多；但文件在不同空间之间转换时会裁切或偏移。网页用 sRGB 最稳，印刷看输出商的 ICC；不要在最后一步才想起转空间。

网页交付用 sRGB，印刷问输出商要 CMYK 或广色域 RGB；转换前保留原文件，不要在原图上反复转。嵌入 ICC，软打样，看色域警告，别只看屏幕，打印小样，记录设置。

**历史与位置**

色彩空间概念随数字成像与桌面印刷在二十世纪后期成型。sRGB 由惠普与微软联合制定，目标是让屏幕显示尽量一致；Adobe RGB 随后由 Adobe 推出，覆盖更多印刷青色；ProPhoto RGB 则面向编辑流程，尽量保留原始数据。

**常见误区**

把广色域当画质保证，忘记浏览器会把未嵌入配置的文件当 sRGB 显示；反复转换不保留原文件；在没校准的屏幕上判断颜色。

**检查点**

看文件是否嵌入 ICC；转换前留副本；打印前软打样；交付前确认目标空间，先转再缩，最后锐化。
---

### 延伸讲解

「色彩空间」是摄影全科课程的速查词条（color-space）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「色彩空间」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「色彩空间」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「色彩空间」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

## English

A colour space is a mathematical model that defines the range of colours a device or file can represent, such as sRGB, Adobe RGB or ProPhoto RGB. A wider gamut can hold more highly saturated colours, but converting between spaces always clips or shifts values that fall outside the target. sRGB is the safest choice for web delivery because nearly every screen and browser assumes it; for print, follow the ICC profile supplied by the output provider. Embed the profile, soft-proof before printing, watch the gamut warning, and keep the original file before any conversion. Do not leave space conversion to the last step, and never convert repeatedly without retaining a copy, because each pass loses values that the destination space cannot reproduce.

### Extended note

color-space is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using color-space: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around color-space include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect color-space with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
