# photography-history-and-craft

尘画（chenhua.net）摄影内容仓。记录照片、器物与外链卡，并承载摄影史与学习摄影内容，供 `photo.chenhua.net`（摄影史）与 `photography.chenhua.net`（学习摄影）构建使用。

## 职责

- `photos/<decade>/<id>.md`：照片记录，唯一事实源；权威展示页在世纪记录站。
- `objects/<decade>/<id>.md`：器物记录；权威展示页在 19/20 世纪站。
- `links/<decade>/<id>.md`：无图外链卡；展示页留在 `photo.chenhua.net/links/`。
- `history/`：时代、章节、流派、摄影家、展览、地域、路线。
- `craft/`：工艺、器材、曝光、冲洗、色彩、数字、工作流、术语、阅读。
- `stories/`：摄影故事（380 篇已发布）。
- `i18n/`：本仓记录与故事的英文文案。
- `schema/`：本仓校验用 schema 副本；权威 schema 在 `repos/core/schema`。

## 边界

- 不生成页面、不写 CSS/JS/导航；页面由 `repos/core` 构建。
- 不复制记录详情到 `photo` / `photography`；两站只链接到世纪记录站。
- AI 图像不进本仓；AI 内容只进 `ai-image-generation-guide` 与 `aiera`。
- 图片文件在 `workspace/images/` 与世纪站，不在本仓存二进制。
- 记录 ID 全局唯一，不与其他内容仓重复。

## 迁移状态

Phase 0 骨架，尚未迁入内容。来源：`workspace/content/photos/`（3,928 条）、`objects/`（16 条）、`links/`（3 条）、`stories/`（380 篇）、`photo-history/photo_data.py`（Phase 1 转 Markdown）。
