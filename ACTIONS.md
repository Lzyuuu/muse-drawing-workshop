# 数据模型与 Actions

## 数据表

- `projects` 词库项目：名称、维度、骨架条件、character_tags/tag_source/tag_evidence
- `candidates` 候选说法：所属项目、说法全文、换了什么、备注
- `trials` 试次：所属候选、日期、结果（blocked/achieved/reduced）、效果、备注、character_id
- `works` 图册：名称、口令、characterId（可空=未绑定）、骨架、原图/副本路径、SHA256、标签、入册日期、图片
- `characters` 角色卡三层字段 + current_base_work_id/master_version/同步字段（见 SPEC.md）
- `character_photos` 角色图片槽位：characterId、slotKey、图片、备注
- `resources` 资源收藏：标题、来源、分类、链接、缩略图 URL、中英提示词、备注、标签、externalKey 去重
- `sync_changes` / `migration_log`：同步中继变更与迁移记录（无全局基底/当前人物状态表；基底在 characters.current_base_work_id）

## Actions（名称小写无空格）

- `getworkbench` 首页仪表盘：各角色当前基底、统计（可传 characterId）
- `listlexicon` / `searchcandidates` 查词库（维度/关键词/characterId+includeUniversal 筛选，后者按过率排序、pending=样本<3）
- `createproject` / `updateproject` / `deleteproject`（连带候选与试次）
- `createcandidate` / `updatecandidate` / `deletecandidate`（连带试次）
- `recordtrial`（带 characterId）/ `updatetrial` / `deletetrial`（过率自动重算）
- `importhistory` 历史记录导入（已有跳过）
- `listworks`（bound=all|bound|unbound、characterId、query）/ `getwork`（id 或名称口令）/ `creatework`（图片 $file 或路径，手动新增 characterId 可 null，用户说喜欢时传角色 ID 和唤出口令）/ `updatework` / `deletework`（只删条目与空间图片，不影响原图文件；删某角色基底只清该角色指向）
- `listcharacters` / `getcharacter`（id 或名称口令，无选择报 CHARACTER_REQUIRED）/ `createcharacter` / `updatecharacter`（expectedVersion）/ `deletecharacter`（图保留解绑，返回解绑数+归档事件）
- `exportcharacter` / `importcharacter` 酒馆式 JSON，extensions.workbench 无损
- `setcharacterphoto` / `deletecharacterphoto` 维护定妆照，兼容已有定妆照 slotKey 和备注，继续排除补充锚点。列表、详情和首页统一实时计算。N 为该角色实际有图的定妆照数，图片完整度 = N >= 1 ? 100% : 0%。空槽、仅备注、头像、图册作品和当前基底均不计入。
- `setcurrentbase` 每角色契约：为指定角色设/清其基底，未绑定图不能设、跨卡拒绝
- `assembleprompt` 组装提示词：显式制作角色+该角色基底（baseLabel/masterVersion）+维度+改什么，可传 resourceId 注入参考并注明来源；detail=core|full，返回 charCount、characterCharCount、driftChecklist、anchorSummary
- `getinteractioncontext` 互动上下文 detail=core|full，返回 charCount，无选择报 CHARACTER_REQUIRED
- `browseresources` 单库 anhao 检索（四库 7162，安全只认 is_nsfw，计数口径见 SPEC.md）
- `listresources` / `createresource`（externalKey 自动去重）/ `updateresource` / `deleteresource`
- `seedworkbench` 种子导入（已导入跳过）

## 同步中继（2026-12-29）

- `getanchorsnapshot` / `requestsync` / `listsyncchanges` / `acksync` / `applywriteback` / `getmigrationstatus`：与伴侣空间中继同步（角色账号/人设核心同步保留），未接通如实标待中继；旧全局基底迁移 0006（card-base-v1）计数在 migration_log。收藏不自动同步动态：新作品/新收藏不生成建帖任务，图册收藏图仅作候选素材、角色挑图发也要重新包装，动态角色自发，现有动态保留不动。
