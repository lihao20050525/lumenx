# LumenX Studio - AI Modifications Log

> 记录 AI 对项目代码的所有修改，包括问题描述、涉及文件和修改详情。

---

## 2026-06-03 | Modified by: Antigravity

### MODIFICATION 1: 修复音频/视频配音合并超时问题 (120s限制)

**Problem:**
在配音工作台生成预览或应用配音时，导致 120 秒超时错误。原因：当将无限长的音频流（使用 `apad` 填充）与有限长的视频流组合时，FFmpeg 不知道何时停止录制，因此会一直运行直到触发 Python 子进程的超时限制（120秒）。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `pipeline.py` - `preview_dub()`:
   - 在 FFmpeg 命令中追加了 `"-shortest"` 参数（与背景音乐 BGM 合并函数中的模式保持一致）。这强制 FFmpeg 在最短的流（即视频流）结束时停止编码。

---

### MODIFICATION 2: 修复系列项目(Series)资产生成时的 404 错误

**Problem:**
在一个属于"系列"的剧本（Script/Episode）内部生成角色三视图时，返回了 `404 Not Found` 错误。原因：`create_asset_generation_task` 函数仅在单集的本地资产列表（`script.characters`）中查找资产。然而，在系列上下文中提取的角色实际上保存在父系列的共享列表（`series.characters`）中。如果本地找不到，就会抛出 `ValueError`，API 层（`api.py`）会将其转换为 404 错误。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `pipeline.py` - `create_asset_generation_task()`:
   - 引入了已有的 `_find_asset_with_source` 辅助函数。现在，如果本地剧本中找不到资产，它会正确地回退（Fallback）去父系列的共享列表中查找。
   - 如果在系列中找到了资产，会将后台任务标记为 `is_series=True`，并将 `script_id` 设为 `series_id`。
   - 任务结束后，使用 `self._save_after_asset_mutation(source)` 保存正确的数据文件（`series.json` 而不是 `projects.json`）。

---

## 2026-06-10 | Modified by: TRAE

### MODIFICATION 3: 场景/道具生成时用户提示词未传递到后端

**Problem:**
前端 Cast Workbench 中用户编辑的提示词（包含 "no figures in foreground" 等构图指令）没有被传递到后端 `generate_scene()`/`generate_prop()`，导致场景图中出现不需要的人物。

**Files Changed:**
- `src/apps/comic_gen/assets.py`
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `assets.py` - `generate_scene()`:
   - 新增 `prompt` 参数（之前只接收 `positive_prompt` 和 `negative_prompt`）
   - 拼接逻辑：`Scene Concept Art: {name}. [用户prompt] High quality, detailed. {风格prompt}`
   - 用户有 prompt 时不再重复拼接 `scene.name` + `scene.description`（避免重复）
2. `assets.py` - `generate_prop()`:
   - 同样新增 `prompt` 参数
   - 拼接逻辑：`Prop Design: {name}. [用户prompt] {风格prompt}`
   - 用户有 prompt 时不再重复拼接 `prop.name` + `prop.description`
3. `pipeline.py` - `generate_asset()`:
   - scene 分支：添加 `prompt=prompt or ""` 参数传递
   - prop 分支：添加 `prompt=prompt or ""` 参数传递
4. `pipeline.py` - `_process_series_asset_task()`:
   - scene 分支：添加 `prompt=prompt or ""` 参数传递
   - prop 分支：添加 `prompt=prompt or ""` 参数传递

---

### MODIFICATION 4: 用户编辑的提示词持久化保存（场景/道具）

**Problem:**
用户在 Cast Workbench 中修改的提示词，刷新页面后丢失，恢复为默认模板。因为提示词只存在于 React `useState` 中，没有持久化到后端。

