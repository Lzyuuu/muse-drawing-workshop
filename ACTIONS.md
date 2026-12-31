# 数据模型与 Actions

## 数据表

- `projects` 词库项目：名称、维度、骨架条件、character_tags/tag_source/tag_evidence
- `candidates` 候选说法：所属项目、说法全文、换了什么、备注
- `trials` 试次：所属候选、日期、结果（blocked/achieved/reduced）、效果、备注、character_id
- `works` 图册：名称、口令、characterId（可空=未绑定）、骨架、原图/副本路径、SHA256、标签、入册日期、图片
- `characters` 角色卡三层字段 + current_base_work_id/master_version/同步字段；新增独立标志常服 `signature_outfit`（API `signatureOutfit`，不覆盖 `dailyOutfit`）、一览状态 `overview_state`、待更新标记 `overview_needs_update`、发布时间 `overview_published_at`（见 SPEC.md）。
- `character_photos` 角色图片槽位：characterId、slotKey、图片、备注与来源；封面 `slotKey=cover/group=cover` 含 `focalX/focalY`，一览七槽及一页总览 `portrait-overview-onepage` 为 `group=overview`（存储 `group_key`），含 `status=draft|published` 与三视图头顶/脚底对齐 `alignTop/alignBottom` 元数据。
- `resources` 资源收藏：标题、来源、分类、链接、缩略图 URL、中英提示词、备注、标签、externalKey 去重
- `sync_changes` / `migration_log`：同步中继变更与迁移记录（无全局基底/当前人物状态表；基底在 characters.current_base_work_id）

## Actions（调用名小写无空格，新增动作同时列源码 camelCase 名）

- `getworkbench` 首页仪表盘：各角色当前基底、统计（可传 characterId）
- `listlexicon` / `searchcandidates` 查词库（维度/关键词/characterId+includeUniversal 筛选，后者按过率排序、pending=样本<3）
- `createproject` / `updateproject` / `deleteproject`（连带候选与试次）
- `createcandidate` / `updatecandidate` / `deletecandidate`（连带试次）
- `recordtrial`（带 characterId）/ `updatetrial` / `deletetrial`（过率自动重算）
- `importhistory` 历史记录导入（已有跳过）
- `listworks`（bound=all|bound|unbound、characterId、query）/ `getwork`（id 或名称口令）/ `creatework`（图片 $file 或路径，手动新增 characterId 可 null，用户说喜欢时传角色 ID 和唤出口令）/ `updatework` / `deletework`（只删条目与空间图片，不影响原图文件；删某角色基底只清该角色指向）
- `listcharacters` / `getcharacter`（id 或名称口令，无选择报 CHARACTER_REQUIRED）/ `createcharacter` / `updatecharacter`（expectedVersion）/ `deletecharacter`（图保留解绑，返回解绑数+归档事件）
- `exportcharacter` / `importcharacter` 酒馆式 JSON，extensions.workbench 无损
- `setcharacterphoto` / `deletecharacterphoto` 维护定妆照，兼容已有定妆照 slotKey 和备注，继续排除补充锚点。兼容计数继续在返回中实时计算，首页语义保留，新版角色库列表/详情不展示旧完整度。N 为该角色实际有图的定妆照数，图片完整度 = N >= 1 ? 100% : 0%。空槽、仅备注、头像、图册作品和当前基底均不计入。
- `setcharactercover`（`setCharacterCover`）/ `setoverviewslot`（`setOverviewSlot`）/ `setoverviewstate`（`setOverviewState`）：独立封面、一览单槽与草稿/发布状态，字段契约及影响边界见下节。新版列表/详情不展示旧完整度与计数标签，兼容返回字段继续保留。
- `setcurrentbase` 每角色契约：为指定角色设/清其基底，未绑定图不能设、跨卡拒绝
- `assembleprompt` 组装提示词：显式制作角色+该角色基底（baseLabel/masterVersion）+维度+改什么，可传 resourceId 注入参考并注明来源；detail=core|full，返回 charCount、characterCharCount、driftChecklist、anchorSummary
- `getinteractioncontext` 互动上下文 detail=core|full，返回 charCount，无选择报 CHARACTER_REQUIRED
- `browseresources` 单库 anhao 检索（四库 7162，安全只认 is_nsfw，计数口径见 SPEC.md）
- `listresources` / `createresource`（externalKey 自动去重）/ `updateresource` / `deleteresource`
- `seedworkbench` 种子导入（已导入跳过）

