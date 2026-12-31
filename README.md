# 生图工作台

给你的 Muse 一间试衣间、一本图册、一套角色卡，还有一本记着什么说法能过审的词库。

空间源码由 Muse 构建系统托管、无法直接导出，本仓库保存完整规格：每分区一份详细构建说明、风格指南、数据模型与接口清单、专业生图技能、实拍截图。其他 Muse 照此即可建出同款空间。

2026-12-31 第三轮角色库规格已同步：延续「绘梦酒馆 THE MUSE TAVERN」双列拱门封面与一页总览，角色卡档案精简为五栏、外层一句话点开几行；卡内「她的图册」锁定当前角色，分正式作品与待定收集两段；图片详情新增「设为封面」「以此图做一览」，删除「设为定妆照」。全局图册的所有角色头像筛选不变。现行界面与操作以 [SPEC.md](SPEC.md) 为准，一览七槽基础数据契约沿用 [ACTIONS.md](ACTIONS.md)，视觉母版为第一轮归档的 [design/prototype-single.html](design/prototype-single.html)。

本轮仅更新 SPEC.md / README.md，数据字段不动，`skills/`、`dist/` 未更新；旧构建说明、包内相关布局及第一轮原型如与第三轮交互冲突，以现行 SPEC.md 为准。

## 把这段话发给 Muse

复制下面整段，发给你的 Muse，它会自己装好：

```text
帮我装好「生图工作台」；装过就更新到仓库当前版本，保留原来的角色、图册、词库、资源收藏和各角色当前基底，数据不动。技能文件更新以技能包为准同步：包里有的覆盖旧版，本地有而包里没有的旧文件/旧技能删掉，不要保留已下线的内容。角色库与图册界面另按仓库根目录 SPEC.md 的 2026-12-31 第三轮规格补齐，本轮文档尚未写入技能包。

https://raw.githubusercontent.com/Lzyuuu/muse-drawing-workshop/main/dist/image-workbench-skill.zip.b64

这是技能包 zip 的 base64 文本，下载后 base64 解码还原为 zip 再解压。解压后把 image-workbench 放进你的自定义技能目录，加载 SKILL.md，按里面的步骤开始：先读 prompts/style-guide.md 照数值写样式（2026-12-30 酒馆暖金现行版：默认暗黑暖金、浅色羊皮纸、衬线、拱形金边角色牌、胶囊滑动等动效参数都在里面），并看 design/ 里 B 原型与设计说明定视觉方向；screenshots/ 十二张实拍为 2026-12-30 酒馆暖金历史版（桌面/手机×暗黑/浅色，含旧角色卡详情与组装台展开；资源页外链图在探针环境占位、真实设备热链正常），再逐页按 prompts/ 下说明（含每页 UI 细节节）建空间（角色库：首页/角色卡/图册；制作台：资源与组装/词库，资源库只保留 anhao/ai-pose-gallery-zh 一家），数据表和 actions 按 ACTIONS.md 实现，最后把 skills/professional_image_generation.md 装为 custom skill（专业生图最终版单入口，原试衣间/词库技能已并入，旧技能已删除），并把 skills/companion_proactive/ 装为 custom skill（主动找你强制技能：主动动态/主动私信/私信发图/新拍素材唯一入口，执行前必读它与专业生图；证据门槛缺一打回——assemblyId 组装回执、两类真标题资源引用且与成图一致、词库试次记录、retries 与 degradeSteps 对齐、自查四项全过；被拦换说法真试、逐档退档 100→75→50→25→0 每档真试、禁止预判降档）。

全新安装时数据从空开始，不要编造角色和作品；我已有角色资料或收藏图会单独发给你，收到再导入。更新时不清空、不重建数据，只同步规格、界面和技能。

装好了按 prompts/visual-qa.md 对照未改分区截图逐项验收，并按仓库 SPEC.md 的第三轮交互规格验收角色库与图册，再按 SKILL.md 验收清单检查一遍，告诉我怎么开始用。
```

## 双入口五页