**Files Changed:**
- `src/apps/comic_gen/models.py`
- `src/apps/comic_gen/assets.py`
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`

**Details:**
1. `models.py`:
   - Scene 新增字段: `custom_prompt: Optional[str] = None`
   - Prop 新增字段: `custom_prompt: Optional[str] = None`
2. `assets.py` - `generate_scene()`:
   - 拼接前保存原始用户 prompt（`original_user_prompt`）
   - 生成成功后保存: `scene.custom_prompt = original_user_prompt`
3. `assets.py` - `generate_prop()`:
   - 同理保存: `prop.custom_prompt = original_user_prompt`
4. `CastWorkbenchModal.tsx` - `useEffect` 初始化:
   - 优先读取 `entity.custom_prompt`，有值就用，没有就 fallback 到 `buildTemplate()`

---

### MODIFICATION 5: 角色模板选择和提示词持久化保存

**Problem:**
角色生成的构图模板选择（简洁三视图/详细参考表等）和用户编辑的提示词，刷新页面后都会丢失。

**Files Changed:**
- `src/apps/comic_gen/models.py`
- `src/apps/comic_gen/assets.py`
- `src/apps/comic_gen/api.py`
- `src/apps/comic_gen/pipeline.py`
- `frontend/src/lib/api.ts`
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`

**Details:**
1. `models.py` - Character:
   - 新增字段: `custom_prompt: Optional[str] = None`
   - 新增字段: `selected_template: Optional[str] = None`
2. `assets.py` - `generate_character()`:
   - 新增 `selected_template` 参数
   - 生成时保存: `character.custom_prompt = base_prompt`
   - 生成时保存: `character.selected_template = selected_template`（如果提供）
3. `api.py` - `GenerateAssetRequest`:
   - 新增字段: `selected_template: Optional[str] = None`
4. `api.py` - `generate_single_asset()`:
   - 传递 `request.selected_template` 到 pipeline
5. `pipeline.py` - 全链路传递 `selected_template`:
   - `create_asset_generation_task()`: 新增 `selected_template` 参数，存入 task params
   - `process_asset_generation_task()`: 传递 `params.get("selected_template")` 到 `generate_asset`
   - `generate_asset()`: 新增 `selected_template` 参数，传递到 `generate_character`
   - `_process_series_asset_task()`: character 分支传递 `params.get("selected_template")`
6. `api.ts` (前端):
   - `generateAsset()`: 新增 `selectedTemplate` 参数，发送 `selected_template` 到后端
7. `CastWorkbenchModal.tsx` - `handleGenerate()`:
   - 传递 `selectedTemplate` 到 `api.generateAsset()`
8. `CastWorkbenchModal.tsx` - `useEffect` 初始化:
   - 角色类型时恢复 saved template: `setSelectedTemplate(entity.selected_template)`
   - 恢复 saved prompt: 优先 `entity.custom_prompt`，fallback 到 `buildTemplate()`

> Note: 切换模板时的确认弹窗已有现成逻辑（promptDirty 检测），无需额外开发。

---

### MODIFICATION 6: 关闭窗口时自动保存提示词（不触发生成）

**Problem:**
用户可能只修改提示词但不点生成，关闭窗口后修改丢失。需要在关闭窗口时自动保存提示词。

**Files Changed:**
- `src/apps/comic_gen/api.py`
- `frontend/src/lib/api.ts`
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`

**Details:**
1. `api.py`:
   - 新增 `SaveAssetPromptRequest` 模型
   - 新增 `POST /projects/{script_id}/assets/save_prompt` 端点
   - 只保存 `custom_prompt` 和 `selected_template`，不触发生成
   - 内部调用 `pipeline.update_asset_attributes()` 实现
2. `api.ts` (前端):
   - 新增 `saveAssetPrompt()` 方法
3. `CastWorkbenchModal.tsx`:
   - 新增 import: `useCallback`
   - 新增 `handleClose = useCallback()`: 关闭前如果 `promptDirty` 则调 `saveAssetPrompt`
   - `handleClose` 放在条件 return 之前（满足 React Hook 规则）
   - X 关闭按钮和遮罩层关闭都替换为 `handleClose`

**保存时机汇总:**
- 点生成按钮 → 生成图片 + 保存 prompt + 保存 template
- 关闭窗口 → 只保存 prompt + template（不生成），仅 `promptDirty` 时触发

---

### MODIFICATION 7: 修复 useCallback 导入缺失和 Hook 顺序问题

**Problem:**
1. `useCallback` 未从 react 导入，导致 `"ReferenceError: useCallback is not defined"`
2. `useCallback` 放在条件 return 之后，导致 `"Rendered more hooks than during the previous render"`

**Files Changed:**
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`