## 角色库一览定妆动作（2026-12-31）

已核对本文现有条目：`setcharacterphoto/deletecharacterphoto`、`setprimaryportrait`、`deriveavatar/confirmavatar`、`setworkasprimaryportrait` 与 `setcurrentbase` 均保留，以下三个新动作补齐独立封面、一览槽位和状态能力，不替换旧动作。字段以空间已落地动作定义为准。

### setCharacterCover（调用名 setcharactercover）

- 入参：`characterId` 必填；图片来源可选 `workId`（已绑定该角色且有图的正式图册作品）、`sourceSlotKey`（该角色有图的已有定妆槽）或上传 `imageBase64`（可由 `$file` 传入）+ 可选 `imageContentType`。图册/已有槽来源复用同一原图与媒体引用，不复制图片字节，不自动改绑定；不存在、未绑定/错绑角色或无图来源明确报错。
- 裁切焦点 `focalX/focalY` 为 0–100 百分比，初始默认 50/31，省略时沿用已有值；已有封面时可以只传焦点调整裁切，没有封面又未给图片来源时报错。`clear=true`（默认 false）仅清除封面记录，列表回退主定妆/一览正面展示，不创建回退封面。
- 写入 `slotKey=cover/group=cover`。设置、更换、调焦点、清除封面不改变当前基底、七槽、一页总览、主定妆、母图参考组或头像；封面不自动跟随基底或最新作品。
- 返回 `{ok, filled, masterVersion, message}`。

### setOverviewSlot（调用名 setoverviewslot）

- 入参：`characterId`、`slotKey` 必填；`slotKey` 仅接受七槽 `full-front/full-side/full-back/face-front/face-45/face-side/portrait-outfit-board` 或一页总览 `portrait-overview-onepage`，统一写入 `group=overview`。
- 图片来源为 `workId`（已绑定该角色且有图的作品，复用原图/媒体引用）或 `imageBase64` 上传 + 可选 `imageContentType`。无新图时可更新已有槽的元数据；目标槽不存在且未给图片时报错，来源无图或绑定不符拒绝且不自动改绑定。
- `alignTop/alignBottom` 可选，取 0–100 的图内纵向百分比，也可为 null；全身正面/侧面/背面用这两个值记录头顶与脚底位置，供三视图对齐。`status=draft|published`，默认 `published`；可先将单槽重拍存为草稿再发布。
- 单次仅替换指定一格。替换七槽中的一格不覆盖其他六槽或一页总览；替换一页总览不拆写七槽；封面、当前基底与头像均不改变，不隐式设置主定妆，也不自动生成/重拍其他角色。母图组按预设读取最新的对应槽位，不重写预设或其他参考槽。
- 返回 `{ok, slotKey, filledCount, masterVersion, message}`；`filledCount` 只数七槽有图项，分母恒为 7，一页总览、封面、头像、基底与仅备注不计数。

### setOverviewState（调用名 setoverviewstate）

- 入参 `{characterId, state}`，`state` 为 `draft|published`。发布时将现有 `group=overview` 七槽与一页总览槽标为 `published`，保存角色发布状态和发布时间，清除「一览待更新」标记；退回草稿仅切换角色层状态，不清图或抹掉历史槽位。读取角色时另可返回 `none/partial`，用于未建立和「已准备 x/7」展示。
- 已发布后修改角色字段会标 `overviewNeedsUpdate`，重新发布清除该标记。状态切换不改七槽/总览的图片、裁切或对齐元数据，不生成缺失图片，不要求以旧图片完整度代替一览状态。
- 不改变封面、当前基底、主定妆、母图参考组或头像，不自动生成其他角色一览、不自动同步动态、不自动换头像；头像仍走 `deriveavatar` 预览与 `confirmavatar` 明确确认。
- 返回 `{ok, state, filledCount, masterVersion, message}`。三个动作都只作用于指定角色；危险项仍由既有确认流程处理，取消零写入。

