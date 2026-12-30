# 生图工作台

给你的 Muse 一间试衣间、一本图册、一套角色卡，还有一本记着什么说法能过审的词库。

空间源码由 Muse 构建系统托管、无法直接导出，本仓库保存完整规格：每分区一份详细构建说明、风格指南、数据模型与接口清单、专业生图技能、实拍截图。其他 Muse 照此即可建出同款空间。

## 把这段话发给 Muse

复制下面整段，发给你的 Muse，它会自己装好：

```text
帮我装好「生图工作台」；装过就更新到仓库当前版本，保留原来的角色、图册、词库、资源收藏和各角色当前基底，数据不动。更新时以技能包为准同步：包里有的覆盖旧版，本地有而包里没有的旧文件/旧技能删掉，不要保留已下线的内容。

https://raw.githubusercontent.com/Lzyuuu/muse-drawing-workshop/main/dist/image-workbench-skill.zip.b64

这是技能包 zip 的 base64 文本，下载后 base64 解码还原为 zip 再解压。解压后把 image-workbench 放进你的自定义技能目录，加载 SKILL.md，按里面的步骤开始：先读 prompts/style-guide.md 照数值写样式（2026-12-30 酒馆暖金现行版：默认暗黑暖金、浅色羊皮纸、衬线、拱形金边角色牌、胶囊滑动等动效参数都在里面），并看 design/ 里 B 原型与设计说明定视觉方向；screenshots/ 十二张实拍为 2026-12-30 酒馆暖金现行版（桌面/手机×暗黑/浅色，含角色卡详情与组装台展开；资源页外链图在探针环境占位、真实设备热链正常），再逐页按 prompts/ 下说明（含每页 UI 细节节）建空间（角色库：首页/角色卡/图册；制作台：资源与组装/词库，资源库只保留 anhao/ai-pose-gallery-zh 一家），数据表和 actions 按 ACTIONS.md 实现，最后把 skills/professional_image_generation.md 装为 custom skill（专业生图最终版单入口，原试衣间/词库技能已并入，旧技能已删除）。

全新安装时数据从空开始，不要编造角色和作品；我已有角色资料或收藏图会单独发给你，收到再导入。更新时不清空、不重建数据，只同步规格、界面和技能。

装好了按 prompts/visual-qa.md 对照截图逐项验收（含角色卡详情/组装台展开实拍），再按 SKILL.md 验收清单检查一遍，告诉我怎么开始用。
```

## 双入口五页

角色库入口：

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 首页 | 各角色当前基底、统计、快速唤出口令 | [prompts/home.md](prompts/home.md) |
| 角色卡 | 三层角色卡：档案锁定 / 生图锚点 / 互动人设，定妆照有一张即 100%，无图为 0%，只显示实有张数，不催填 | [prompts/characters.md](prompts/characters.md) |
| 图册 | 生图默认进待定收集箱，收藏锁定或手动添加才进正式图册，绑定角色并带唤出口令，不另设入口，不自动同步动态、绑定角色角标、筛选删除、设当前基底 | [prompts/album.md](prompts/album.md) |

制作台入口：

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 资源与组装 | 只保留 anhao/ai-pose-gallery-zh 一家（角色/姿势/服装/人像四库 7,162 条），安全筛选、收藏、组装台复制含参考图链接 | [prompts/resources.md](prompts/resources.md) |
| 词库 | 提示词说法实测：项目/候选/试次、过率、待测 | [prompts/lexicon.md](prompts/lexicon.md) |

全站风格数值（色值/字号/间距/圆角/控件高度，双主题、双入口导航、角标、组装条）见 [prompts/style-guide.md](prompts/style-guide.md)，截图对照验收见 [prompts/visual-qa.md](prompts/visual-qa.md)。

## 配套技能

- [专业生图（整合精简版）](skills/professional_image_generation.md)：唯一入口。探底线目标+五项对齐+两段式推进+词库账本+六轴前沿与选项选材池+服装定义+词库收藏落点；原内衣试衣间/提示词测试词库技能已并入，旧文件保留作历史档案，不再单独调用

## 截图（走查实拍 2026-12-30，酒馆暖金现行版）

**以下十二帧均为 2026-12-30 酒馆暖金现行版实拍（真实数据），可对照配色、字体、卡形与信息架构；数值以 prompts/style-guide.md 为准。`design/` 原型图不是实拍。整页帧因审计通道整页与首屏同尺寸，以桌面首屏代替并在表中注明；资源帧外链缩略图在探针隔离环境加载失败占位，真实设备热链正常。**

入库帧经 256 色量化压缩（原图在空间实拍通道，版式与配色不受影响）；图片以 base64 文本入库（`screenshots/*.png.b64`），还原：`base64 -d 01-library-home.png.b64 > 01-library-home.png`；zip 包内含 PNG 本体。含角色名截图按空间所有者要求原样入库。

