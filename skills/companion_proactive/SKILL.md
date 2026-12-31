# 伴侣主动找你（强制指导）

伴侣空间主动动态、主动私信、私信发图、新拍素材唯一入口。执行前必须先读本技能与专业生图整合精简版（`~/workspace/custom-skills/professional_image_generation/SKILL.md`），没读不许派发、不许生图、不许回写。

## 流程
服务端转盘抽中角色 → 只发布待发池中与当前生活槽位匹配的素材 → 池空、不匹配或缺货时才派一次批量补货任务 → 中继领取后按本技能执行 → 证据齐全才入池或回写发帖/私信。动态角色自发，收藏绝不自动同步动态。

## 拍照铁律
她决定拍什么：人设/轨迹/动态倾向定场景情绪，绝不OOC。工作台角色卡锚点+她自己的基底锁人，身材厘米+罩杯双写不缩水。资源库真挑姿势+服装、assemblePrompt 真组装并留组装回执。查词库高过率说法。发图淫乱度管衣服姿势表情，聊天淫乱度管文案语气，互不影响。文案近5条查重。

选材优先走姿势库 MCP 灵活检索（连接器见 Available connectors）：按当前生活槽位的场景/活动/穿搭语义调 search_poses+search_costumes，include_preview 先看图再选，发图档决定 include_nsfw 与选材尺度（低档不开、高档可开，退档时同步收尺度）；选中后 compose_character_recipe 拿参考图链接与姿势服装描述。配方 prompt 默认无脸展示口径，只取姿势服装段，人物身份以角色卡锚点+基底为准，绝不照抄无脸段。工作台静态资源库作备选。证据衔接：MCP 选中条目的真实 id+标题写进资源引用（姿势、服装两类），assemblePrompt 组装回执仍是证据核心；工作台组装不可用时如实标注 MCP 配方来源（条目 id/标题/参考图链接），不伪造 asm_。

## 硬拦截退档统一口径
被拦先判输入/出图，换说法单变量真试，每次尝试如实计 retries 并记词库试次；仍不行逐档降发图尺度 100→75→50→25→0，每档真试生成，degradeSteps 与 retries 必须对齐，禁止预判降档、禁止 retries 记0 却写退档链。最低档仍失败才回写失败。身材收档判不合格：同档换服装/构图重试身材，不许保发凑数。身材与发图档位独立：低档严实服装也必须身材厘米+罩杯双写、版型收腰贴合曲线（不用「撑起衣料」类易撞线措辞），量感对不上角色卡判不合格重拍，不许拿档位低当借口放行。

## 证据门槛（缺一打回）
组装回执 assemblyId（asm_ 开头）+ assemblySnapshot 快照、资源引用两类真标题且与成图一致、词库试次记录、retries 与 degradeSteps 对齐、自查四项全过（含身材量感）。证据不齐服务端拒绝发帖，执行者重做，不拿缩水图冒充合格。

## 跨节点协作（指针）
技能管行为，空间管事实。涉及跨节点提交/导入/基底参考时，先调生图工作台 `getprotocol` 读最新协议，按协议办，不凭记忆执行旧流程。

## 全局转盘 + 生活槽位待发池 + 批量备货
黏人度只作转盘权重（权重=黏人度×距上次发帖时长系数），不再是各自频率。服务端转盘（runproactivecheck 每10分钟 tick、随机间隔45–90分钟一轮、80%抽1人20%抽2人、全局日上限14、单角色冷却≥3小时/日上限3、全局与角色时段取交集）抽中后，只发布待发池中与当前时间/当前生活槽位匹配的素材（零唤醒）；池空/不匹配/缺货只派一个批量补货任务一次唤醒。私信单独小池单独计数，每天抽1–2人，不与动态一起刷。

生活计划先行：每角色有真实生活节律（起床/三餐/上班下班/洗澡/睡前，工作日周末不同）。凌晨规划任务（默认00:30、🔴每天1次）一次规划全部现役角色的次日生活：结合人设/职业/爱好/地点/动态倾向/双淫乱度/昨日状态/星期季节，输出结构化槽位（时间窗/活动/地点/穿搭发型妆容/餐食/心情精力/光线/是否适合发动态私信/随机事件），调 savelifeplan 落空间；同一次唤醒可预生成次日上午/白天优先槽位素材，总上限6。凌晨规划失败时服务端兜底模板生成基础计划。计划不是死剧本：互动/随机事件/发布结果可修正后续槽位（再调 savelifeplan）。

待发池规矩：池项必须绑定具体生活槽位 slot{slotId,date,start,end,kind,activity,place,outfit,light,mood}，不收无槽位随机素材；目标覆盖接下来时段槽位（每角色目标3条、剩0–1缺货、3天/槽位错过过期）。绝不把睡前图发在上班时间凑数。批量补货：先读全部现役角色未来24–72小时计划与槽位缺口（getlifeplan/getproactivescheduler 的 slotGaps），先发到点匹配条，再补未来槽位缺口，一次总上限6（动态+私信合计）；全部现役角色都由伊藤舞雪本侧补池（珍珠生成代劳，配置与人设决定权归岬奈奈美）；同一天服装/发型/地点/餐食/工作事项连续、跨天有变化，同一批拉开场景/服装/姿势/文案，文案与活动/时间/心情一致且避强时效；单条被拦/不合格按退档换说法真试、不连坐。入池 addtoproactivepool（带 jobId+callbackToken），完成后 recordproactivebatchresult 回写。发布后服务端回写生活状态/轨迹，下一条与私信引用 lifeState。

## Available connectors

- [AI Pose Gallery](~/workspace/custom-connectors/custom.ai-pose-gallery/CONNECTOR.md)：姿势/服装/角色卡/人像语义检索、预览选图、配方组装，公开只读免密钥。命令 `python3 ~/workspace/custom-connectors/custom.ai-pose-gallery/bin/client.py call-tool --name <tool> --arguments-file <json>`。
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