**Details:**
1. 添加 `useCallback` 到 react import:
   ```tsx
   import { useCallback, useEffect, useMemo, useRef, useState } from "react";
   ```
2. 将 `handleClose` (`useCallback`) 移到条件 return 之前:
   - 原位置: 在 `if (!isOpen || ...) return null` 之后
   - 新位置: 在 `if (!isOpen || ...) return null` 之前
   - 同时补全依赖数组: 添加 `prompt` 到依赖列表

---

### MODIFICATION 8: 修复系列共享资产的音色绑定、变更保存与音频合成逻辑

**Problem:**
在单集 Workbench 中编辑属于系列共享的角色（如绑定音色、删除变体、标星收藏）时，无法正确保存到系列数据中，或无法刷新前端状态；在生成单集镜头音频时，某些镜头因找不到系列角色而报错。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`
- `frontend/src/components/modules/Cast.tsx`

**Details:**
1. `pipeline.py` - `update_asset_attributes()`, `add_uploaded_asset_variant()`, `toggle_variant_favorite()`, `select_asset_variant()` 等:
   - 引入 `_find_asset_with_source` 辅助函数，自动判断资产是属于单集还是系列。
   - 增加 `_save_after_asset_mutation(source)` 方法，根据资产所属域自动写入 `projects.json` 或 `series.json`。
2. `pipeline.py` - `generate_audio()`:
   - 在为分镜匹配发言角色时，将单集本地角色列表与系列共享角色列表合并，以防止查找不到系列共享角色时抛出异常。未匹配到则优雅标记 `audio_error`。
3. `Cast.tsx` - `handleApplyVoice()`:
   - 绑定音色成功后，主动调用 `api.getProject(currentProject.id)` 重新获取最新的单集与系列数据，并乐观更新本地 Store 状态。
   - 绑定操作完成后触发 Toast 弹窗（成功/失败提示）。

---

### MODIFICATION 9: 修复系列资产生成时的艺术风格（Art Direction）丢失及 NameError 报错

**Problem:**
1. 生成系列资产时，用户选定的风格未生效（退回默认的二次元卡通风）。
2. 程序抛出 `"NameError: name 'effective_positive_prompt' is not defined"`。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `pipeline.py` - `create_asset_generation_task()`:
   - 将艺术风格的解析逻辑（单集自定风格 > 继承自系列风格 > 全局默认预设）提至任务创建的前置阶段。
   - 计算出 `effective_positive_prompt` 和 `effective_negative_prompt` 并强力注入到 Task Parameters 字典中。
2. `pipeline.py` - `_process_series_asset_task()`:
   - 从 params 中正确提取 `effective_positive_prompt` 和 `effective_negative_prompt`，确保异步线程生成时始终带有正确的风格后缀。

---

### MODIFICATION 10: 修复角色卡片及 Workbench 变体预览鼠标悬停事件不生效问题

**Problem:**
1. 角色卡片在鼠标悬停时，无法显示"音色设置"、"播放/暂停预览"与"查看历史"按钮。
2. 生成详情弹窗（Workbench）中，生成的图片变体在鼠标悬停时没有显示"点击设为参考"和"标星收藏"的操作遮罩。

**Files Changed:**
- `frontend/src/app/globals.css`
- `frontend/src/components/modules/Cast.tsx`
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`

**Details:**
1. `globals.css`:
   - 补充通用辅助样式类 `.hover-group` 和 `.hover-group:hover .hover-reveal`，用于强行控制鼠标悬停时的渐显行为（`opacity: 1` 和 `pointer-events: auto`）。
2. `Cast.tsx`:
   - 给 CastCard 容器增加 `.hover-group` 类，并为悬停显示的音色配置、播放器等子项附加 `.hover-reveal` 样式。
