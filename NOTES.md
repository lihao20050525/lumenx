# LumenX 项目备忘录

> 记录项目开发过程中的重要决策、注意事项和容易遗忘的配置信息。
> 最后更新：2026-06-13

---

## Git 配置

### 远端地址

| 名称 | 地址 | 用途 |
|------|------|------|
| `origin` | `git@github.com:lihao20050525/lumenx.git` | fork 仓库（默认远端，日常推送） |
| `github` | `https://github.com/alibaba/lumenx.git` | 上游原仓库（同步更新） |

### 分支策略

- `main` — 保持与上游同步，不直接修改
- `dev` — 日常开发分支，所有修改先提交到这里

### Git 作者

- 名称：`Mike4Ellis`
- 邮箱：`1007062267@qq.com`
- 已通过 `git config` 设置在项目级别

---

## npm 配置

- 包管理器：**npm**（已从 yarn 切换，yarn.lock 已删除）
- 推荐镜像源：`https://registry.npmmirror.com`（阿里公共镜像）
- 原内部源 `registry.anpm.alibaba-inc.com` 需要内网环境，外网无法访问
- `frontend/package-lock.json` 不提交到 Git（每次 `npm install` 自动生成）
- 启动命令：`npm install && npm run dev`

---

## 文件提交规则

### 不要提交的文件

| 文件/目录 | 原因 |
|----------|------|
| `frontend/package-lock.json` | npm install 自动生成，无需版本控制 |
| `frontend/yarn.lock` | 项目已切换到 npm，不再使用 yarn |
| `.agents/`、`.codebuddy/`、`.qoder/` | AI 工具工作目录，已在 .gitignore 中忽略 |
| `ai_modifications.log` | 已改为提交跟踪（见下方说明） |

### 需要提交的文件

| 文件 | 说明 |
|------|------|
| `ai_modifications.log` | AI 修改变更日志，记录每次 AI 修改的详细内容 |

---

## AI 协作规范

- AI 修改代码后，必须在 `ai_modifications.log` 中记录修改内容（文件、原因、详情）
- 不要对用户文件执行 `git restore` 等可能丢失修改的命令，不提交的文件只需在 `git add` 时排除即可
- 提交前先 `git status` 确认变更，与用户确认后再执行

---

## 依赖说明

- `openai>=1.0.0`：已启用（之前被注释，项目运行需要此依赖）

---

## 变更日志索引

所有 AI 修改的详细记录见 `ai_modifications.log`，包含以下主要修改：

1. 音频/视频配音合并超时修复（-shortest 参数）
2. 系列项目资产生成 404 修复
3. 场景/道具生成用户提示词传递
4. 用户提示词持久化保存（custom_prompt）
5. 角色模板选择持久化（selected_template）
6. 关闭窗口时自动保存提示词
7. useCallback 导入和 Hook 顺序修复
8. 系列共享资产音色绑定与保存修复
9. 系列资产生成艺术风格丢失修复
10. 角色卡片悬停事件修复
11. 万相 Wan2.7 模型接口适配
12. 故事板提示词持久化与乐观保存
13. Lightbox 预览遮挡修复
14. 配音情感指令中文化与校验
15. 角色音色绑定系列共享修复
16. StoryBoard 镜头视频刷新回退修复
17. StoryBoard 提示词切换页面丢失修复
18. TTS 情绪指令中文化与音色能力校验
19. Cast 换音色后配音工作台同步修复
20. 配音工作台 regenerate 旧音色修复
21. 音频播放浏览器缓存修复
22. Git 配置调整与代码提交整理