角色库入口：

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 首页 | 各角色当前基底、统计、唤出基底原图；快速唤出区已退役 | [prompts/home.md](prompts/home.md) |
| 角色卡 | 双列拱门封面；详情整幅一页总览、头像切换、档案五栏精简展开、最近作品原页弹窗；「查看全部」进入锁定当前角色的「她的图册」，分正式作品/待定收集两段，返回恢复滚动位置；折叠生图配置 | [SPEC.md 现行规格](SPEC.md)；[原构建说明](prompts/characters.md) |
| 图册 | 生图默认进待定收集箱，收藏锁定或手动添加才进正式图册；全局两页仍可用所有角色的圆形头像横滑筛选，保留全部/已绑定/未绑定小按钮；绑定角色角标、每图复制口令/骨架、设基底、设封面、以此图做一览、编辑删除，不自动同步动态 | [SPEC.md 现行规格](SPEC.md)；[原构建说明](prompts/album.md) |

角色卡档案（创作补充）固定五栏：身材与外观 / 身份与生活 / 性格与关系 / 穿搭偏好（偏好色系与风格类型 + 标志常服 + 日常穿着）/ 喜好。每栏外层一句话，点开几行；删除历史定妆栏，世界观长文、剧情台词、世界书全文、互动人设全文、创作者备注与档案长表退出展示，原资料与数据字段保留。旧档案抽屉退役，更多菜单去掉「历史定妆与档案」，设置 `max-height` 并在内部滚动；字段编辑仍走「编辑角色」抽屉。

最近作品弹窗复用图册查看器，关闭回原位；「查看全部」进入卡内独立的「她的图册」，下探锁死当前角色、不显示头像切换，分「正式作品」「待定收集」两段，返回恢复角色与滚动位置。全局「图册」页签仍查看所有角色并提供头像筛选。

三处图片详情统一删除「设为定妆照」，新增「设为封面」与「以此图做一览」，保留复制口令/完整骨架、设基底、编辑、删除。正式作品与待定图均可按绑定角色写入拱门封面槽 `slotKey=cover/group=cover`，不自动升级待定图或改基底/主定妆；封面未设时先回退一览正面 `full-front`，缺失再用主定妆。「以此图做一览」仅复制以该图为参考、按规范拍七槽加一页总览的提示词，不直接生成或改槽。待定图不参与基底、正式计数及口令唤出的规则保留。

生图配置仅保留母图组预设、参考图预览、复制生图骨架、一览槽位管理；唤出口令只在图册每张图上快速复制。

制作台入口：

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 资源与组装 | 只保留 anhao/ai-pose-gallery-zh 一家（角色/姿势/服装/人像四库 7,162 条），安全筛选、收藏、组装台复制含参考图链接 | [prompts/resources.md](prompts/resources.md) |
| 词库 | 提示词说法实测：项目/候选/试次、过率、待测 | [prompts/lexicon.md](prompts/lexicon.md) |

全站风格数值（色值/字号/间距/圆角/控件高度，双主题、双入口导航、角标、组装条）见 [prompts/style-guide.md](prompts/style-guide.md)，截图对照验收见 [prompts/visual-qa.md](prompts/visual-qa.md)。

## 配套技能

- [伴侣主动找你（强制指导）](skills/companion_proactive/SKILL.md)：主动动态/主动私信/私信发图/新拍素材唯一入口，执行前必读本技能与专业生图，证据门槛缺一打回、退档真试口径
- [专业生图（整合精简版）](skills/professional_image_generation.md)：生图唯一入口。探底线目标+五项对齐+两段式推进+词库账本+六轴前沿与选项选材池+服装定义+词库收藏落点；原内衣试衣间/提示词测试词库技能已并入，旧文件保留作历史档案，不再单独调用

## 截图（2026-12-31 角色库参考帧 + 2026-12-30 酒馆暖金实拍）

