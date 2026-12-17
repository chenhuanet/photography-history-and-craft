---
id: unsharp-mask
collection: glossary
site: photo
title_zh: USM 锐化
title_en: Unsharp Mask
---

## 中文

USM 锐化（Unsharp Mask）不是真的「不清晰」，而是把原图与一个轻微模糊的副本相减，再按比例加回原图，从而增强边缘对比。三个参数各有分工：Amount（数量）控制增强强度，Radius（半径）控制边缘宽度，Threshold（阈值）决定多大的色差才算「边缘」。印刷常用 Radius 0.5–1.0、Amount 100–150%；屏幕显示可以更激进，但要防白边。

常见错误：把 Threshold 设成 0，噪点一起被锐化，画面变脏；Radius 过大，边缘出现白边（halo），放大看尤其明显；以及锐化后再压缩，压缩伪影与锐化边缘互相强化。USM 的历史比 Photoshop 早：暗房放大时用底片副本叠印再减影调，就是「不清晰掩模」，1980 年代被数字化成 USM 滤镜。今天 AI 锐化换了算法，但「减影调、强边缘」的核心思想没变。

与之相近的还有高反差保留锐化：只提取边缘的明暗差异再叠加回原图，白边更可控，印刷打样常用。两者共享同一个前提——锐化改变的是观感而非信息量，过度锐化只会把噪点和缺陷一起放大。

---

### 延伸讲解

「USM 锐化」是摄影全科课程的速查词条（unsharp-mask）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。

### 延伸讲解

使用「USM 锐化」时，先明确主体、光线与背景，再决定是否采用相关设置；一次只改一个变量，记录光圈、快门、ISO、焦距与机位，回放放大检查对焦、曝光和边缘。把结果与下一次拍摄对比，才能把词条变成手感。

### 延伸讲解

围绕「USM 锐化」的常见误区包括只看屏幕亮度、忽略高光警告、把景深或运动模糊误当失焦，以及不记录参数导致无法复盘。判断时应结合直方图、100% 放大与拍摄现场条件。

### 延伸讲解

「USM 锐化」与其他摄影概念相互关联：构图决定视觉重心，曝光与光线决定影调，镜头与画幅影响透视和景深，后期则有限度地修正前期选择。建议与相关课程讲次、术语和练习交叉阅读。

### 延伸讲解

「USM 锐化」是摄影全科课程的速查词条（unsharp-mask）。它的作用不是背定义，而是在拍摄前后提供一套可复核的判断：这个概念解决什么问题，对应哪些相机设置或观察方式，在什么场景下容易失效。（unsharp-mask）

## English
**Definition**

Edge sharpening by subtracting a blurred copy: Unsharp Mask is not really blur - the original is subtracted from a slightly blurred duplicate and the difference is added back, strengthening local contrast at edges. Amount sets the strength, Radius the width of the edge, Threshold how large a difference counts as an edge; print work often runs Radius 0.5 to 1.0 and Amount 100 to 150 percent, while screen output can be more aggressive if halos are watched. Threshold at zero sharpens noise along with detail and dirties the frame; an oversized radius leaves white halos, obvious at magnification; and sharpening before compression lets artefacts and sharpened edges reinforce each other. The method is older than Photoshop - darkroom enlargers printed a blurred copy and subtracted tones - and modern AI sharpening keeps the same core. High-pass sharpening extracts only edge differences with cleaner halos; both share one premise: sharpening changes the look, never the information.

### Extended note

unsharp-mask is a quick-reference entry for the photography course: what problem the concept solves, which settings or viewing habits it involves, and when it fails.

### Extended note

Using unsharp-mask: define subject, light and background, change one variable at a time, record settings and inspect focus, exposure and edges at 100%.

### Extended note

Common mistakes around unsharp-mask include judging exposure by screen brightness, ignoring highlights, confusing depth of field with misfocus, and not recording settings.

### Extended note

Connect unsharp-mask with composition, exposure, light, lens and post-processing lessons and exercises.


<!-- auto-expanded-20261217 -->