3. `CastWorkbenchModal.tsx`:
   - 给变体卡片容器增加 `.hover-group` 类，并将设为参考、星标收藏按钮等遮罩子项应用 `.hover-reveal` 样式。

---

### MODIFICATION 11: 万相 Wan2.7 新模型接口参数适配升级

**Problem:**
选用最新的 `wan2.7-i2v` / R2V 模型生成视频时接口返回报错，因为旧版入参字段与新版万相 API 不兼容。

**Files Changed:**
- `src/models/wanx.py`

**Details:**
1. `wanx.py` - `generate_video_task()` / `generate_r2v_video_task()`:
   - 添加 `wan2.7-` 前缀识别逻辑。
   - 针对万相 2.7 自动构建符合其最新规范的 media 列表（type 区分 `first_frame`、`driving_audio`、`reference_image` 等），并向下兼容老版本模型（Wan2.5/2.6）的入参格式。

---

### MODIFICATION 12: 优化故事板工作台提示词持久化与关闭时的乐观保存

**Problem:**
1. 故事板提示词在组件卸载或切换标签时常会丢失。
2. 页面重新加载后故事板视频预览没有展示最新生成的视频。
3. Workbench 中用户输入的自定义提示词在生成图片后被带 Style 后缀的完整提示词覆盖。

**Files Changed:**
- `frontend/src/components/modules/StoryboardR2V.tsx`
- `frontend/src/components/modules/storyboard-r2v/shotNodeHelpers.ts`
- `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`
- `src/apps/comic_gen/assets.py`
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `StoryboardR2V.tsx` - `useEffect` unmount 清理逻辑:
   - 在组件卸载时乐观写入 ProjectStore，确保组件重新挂载时 `frameToShotNode` 能读到最新的 `action_description`，避免文字闪退丢失。
2. `shotNodeHelpers.ts` - `frameToShotNode()`:
   - 将提示词取值策略修改为 `action_description` 优先，无手动编辑时才回退至 `visual_description`。
   - 按 `created_at` 降序对已完成的视频任务排序，提取最新生成的一项作为展示视频，而不是直接取列表首项。
3. `assets.py` - `generate_character()` / `generate_scene()` / `generate_prop()`:
   - 引入 `custom_prompt` 属性，在向大模型发送带 Style 后缀的 prompt 之前，先将用户输入的原始 prompt 存档到 `custom_prompt`，防止生成操作覆盖用户最初的工作。
4. `CastWorkbenchModal.tsx` - `handleClose()`:
   - 增加静默保存调用逻辑，在关闭窗口且 prompt 脏值检测（`promptDirty`）成立时，自动调用后端新接口保存原始 prompt 与 template。
5. `assets.py` - `generate_scene()` / `generate_prop()`:
   - 优化提示词拼接逻辑：若存在用户自定 prompt，不再累加冗余的名称和实体描述。

---

### MODIFICATION 13: 预览弹窗 Lightbox 遮挡问题修复

**Problem:**
在工作台弹窗内双击图片进行大图放大预览（Lightbox）时，大图会被工作台弹窗（z-index: 100）遮挡。

**Files Changed:**
- `frontend/src/components/shared/preview/LightboxProvider.tsx`

**Details:**
1. `LightboxProvider.tsx` - LightboxPortal:
   - 将 Lightbox 遮罩层及大图容器的 z-index 整体提升至 200 以上（200/201/202），确保图片大图预览始终置于屏幕最顶层。

---

### MODIFICATION 14: 配音情感指令中文自然语言化与兼容校验提示

**Problem:**
1. 原配音模块情感标签以英文（如 angry、happy）发送给 TTS 模型，语气变化不够生动自然。
2. 某些系统默认普通音色不支持情感指令，用户填入指令后无警示或提示。

**Files Changed:**
- `frontend/src/components/modules/storyboard-r2v/DialogueAudioRow.tsx`
- `src/apps/comic_gen/audio.py`
- `src/audio/tts.py`