第一轮归档的 [overview-list.png.b64](screenshots/overview-list.png.b64)（1600×2050）与 [overview-detail.png.b64](screenshots/overview-detail.png.b64)（2400×1520），分别由 `proto-list.webp`、`proto-detail-desktop.webp` 转为 PNG，按 76 列 base64 文本入库，保留原尺寸与像素。这两帧为原型截图，用于列表与详情视觉参考，不冒充空间实拍，也未覆盖后续两轮交互；现行第三轮交互以 SPEC.md 为准，旧 `05-characters-mobile` 保留作历史参考。本轮未改截图与 `dist/` 包。仓库根目录还原示例：`base64 -d screenshots/overview-list.png.b64 > /tmp/overview-list.png`，详情帧同理。

**以下十二帧均为 2026-12-30 酒馆暖金历史实拍（真实数据），可对照未改分区的配色、字体、卡形与信息架构；角色卡现行要求以 SPEC.md 的 2026-12-31 规格为准。`design/` 原型图不是实拍。整页帧因审计通道整页与首屏同尺寸，以桌面首屏代替并在表中注明；资源帧外链缩略图在探针隔离环境加载失败占位，真实设备热链正常。**

以下十二帧经 256 色量化压缩（原图在空间实拍通道，版式与配色不受影响）；图片以 base64 文本入库（`screenshots/*.png.b64`），还原：`base64 -d 01-library-home.png.b64 > 01-library-home.png`；这十二帧的 PNG 本体在 zip 包内。含角色名截图按空间所有者要求原样入库。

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
- `skills/` — 专业生图最终版（旧试衣间/词库文件为档案）+ companion_proactive 主动找你强制技能副本（SKILL.md+skill.yaml）
- `design/` — 2026-12-31 角色库视觉母版 `prototype-single.html`（图片内嵌、可独立打开）；旧 B 酒馆暖金原型与四方向设计说明保留为档案
- `screenshots/` — PNG 的 base64 文本：2026-12-31 角色库列表/桌面详情两帧原型截图，以及 2026-12-30 酒馆暖金十二帧历史实拍（含浅色版/旧角色卡详情/组装台展开）
- `dist/image-workbench-skill.zip.b64` — 技能包 zip 的 base64 文本（解码还原 zip）（顶层目录 `image-workbench/`）

**ZIP · SHA-256**

解码还原 zip 后自行 `sha256sum` 核对（哈希不写死在包内 README，避免自引用不一致）

## 维护约定

原空间每次改版，同步更新 SPEC.md / prompts / ACTIONS.md 并重新打包 zip、更新上面哈希，git 提交一版，提交信息写清改了什么。仓库是可分享的源头；空间内用户数据（角色、图册、词库试次）不进仓库。资源库外部图片版权归原作者，缩略图只外链热链、不复制。

## 升级说明（2026-12-29）

工作台已重组为角色库/制作台双入口，每角色独立当前基底，词库带角色标签，同步状态与中继 actions 已就绪（伴侣空间接通前显示待中继）。动态角色自发、收藏不自动同步动态（2026-12-29 用户定）：图册是制作成果库，新收藏不自动搬成伴侣空间动态，收藏图仅作候选素材、角色挑图发也要重新包装；角色账号/人设核心同步保留，现有动态保留不动。旧库升级走迁移 0006（card-base-v1）：旧全局基底按作品绑定迁入对应角色，计数与旧指针记录在 migration_log，可用 getMigrationStatus 核对零丢失。

## assemblePrompt 引用回显（2026-12-29，现行）

组装槽位可带 `externalKey`（与 `resourceId` 并列），`assemblePrompt` 返回 references 每项回显 resourceId/externalKey；伴侣拍照派发据此把所用姿势/服装参考记入 shootingEvidence.resourceRefs（kind+externalKey/resourceId+title）。身材数字只在工作台/提示词，不进伴侣空间。详见 SPEC.md 与 ACTIONS.md 对应节。

## 2026-12-30 图册照片设为定妆照（历史；2026-12-31 第三轮已撤下入口）

该轮曾提供一键「设为定妆照」；第三轮已删除图片详情中的该按钮，改用「设为封面」与「以此图做一览」，现行交互见 SPEC.md。既有定妆数据与 `setworkasprimaryportrait` 兼容动作保留，基础契约见 ACTIONS.md。