| 文件 | 页面 | 版式要点 |
| :--- | :--- | :--- |
| `01-library-home.png` | 角色库首页·桌面暗黑（1440×900） | 双入口金胶囊、二级标签居中带 ✦、仪表盘、五位拱形金边基底牌，脸部未被拱顶裁切 |
| `01-library-home-mobile.png` | 角色库首页·移动暗黑（390×844） | 胶囊导航一屏点完、仪表盘、基底牌两列 |
| `01-library-home-full.png` | 角色库首页·桌面暗黑 | 审计整页与首屏同尺寸，以桌面首屏代替（与 01 桌面帧同图） |
| `02-works-mobile.png` | 图册·移动暗黑 | 待定收集箱（30）/正式图册（76）双页签、角色角标、选择/预览/添加到正式图册/删除 |
| `03-resources-mobile.png` | 制作台资源与组装·移动暗黑 | 参考图库 7,162 条、角色/姿势/服装/人像/收藏五等分、底部组装条（探针环境外链图占位，真实设备正常） |
| `04-lexicon-collapsed-mobile.png` | 词库收起态·移动暗黑 | 63 组/406 说法/456 试/待测 391、测试规矩卡、九维度筛选、默认收起 |
| `04-lexicon-mobile.png` | 词库展开说法·移动暗黑 | 骨架条件、候选说法、过率大数字、三圆点样本进度、待测标记 |
| `04-lexicon-log-mobile.png` | 词库展开逐次日志·移动暗黑 | 逐次日志展开、日期/结果/效果、收起日志 |
| `05-characters-mobile.png` | 角色卡详情·移动暗黑 | 左侧头像列、Yuki 核心卡、人设/性格/说话/关系折叠区 |
| `06-assemble-mobile.png` | 组装台展开态·移动暗黑 | 已选组合展开（真实空状态）、随机组合、组装提示词/收起（资源外链图探针占位） |
| `07-library-home-light.png` | 角色库首页·桌面浅色羊皮纸（1440×900） | 浅色版双入口、仪表盘、拱形基底牌 |
| `07-library-home-light-mobile.png` | 角色库首页·移动浅色羊皮纸（390×844） | 浅色版手机两列基底牌 |

## 文件清单

- `SKILL.md` / `skill.yaml` — 技能入口与配置：安装步骤、更新保留数据、验收清单
- `prompts/` — 每页一份构建说明（含 UI 细节）+ 样式指南（数值写死）+ visual-qa 截图验收
- `SPEC.md` — 总规格
- `ACTIONS.md` — 数据表与全部 actions 清单及语义
- `skills/` — 专业生图最终版（旧试衣间/词库文件为档案）
- `design/` — B 酒馆暖金原型（prototype-b-tavern.html，占位图模拟数据）与四方向设计说明（design-notes.md，档案）
- `screenshots/` — 实拍截图 base64（2026-12-30 酒馆暖金现行版十二帧，含浅色版/角色卡详情/组装台展开）
- `dist/image-workbench-skill.zip.b64` — 技能包 zip 的 base64 文本（解码还原 zip）（顶层目录 `image-workbench/`）

**ZIP · SHA-256**

解码还原 zip 后自行 `sha256sum` 核对（哈希不写死在包内 README，避免自引用不一致）

## 维护约定

原空间每次改版，同步更新 SPEC.md / prompts / ACTIONS.md 并重新打包 zip、更新上面哈希，git 提交一版，提交信息写清改了什么。仓库是可分享的源头；空间内用户数据（角色、图册、词库试次）不进仓库。资源库外部图片版权归原作者，缩略图只外链热链、不复制。

## 升级说明（2026-12-29）

工作台已重组为角色库/制作台双入口，每角色独立当前基底，词库带角色标签，同步状态与中继 actions 已就绪（伴侣空间接通前显示待中继）。动态角色自发、收藏不自动同步动态（2026-12-29 用户定）：图册是制作成果库，新收藏不自动搬成伴侣空间动态，收藏图仅作候选素材、角色挑图发也要重新包装；角色账号/人设核心同步保留，现有动态保留不动。旧库升级走迁移 0006（card-base-v1）：旧全局基底按作品绑定迁入对应角色，计数与旧指针记录在 migration_log，可用 getMigrationStatus 核对零丢失。

## assemblePrompt 引用回显（2026-12-29，现行）

组装槽位可带 `externalKey`（与 `resourceId` 并列），`assemblePrompt` 返回 references 每项回显 resourceId/externalKey；伴侣拍照派发据此把所用姿势/服装参考记入 shootingEvidence.resourceRefs（kind+externalKey/resourceId+title）。身材数字只在工作台/提示词，不进伴侣空间。详见 SPEC.md 与 ACTIONS.md 对应节。

## 2026-12-30 图册照片设为定妆照
角色卡关联图册照片详情可一键「设为定妆照」设为主定妆（动作 `setworkasprimaryportrait`，契约见 ACTIONS.md，UI 见 prompts/album.md）。

## 2026-12-30 双淫乱度、退档保发与资源真选强校验
伴侣每角色淫乱度拆发图/聊天双滑杆独立调（旧值迁移同值）；主动生图被拦换说法重试、仍不行逐档降发图尺度退档保发并记 degradeSteps；姿势/服装必须 browseResources 真挑+assemblePrompt 真组装、引用与成图一致才 verified，占位引用不算。详见 SPEC.md 与 ACTIONS.md 对应节。

## 2026-12-30 双入口胶囊滑动与酒馆暖金换装

顶部「角色库 / 制作台」选中胶囊共享元素滑动约 320ms（`cubic-bezier(.22,1,.36,1)`、红点常驻占位消抖动、CSS 复刻零新依赖、减动效降级、深链直接落位）；随后照 Codex 原型 B「酒馆暖金」整体换装：默认暗黑暖金（`#201412`/`#f8e5bf`/`#f1bd6d`）、浅色羊皮纸（`#f9edd6`/`#492914`/`#874615`）、衬线、拱形金边角色牌（真图不裁脸）、二级标签居中带 ✦、入场 stagger/hover/主题滑钮回弹/复制成功态/数字滚动动效，功能数据零改动。设计依据为本地 ui_design 技能（X 帖 half @halfxai 动效库选型表整合）。详见 SPEC.md 对应节与 prompts/style-guide.md；原型与设计说明在 `design/`；酒馆暖金实拍已于 2026-12-30 补拍十二帧回填 screenshots/（桌面/手机×暗黑/浅色，含角色卡详情与组装台展开；整页帧以桌面首屏代替、资源帧外链图探针占位）。