**Details:**
1. `DialogueAudioRow.tsx`:
   - 建立 `EMOTION_INSTRUCTION_MAP` 映射表，将点击芯片的情感词转化为中文自然语言指令（例如 angry 转化为 "情绪：愤怒，语气激烈大声呵斥"），并与自由输入提示词拼接发送。
2. `audio.py` 与 `tts.py`:
   - 增加指令支持校验。若用户传递了 instructions 但所选音色不支持，记录 warning 日志，提醒用户切换到支持情感的高级音色（如 CosyVoice v3 或 Qwen3-TTS-Instruct）。

---

## 2026-06-04 | Modified by: Qoder

### MODIFICATION 15: 修复角色音色绑定在系列共享角色场景下保存失败的问题

**Problem:**
在 Cast 页面为角色绑定音色后，点击"应用"关闭弹窗，角色卡片仍显示"未绑定音色"。原因：后端 `bind_voice()` 只在 episode-local 的 `script.characters` 中查找角色，如果角色属于系列共享（series-shared），则查找失败抛出 `ValueError`；前端 catch 后仅 `console.error` 无用户提示，用户感知为"保存无效"。此外，即使后端返回了更新数据，前端直接用 `updateProject` 浅合并，对于 series-shared 角色的修改可能无法正确反映。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`
- `frontend/src/components/modules/Cast.tsx`

**Details:**
1. `pipeline.py` - `bind_voice()`:
   - 将手动遍历 `script.characters` 替换为调用已有的 `_find_asset_with_source()` 辅助函数，同时支持 episode-local 和 series-shared 两种角色来源。
   - 根据 source 判断保存位置：series-shared 角色调用 `_save_series_data()`，episode-local 角色调用 `_save_data()`。
2. `Cast.tsx` - `handleApplyVoice()`:
   - 绑定成功后不再直接使用后端 `bind_voice` 返回值更新 store，改为主动调用 `api.getProject(currentProject.id)` 重新获取完整项目数据（包含 series 合并后的最新角色信息），确保 series-shared 角色的 `voice_id` / `voice_name` 正确反映到前端。
   - 新增 `toast.success` / `toast.error` 用户反馈提示。
   - 新增 import: `toast from "@/store/toastStore"`。

---

### MODIFICATION 16: 修复 StoryBoard 镜头视频刷新后回退为第一次生成的问题

**Problem:**
在 StoryBoard（第4步）中，一个镜头多次生成视频（如3次）后，刷新页面或切换到其他步骤再切回来，镜头卡片上展示的视频变回第一次生成的，而不是最新一次。原因：`frameToShotNode()` 中 `latestCompleted` 使用 `Array.find()` 取数组第一个匹配项，而 `frameTasks` 默认按生成顺序排列（最早的在前），导致永远取到最早的。

**Files Changed:**
- `frontend/src/components/modules/storyboard-r2v/shotNodeHelpers.ts`

**Details:**
1. `shotNodeHelpers.ts` - `frameToShotNode()`:
   - 将 `latestCompleted` 的取值逻辑从 `frameTasks.find()` 改为先 filter 再按 `created_at` 降序排序，取排序后的第一项（即最新完成的视频任务）。
   - 修改前:
     ```js
     const latestCompleted = frameTasks.find(t => t.status === "completed" && t.video_url);
     ```
   - 修改后:
     ```js
     const latestCompleted = [...frameTasks].filter(t => t.status === "completed" && t.video_url).sort((a, b) => b.created_at - a.created_at)[0];
     ```

---

### MODIFICATION 17: 修复 StoryBoard 提示词切换页面后丢失的问题

**Problem:**
在 StoryBoard 中编辑镜头提示词后，切换到 Cast 再切回 StoryBoard，提示词恢复为系统默认值，用户编辑的内容丢失。存在两个 Bug：
1. `frameToShotNode()` 读取 prompt 时优先取 `visual_description`（AI 默认描述），导致用户手动编辑的 `action_description` 被忽略。
2. 组件卸载时虽然会发后端请求保存 pending 的 prompt，但没有同步更新 `projectStore`，导致组件重新挂载时 store 中的 `action_description` 仍是旧值。

**Files Changed:**
- `frontend/src/components/modules/storyboard-r2v/shotNodeHelpers.ts`
- `frontend/src/components/modules/StoryboardR2V.tsx`

**Details:**
1. `shotNodeHelpers.ts` - `frameToShotNode()`:
   - 将 prompt 取值优先级从 `visual_description || action_description` 改为 `action_description || visual_description`。
   - 用户手动编辑过的提示词（`action_description`）优先；只有从未编辑过或用户主动清空后保存，才回退到 AI 生成的默认描述（`visual_description`）。
2. `StoryboardR2V.tsx` - `useEffect` unmount cleanup:
   - 在组件卸载 flush 时，先同步乐观更新 `projectStore` 中的 `action_description`，确保即使后端请求尚未返回，组件重新挂载时 `frameToShotNode` 也能从 store 读到用户编辑的最新提示词。
   - 乐观更新逻辑：遍历 `promptPendingRef` 中所有 pending 的 shot，将其 prompt 写入对应 frame 的 `action_description` 字段，然后调用 `updateProject` 更新 store。

---

### MODIFICATION 18: TTS 情绪指令中文化与音色能力校验

**Problem:**
配音工作台选择情绪标签（如"愤怒"）后生成的 TTS 语音完全没有情感。原因：
1. 情绪标签以英文单字（angry/happy 等）发送，TTS SDK（CosyVoice v3 / Qwen3-TTS）的 `instructions` 参数需要自然语言指令。
2. 部分音色（CosyVoice v2 等）不支持 `instructions`，被静默忽略，用户无感知。

**Files Changed:**
- `frontend/src/components/modules/storyboard-r2v/DialogueAudioRow.tsx`
- `src/apps/comic_gen/audio.py`
- `src/audio/tts.py`

**Details:**
1. `DialogueAudioRow.tsx`:
   - 新增 `EMOTION_INSTRUCTION_MAP`，将情绪标签映射为中文自然语言指令（如 `"angry"` → `"情绪：愤怒，语气激烈大声呵斥"`）。
   - instructions 由情绪芯片指令 + 自由输入拼接后发送给后端。
   - 新增 `voiceSupportsInstruction` 状态，modal 打开时查询 `api.getVoices()`，当 `supports_instruction === false` 时显示黄色警告。
2. `audio.py` - `generate_dialogue()`:
   - 增加 instructions 非空但 voice 不支持时的 `logger.warning`。
3. `tts.py` - `_synthesize_cosyvoice()` / `_synthesize_qwen3()`:
   - CosyVoice 和 Qwen3 路径都加了 instructions 非空但 voice 不支持时的 `logger.warning`，避免静默忽略。

---

### MODIFICATION 19: 修复 Cast 换音色后配音工作台音色不同步

**Problem:**
在 Cast 页面给角色换了音色后，回到 Storyboard 配音工作台生成语音时仍然使用旧音色。原因：`bind_voice` 只修改找到的那份 character，但角色可能在两个地方各存一份（episode-local 和 series-shared，UUID 不同）。`frame.character_ids` 绑定的是其中一个版本，修改的可能是另一个版本。

**Files Changed:**
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `pipeline.py` - `bind_voice()`:
   - 修改完 target character 后，按名字匹配同步更新 counterpart 的 `voice_id` / `voice_name`：
     - 改 series-shared → 同时更新 episode-local 同名角色 + 双边保存
     - 改 episode-local → 同时更新 series-shared 同名角色 + 双边保存

---

### MODIFICATION 20: 修复配音工作台 regenerate 仍使用旧音色

**Problem:**
已生成过音频的分镜，在 Cast 换音色后点"重新生成"仍然使用旧音色；未生成过音频的分镜首次生成则能正确使用新音色。原因：前端 `api.generateLineAudio` 没有传 `voiceId` 给后端，后端只能靠 `frame.character_ids[0]` 自行查找角色的 `voice_id`，存在 episode-local / series-shared 查找差异风险。

**Files Changed:**
- `frontend/src/lib/api.ts`
- `frontend/src/components/modules/storyboard-r2v/DialogueAudioRow.tsx`
- `src/apps/comic_gen/api.py`
- `src/apps/comic_gen/pipeline.py`

**Details:**
1. `api.ts` - `generateLineAudio()`:
   - 新增可选 `voiceId` 参数，发送 `voice_id` 到后端。
2. `api.py` - `GenerateLineAudioRequest`:
   - 新增 `voice_id: Optional[str] = None` 字段。
   - `generate_line_audio` 端点传递 `voice_id` 到 pipeline。
3. `pipeline.py` - `generate_dialogue_line()`:
   - 新增 `voice_id` 参数。如有提供，临时覆盖 `speaker.voice_id` 用于本次生成（不持久化），确保 regenerate 使用前端指定的最新音色。
   - 添加 `logger.info` 记录 voice override 信息便于排查。
4. `DialogueAudioRow.tsx` - `handleGenerate()`:
   - 将当前 `voiceId` prop 显式传给 `api.generateLineAudio()`。

---

### MODIFICATION 21: 修复配音工作台音频播放使用浏览器缓存导致听到旧音色

**Problem:**
regenerate 后 TTS 已生成新音色的音频文件（覆盖旧文件），但点击"试听TTS"按钮时仍然播放旧音频。原因：音频文件路径不变（`output/dialogue/{frame_id}.mp3`），浏览器 HTTP 缓存返回了旧文件。未生成过音频的 frame 路径是全新的，所以没有缓存问题。

**Files Changed:**
- `frontend/src/components/modules/storyboard-r2v/DialogueAudioRow.tsx`

**Details:**
1. `DialogueAudioRow.tsx` - `handlePlayAudio()`:
   - 使用 `getAssetUrlWithTimestamp(audioUrl, Date.now())` 替代 `getAssetUrl(audioUrl)`，给 URL 加上 `?t=时间戳` 参数，强制浏览器每次都从服务器重新加载音频文件，绕过缓存。
   - 新增 import: `getAssetUrlWithTimestamp from "@/lib/utils"`。

---

## 2026-06-13 | Modified by: TRAE

### MODIFICATION 22: 项目 Git 配置调整与代码提交整理

**Problem:**
需要将本地修改整理提交到 dev 分支，并配置 Git 远端地址。

**Details:**
1. **Git 远端配置:**
   - 将原 origin (`https://github.com/alibaba/lumenx.git`) 重命名为 `github`
   - 新增 origin: `git@github.com:lihao20050525/lumenx.git`（fork 仓库）
   - 创建 `dev` 分支用于日常开发