## 2026-12-30 双淫乱度、退档保发与资源真选强校验
伴侣每角色淫乱度拆发图/聊天双滑杆独立调（旧值迁移同值）；主动生图被拦换说法重试、仍不行逐档降发图尺度退档保发并记 degradeSteps；姿势/服装必须 browseResources 真挑+assemblePrompt 真组装、引用与成图一致才 verified，占位引用不算。详见 SPEC.md 与 ACTIONS.md 对应节。

## 2026-12-30 双入口胶囊滑动与酒馆暖金换装

顶部「角色库 / 制作台」选中胶囊共享元素滑动约 320ms（`cubic-bezier(.22,1,.36,1)`、红点常驻占位消抖动、CSS 复刻零新依赖、减动效降级、深链直接落位）；随后照 Codex 原型 B「酒馆暖金」整体换装：默认暗黑暖金（`#201412`/`#f8e5bf`/`#f1bd6d`）、浅色羊皮纸（`#f9edd6`/`#492914`/`#874615`）、衬线、拱形金边角色牌（真图不裁脸）、二级标签居中带 ✦、入场 stagger/hover/主题滑钮回弹/复制成功态/数字滚动动效，功能数据零改动。设计依据为本地 ui_design 技能（X 帖 half @halfxai 动效库选型表整合）。详见 SPEC.md 对应节与 prompts/style-guide.md；原型与设计说明在 `design/`；酒馆暖金实拍已于 2026-12-30 补拍十二帧回填 screenshots/（桌面/手机×暗黑/浅色，含角色卡详情与组装台展开；整页帧以桌面首屏代替、资源帧外链图探针占位）。

## 主动找你强制技能 companion_proactive（2026-12-30，现行，工作台配合）

伴侣空间主动动态、主动私信、私信发图、新拍素材唯一入口为 custom skill `companion_proactive`（副本见 `skills/companion_proactive/SKILL.md`，与专业生图一并装为 custom skill）。执行前必须先读该技能与专业生图整合精简版，没读不许派发、不许生图、不许回写。流程：定时检查按黏人度/时段/日上限触发 → 伴侣空间生成任务 → 中继领取 → 按技能执行 → 证据齐全才回写。动态角色自发，收藏绝不自动同步动态。拍照铁律：她决定拍什么（人设/轨迹/动态倾向、绝不 OOC），角色卡锚点+她自己的基底锁人，身材厘米+罩杯双写不缩水，资源库真挑姿势+服装、assemblePrompt 真组装并留组装回执，查词库高过率说法，发图淫乱度管衣服姿势表情、聊天淫乱度管文案语气，文案近 5 条查重。

工作台配合契约：`assembleprompt` 每次真组装返回组装回执 `assemblyId`（非空、每次调用唯一）与 references 回显，派发方记入 `shootingEvidence.resourceSelection.assemblyId`；`recordtrial` 返回试次回执 id，派发方记入 `shootingEvidence.lexiconTrial={recorded:true,projectId,candidateId,trialId}`。无回执不许编造，证据不齐伴侣侧打回。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。

技能副本：`skills/companion_proactive/`（SKILL.md+skill.yaml），与专业生图一并安装；细节见 SPEC.md 同名节与 ACTIONS.md 对应节。

## ai-pose-gallery MCP 连接器（2026-12-31）

主动拍照选材优先走 ai-pose-gallery Remote MCP（端点 https://ai-pose-gallery.anhao.app/mcp，免密钥只读 8 工具）。连接器副本在 `connectors/custom.ai-pose-gallery/`（CONNECTOR.md、connector.yaml、bin/client.py），安装到本机 `~/workspace/custom-connectors/custom.ai-pose-gallery/` 同结构，实测：`python3 ~/workspace/custom-connectors/custom.ai-pose-gallery/bin/client.py list-tools` 应列 8 工具。选材规矩见 skills/companion_proactive/SKILL.md。
