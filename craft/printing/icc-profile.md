---
id: icc-profile
collection: printing
site: photo
tier: A
title_zh: ICC 与打样
title_en: ICC Profile
dek_zh: 色彩管理不是玄学：三段链路、三份文件、一次验证。
dek_en: 'Color management is not magic: three links, three files, one verification.'
difficulty: 进阶
hero: craft-icc-profile-01
hero_caption_zh: DYVER，《IT8 校准目标》，2026，维基共享资源。
hero_caption_en: DYVER, 35mm IT8 Calibration Target LaserSoft.jpg, 2026, Wikimedia Commons.
hero_credit: DYVER · CC BY-SA 4.0 · 维基共享资源
figures:
- id: craft-icc-profile-02
  kind: record
  record: craft-icc-profile-02
  caption_zh: Smokeonthewater，《喷墨介质色彩管理色标》，2014，维基共享资源。
  caption_en: Smokeonthewater, LFP Color Management Charts.jpg, 2014, Wikimedia Commons.
  credit: Smokeonthewater · CC BY-SA 4.0 · 维基共享资源
key_facts:
- zh: 链路三段：拍摄设备 → 显示器 → 打印机与纸张，每段一份剖面
  en: Three links — capture, display, printer and paper — each with its own profile
- zh: 剖面用厂商提供的或实测的，来路不明的不用
  en: Use manufacturer or measured profiles; never use ones of unknown origin
- zh: 编辑里转换、输出时嵌入：两步分开，别混做
  en: Convert while editing, embed for output; keep the two steps separate
sources:
- title: Wikimedia Commons：35mm IT8 Calibration Target LaserSoft.jpg
  url: https://commons.wikimedia.org/wiki/File:35mm_IT8_Calibration_Target_LaserSoft.jpg
- title: Wikimedia Commons：LFP Color Management Charts.jpg
  url: https://commons.wikimedia.org/wiki/File:LFP_Color_Management_Charts.jpg
related:
- type: color
  id: color-management
  title: 色彩管理
- type: color
  id: monitor-calibration
  title: 显示器校准
- type: glossary
  id: icc-profile
  title: ICC 配置文件
- type: printing
  id: soft-proof
  title: 软打样
review_status: ai_pre_review
updated: '2026-12-11'
---

## 中文

同一张照片，在相机里、屏幕上、纸上可以是三个颜色。色彩管理做的事，是让这三处尽量说同一种话。

### 链路三段

第一段，拍摄设备：RAW 文件本身没有色彩空间问题，但 JPG 直出就带 sRGB 或 Adobe RGB 的标记。第二段，显示器：校色仪实测出显示器的剖面，这是全链路的基准——屏幕不准，后面全歪。第三段，打印机加纸张：同一台机器换一种纸就要换一份剖面，纸的光泽、涂层、色域都写在这份文件里。

### 剖面从哪来

显示器的剖面自己测，用校色仪，一个月到两个月复测一次。打印机的剖面找厂商下载，选“打印机型号加纸种加纸张”三者都对得上的那份；实测剖面当然更好，但要有一流的测量设备与软件。别用来路不明的文件——剖面是查找表，错了整条链路的颜色都错。

### 转换与嵌入

两个动作要分清。转换：编辑时把文件从一种色彩空间换到另一种，像素值被重算，外观保持不变——这是做色彩空间转换时干的事。嵌入：把剖面的“名字”写进文件头而不改像素，交给输出环节按名字查表。顺序反了或两个都做，颜色会二次偏移。

### 可验证的信任

链路建完要验证：打印一张带标准色块的样张，与屏幕比对；或者打印灰阶梯尺，看中性灰有没有偏色。一次验证抵得十次猜测。此后只在换纸、换机、换显示器时重新验证。

{{figure:craft-icc-profile-02}}

## English

The same photograph can be three different colors in camera, on screen and on paper. Color management exists to make those three speak the same language.

Three links. Capture: raw files carry no color-space problem, but straight-out-of-camera JPGs are tagged sRGB or Adobe RGB. Display: a colorimeter measures the monitor's profile — the baseline of the whole chain; if the screen lies, everything after it lies. Output: printer plus paper, where a new paper on the same machine demands a new profile, because sheen, coating and gamut all live in that file.

Profiles come from two honest sources: measure your own display with a colorimeter and re-check every month or two, or download the printer profile matching model, paper type and paper weight exactly. Measured output profiles are better still, but need first-rate instrumentation. Never use a profile of unknown origin — it is a lookup table, and a wrong table poisons every color downstream.

Two actions must stay separate. Converting recomputes pixel values from one color space to another while keeping appearance fixed; it happens inside the editor. Embedding writes the profile's name into the file header without touching pixels, deferring the lookup to output. Do them in the wrong order, or do both, and colors shift twice.

Then verify: print a target chart with standard patches and compare against screen, or print a grayscale ramp and look for color casts in the neutrals. One verification beats ten guesses. Re-verify only when paper, printer or monitor changes.