2. **提交整理（3 个 commit，均提交到 dev 分支）:**
   - `d37c5bf` feat: 后端多项修复与功能增强（7 files, +673 -334）
     - 涉及: `pipeline.py`, `assets.py`, `models.py`, `api.py`, `audio.py`, `tts.py`, `wanx.py`
   - `efeba2e` feat: 前端多项修复与功能增强（8 files, +146 -43）
     - 涉及: `api.ts`, `globals.css`, `Cast.tsx`, `StoryboardR2V.tsx`, `CastWorkbenchModal.tsx`, `DialogueAudioRow.tsx`, `shotNodeHelpers.ts`, `LightboxProvider.tsx`
   - `c9988e3` chore: 更新 `.gitignore` 和 `requirements.txt`（2 files, +6 -1）

3. **`.gitignore` 更新:**
   - 新增 `.codebuddy/` 和 `.qoder/` 忽略规则
   - 移除 `ai_modifications.log` 的忽略（改为提交跟踪）

4. **`requirements.txt` 更新:**
   - 启用 `openai>=1.0.0` 依赖（取消注释）

5. **未提交的文件:**
   - `frontend/package-lock.json`: 不提交（每次 `npm install` 自动生成）
   - `frontend/yarn.lock`: 已删除（项目已切换到 npm）

6. **注意事项:**
   - Git 作者配置为 `Mike4Ellis <1007062267@qq.com>`
   - npm registry 建议使用 `https://registry.npmmirror.com`（阿里公共镜像）
   - 原阿里内部源 `registry.anpm.alibaba-inc.com` 需内网环境