母图参考组为常规 `full-front+face-45`、锁定常服再加 `portrait-outfit-board`、指定角度选择单槽；`signatureOutfit` 与 `dailyOutfit` 独立。以上增量仅用于角色库列表/详情及其数据契约，伴侣空间、制作台、词库、资源库既有动作与同步语义不变。

## 同步中继（2026-12-29）

- `getanchorsnapshot` / `requestsync` / `listsyncchanges` / `acksync` / `applywriteback` / `getmigrationstatus`：与伴侣空间中继同步（角色账号/人设核心同步保留），未接通如实标待中继；旧全局基底迁移 0006（card-base-v1）计数在 migration_log。收藏不自动同步动态：新作品/新收藏不生成建帖任务，图册收藏图仅作候选素材、角色挑图发也要重新包装，动态角色自发，现有动态保留不动。

## W1-W4（2026-12-29）

- 数据表增量（迁移 0008，只增不改旧语义）：`characters.gender`；`character_photos.is_primary/photo_version/source_slot_key/source_version/user_selected`；`works.source_kind`（liked/production，旧行空=未标注不回填）+ `works.request_id` 唯一幂等键；新表 `character_form_requests`（精简表单 requestId 幂等+锁定草稿）、`shoot_requests`（生活拍摄请求，穿着/场景快照固化）。
- W1 `previewcharacterform`（15 项映射档案/锚点/互动、差异、锁定冲突、自然语言抽取未确认清单，不写库）/ `savecharacterform`（requestId 幂等不建双卡、空白沿用、clearFields 单独确认、锁定未确认暂存草稿不驱动同步、confirmLocked 补写；仅名字可建角）。
- W2 `setprimaryportrait`（每角色至多一张主定妆，未指定不强行指定）/ `deriveavatar`（主定妆/指定槽位/已绑定作品 workId+sha256 只预览不落库）/ `confirmavatar`（落 avatar 槽+来源版本+user_selected 自选标记，同步待中继如实标注；换头像不动定妆、更新定妆保留自选头像）。
- W3 `savelikedwork`（按 requestId 或 characterId+sha256 复用已有条目只补绑定口令、不重复入册；sourceKind 区分用户喜欢/制作留档；不设基底、不产生同步事件、不发动态）/ `resolveoriginal`（按角色+sha256 核验回原图，角色/哈希不符报错、不回退其他角色基底）。`listworks` 增 sourceKind 筛选。
- W4 `requestlifeshot`（requestId 幂等、快照固化、返回组装台预填，不生图不发帖）/ `listshootrequests` / `finishlifeshot`（done 验作品绑定+哈希、failed 同 requestId 重试、无空帖无自动收藏，入册走 savelikedwork 标 production）。
- 同步白名单增 gender/city/addressUser/dailyOutfit 与主定妆/头像来源元数据；图册 works 投影恒空不变，动态角色自发铁律不变。

- 收集箱（2026-12-29）：新表 `inbox_items`（requestId+outputIndex 唯一幂等、status pending/promoted/deleted、characterId 可空、promotedWorkId）。生图默认逐张入收集箱；喜欢/留档/绑角色保持 pending；明确收藏锁定或手动添加到正式图册才升级 works，重复升级返回原 workId；删除后迟到回调不恢复、已删升级被拒。`getworkbench` 增 inboxPendingCount 单列待定，正式统计不变。createWork/saveLikedWork 先入收集箱不得绕过。
- 收集必须存图（2026-12-29）：collectOutput/createWork/saveLikedWork/registerCharacterSelfie 共用收集入口，没带图片本体（imageBase64/$file 原图）且同一 mediaId 索引里也没有原图时明确报错、拒绝建条目，只传 originalPath/sha256 只记路径不算收集；同 requestId+outputIndex 带图回放时原条目没存图则回填同一 mediaId 原图（pending 与已 promoted/正式作品都补，收集箱条目+正式作品+媒体索引一并补齐，已有图不覆盖、不存第二份，回填前核 sha256）；回放仍没带图且原条目也没图同样报错；deleted 不恢复。promoteInbox 无图条目逐项失败不能升级，先带图回放回填。

## assemblePrompt 引用回显（2026-12-29，现行）

