# 数据模型与 Actions

## 数据表

- `projects` 词库项目：名称、维度、骨架条件
- `candidates` 候选说法：所属项目、说法全文、换了什么、备注
- `trials` 试次：所属候选、日期、结果（blocked/achieved/reduced）、效果、备注
- `works` 图册：名称、口令、characterId（可空=未绑定）、骨架、原图/副本路径、SHA256、标签、入册日期、图片
- `characters` 角色卡三层字段（档案锁定/生图锚点/互动人设，见 SPEC.md）
- `character_photos` 角色图片槽位：characterId、slotKey、图片、备注
- `resources` 资源收藏：标题、来源、分类、链接、缩略图 URL、中英提示词、备注、标签、externalKey 去重
- `workbench_state`：当前基底 workId、当前人物 characterId

## Actions（名称小写无空格）

- `getworkbench` 首页数据：当前基底（带 bound/characterName）、当前人物、统计
- `listlexicon` / `searchcandidates` 查词库（维度/关键词筛选，后者按过率排序、pending=样本<3）
- `createproject` / `updateproject` / `deleteproject`（连带候选与试次）
- `createcandidate` / `updatecandidate` / `deletecandidate`（连带试次）
- `recordtrial` / `updatetrial` / `deletetrial`（过率自动重算）
- `importhistory` 历史记录导入（已有跳过）
- `listworks`（bound=all|bound|unbound、characterId、query）/ `getwork`（id 或名称口令）/ `creatework`（图片 $file 或路径，characterId 可 null）/ `updatework` / `deletework`（只删条目与空间图片，不影响原图文件；删当前基底自动清基底指向）
- `listcharacters` / `getcharacter`（id 或名称口令，不传返回当前人物）/ `createcharacter` / `updatecharacter` / `deletecharacter`（图保留解绑）
- `exportcharacter` / `importcharacter` 酒馆式 JSON，extensions.workbench 无损
- `setcharacterphoto` / `deletecharacterphoto` 槽位图（仅定妆 9 槽；补充锚点 13 槽已整个移除，旧 key 不再接受/导出）
- `setcurrentbase` workId/characterId 可只传一个，null 清除
- `assembleprompt` 组装提示词：人物+基底+维度+改什么，可传 resourceId 注入参考并注明来源；detail=core|full，返回 charCount、characterCharCount、driftChecklist、anchorSummary
- `getinteractioncontext` 互动上下文 detail=core|full，返回 charCount
- `browseresources` 合并检索两开源库去重（source=merged 默认，返回 deduped、sourceTotals、partialError），含安全筛选与计数口径（见 SPEC.md）
- `listresources` / `createresource`（externalKey 自动去重）/ `updateresource` / `deleteresource`
- `seedworkbench` 种子导入（已导入跳过）

## 第一期新增/变更（2026-12-29）

- 新增：getAnchorSnapshot、requestSync、listSyncChanges、ackSync、applyWriteback、getMigrationStatus。
- 变更：getWorkbench(characterId?)、setCurrentBase（每角色契约）、listLexicon/searchCandidates（characterId+includeUniversal）、createProject/updateProject（characterTags）、recordTrial/updateTrial（characterId）、assemblePrompt（显式制作角色+该角色基底+baseLabel/masterVersion）、getCharacter/getInteractionContext（无选择报 CHARACTER_REQUIRED）、updateCharacter（expectedVersion）、deleteCharacter（解绑数+归档事件）、export/import（基底来源/新卡无基底+warnings）。
- 数据表新增：sync_changes、migration_log；characters 加 current_base_work_id/master_version/同步字段；projects 加 character_tags/tag_source/tag_evidence；trials 加 character_id。
