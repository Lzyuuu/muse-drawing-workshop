# AI Pose Gallery (custom.ai-pose-gallery)

anhao/ai-pose-gallery-zh 的公开 Remote MCP：四库参考数据（原创角色卡 1000 / 姿势 1439 / 服装 3224 / 人像 1499）语义检索、预览图、配方组装。端点 `https://ai-pose-gallery.anhao.app/mcp`，Streamable HTTP，公开只读、免密钥，不走凭据流程。仓库 https://github.com/anhao/ai-pose-gallery-zh 。

## 命令

```text
python3 ~/workspace/custom-connectors/custom.ai-pose-gallery/bin/client.py list-tools
python3 ~/workspace/custom-connectors/custom.ai-pose-gallery/bin/client.py call-tool --name <tool> --arguments-file <path-to-json>
```

参数写成一个 JSON 对象文件传入。禁重定向、45 秒超时不重试；结果 `isError` 时退出码 1。服务端默认 SFW 过滤，`include_nsfw: true` 才返回 18+ 条目（实测坐姿：默认 total 75 / sfw_filtered true，开后 total 149 / sfw_filtered false，性感系条目 is_nsfw true）。

## 允许工具（只读 8 个，ALLOWED_TOOLS 写死）

- `get_gallery_stats`：四库总数与分类目录，无参。
- `search_characters`：query/category/style/gender/random/limit/offset/include_preview。
- `search_poses`：query/system/category/angle/use_depth/include_nsfw/random/limit/offset/include_preview。条目含 id、name、system、category、angle、is_nsfw、image_url、thumbnail_url、mannequin_url、depth_url。
- `search_costumes`：query/tier/source/category/include_nsfw/random/limit/offset/include_preview。条目含 id、name、tier、category、tags、english_keywords、is_nsfw、image_url、thumbnail_url。
- `search_portraits`：query/hairstyle/hair_length/featured_only/popular_only/random/limit/offset/include_preview。
- `get_item_detail`：type/id/use_depth/include_image；姿势详情含 all_angles 全视角链接。
- `compose_character_recipe`：mode/character_id/portrait_id/costume_id/pose_id/use_depth/style_preset/lang/random/include_nsfw/include_preview。返回 reference_images（index/role/id/label/image_url/thumbnail_url）与 prompt。注意 prompt 默认是「无脸展示人物」口径，伴侣生图只取姿势与服装描述，人物身份以角色卡锚点+基底为准，不照抄无脸段。
- `build_character_sheet_prompt`：角色设定卡提示词（template/lang/style/外貌服装等）。

`include_preview: true` 时结果 content 另带 image 块（base64 缩略图，实测 search_poses 返回 3 张 jpeg 预览），可先看图再选。文本结果是 JSON 字符串放在 content[0].text，含 total_matched/returned/offset/sfw_filtered/items。

## 实测（2026-12-31）

list-tools 全量 8 工具无分页；search_poses（坐姿+预览）、search_costumes（红色连衣裙）、get_item_detail（pose 全视角）、compose_character_recipe（pose+costume 出参考图与 prompt）、include_nsfw 真值行为均真跑成功。未测：search_characters、search_portraits、get_gallery_stats、build_character_sheet_prompt、use_depth=true 的 image_url 切换。

## Related skills

- [companion_proactive](~/workspace/custom-skills/companion_proactive/SKILL.md)：伴侣主动拍照选材入口。
- [professional_image_generation](~/workspace/custom-skills/professional_image_generation/SKILL.md)：生图与迭代。