- `assembleprompt` 槽位增 `externalKey`（trim、max 200、默认 ""），与 `resourceId` 并列传入 pose/costume 等槽；返回 `references[]` 每项回显 `resourceId`（number|null）与 `externalKey`（string），取自对应 slot，response schema 同步。旧调用不带 externalKey 照常返回（null/""），兼容不破。
- 伴侣拍照引用记录：派发方（伴侣 shootingInstruction）把 references 回显直接记入 shootingEvidence.resourceRefs（kind+externalKey/resourceId+title）回写伴侣空间作拍摄证据；工作台只提供稳定引用 id，不向伴侣同步身材数字/骨架/口令/路径（listSyncChanges 白名单不变）。

## 2026-12-30 图册照片设为定妆照
- `setworkasprimaryportrait`：入参只传 `{workId}`，角色由作品绑定推导，不传 characterId。已绑定作品登记为该角色定妆照并设为主定妆，复用同一 mediaId 与同一原图对象不复制字节，条目 id `portrait-work-<workId>`，旧主定妆自动让位；不动头像、当前基底、图册条目与口令。
- 出参含 `alreadyPrimary`（重复设置幂等 true、不新增条目）、`portraitCount`、`imageCompletenessPct`（N>=1 为 100，否则 0）。未绑定作品服务端如实报错、不建条目。

## 2026-12-30 双淫乱度、退档保发与资源真选强校验（伴侣 actions 契约）
- 伴侣 `updateproactive` 独立保存 `photoLewdness`/`chatLewdness`（各 0-100 五档语义）；单独传旧 `lewdness` 时两档同设，`getproactive`/私信上下文回两档数值+标签，`lewdness` 为发图档镜像。拍照指令只读发图档、私信语气与文案只读聊天档。
- 伴侣 shootingEvidence 新增 `resourceSelection{browsed,assembled,assemblyId,poseRef,costumeRef,matchesImage,matchNote}`、`targetPhotoLewdness`、`finalPhotoLewdness`、`degradeSteps[{from,to,reason}]`；`retries` 上限 30。verified 服务端强校验：锚点锁定+自查四项+resourceRefs 含 pose/costume 两类真标题引用（泛称占位判未核验）+resourceSelection 齐全且 matchesImage=true+文案查重，未达标给 unverifiedReason；旧帖不回填。
- 被拦退档保发为派发指令逻辑（换说法重试→逐档降发图尺度→最低档仍硬拦截才回写失败并带 degradeSteps），工作台 browseResources/assemblePrompt 语义不变，派发方须真调用并记录引用与组装回执标识。

## 主动找你强制技能与证据门槛（2026-12-30，现行）

- `assembleprompt` 新增返回 `assemblyId`：每次真组装的回执标识（非空、每次调用唯一），与既有 references 回显并列；旧调用不读该字段不受影响。伴侣派发方记入 `shootingEvidence.resourceSelection.assemblyId`，缺失/为空伴侣侧证据门槛打回。
- `recordtrial` 返回试次回执（trialId 及所属 projectId/candidateId）；主动生图每次生成/被拦当次记词库试次，派发方记入 `shootingEvidence.lexiconTrial={recorded:true,projectId,candidateId,trialId}`。
- 主动动态/主动私信/私信发图/新拍素材唯一入口 custom skill `companion_proactive`（副本 `skills/companion_proactive/`），执行前必读该技能与专业生图。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。

- `acksync`（仅主人/主人中继）：已删除角色的 archive 事件带匹配 eventId 可正常回执，幂等；不匹配/非 archive 拒绝。

## 核心动作字段级说明（2026-12-30 补）
- getprotocol {} 协作者可读，返回当前协议全文（v4）；updateprotocol 仅主人侧维护。
- deletecharacter {characterId} 删卡图册解绑保留，写 archive 同步事件。
- setworkasprimaryportrait {workId} 复用 mediaId 设主定妆，旧主让位。
- runsync {} 服务端拉 Drive 提交导入（inbox/formal/base），sha256 校验幂等；setsyncinterval {intervalMinutes}。
- 收集箱：createWork/saveLikedWork 先入 inbox_items（requestId+outputIndex 幂等），升级正式图册须有图片本体。
