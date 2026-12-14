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

## English
**Definition**

Edge sharpening by subtracting a blurred copy: Unsharp Mask is not really blur - the original is subtracted from a slightly blurred duplicate and the difference is added back, strengthening local contrast at edges. Amount sets the strength, Radius the width of the edge, Threshold how large a difference counts as an edge; print work often runs Radius 0.5 to 1.0 and Amount 100 to 150 percent, while screen output can be more aggressive if halos are watched. Threshold at zero sharpens noise along with detail and dirties the frame; an oversized radius leaves white halos, obvious at magnification; and sharpening before compression lets artefacts and sharpened edges reinforce each other. The method is older than Photoshop - darkroom enlargers printed a blurred copy and subtracted tones - and modern AI sharpening keeps the same core. High-pass sharpening extracts only edge differences with cleaner halos; both share one premise: sharpening changes the look, never the information.