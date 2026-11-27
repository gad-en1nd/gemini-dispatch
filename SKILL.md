---
name: gemini-dispatch
description: 把 Google Gemini 当成 Claude 的外援。编码实现、问答/第二意见、简单生图派给官方 Antigravity CLI（agy，用户自己的 Google AI 订阅，可选 Gemini 4 Hydrogen/Carbon/Neon/Orchestrator 及 agy 里的 Claude）；Antigravity 做不了的多媒体活——高分辨率生图/改图、单人或多角色配音（TTS）、作曲（Lyria）、视频生成（Omni/Veo）、长文档/音视频/YouTube 分析、音视频转写与字幕——走官方 Gemini API CLI（gemini-api，按 API key 计费）。用户说"让 Gemini 做/问问 Gemini/用 Antigravity"，或要生成图片、配音、音乐、视频，分析 PDF、录音、视频、YouTube，转写或出字幕时使用。
---

# gemini-dispatch：Claude 当架构师，Gemini 当工程师、顾问和多媒体工作室

## 两条通道，先选对
| 通道 | 脚本 | 计费 | 用来做 |
|---|---|---|---|
| Antigravity CLI（`agy`） | `scripts/agy-dispatch` | Google AI 订阅额度（不另花钱） | 编码实现、问答评审、简单生图（约 1376×768） |
| Gemini API CLI（`gemini-api`） | `scripts/gemini-media` | AI Studio API key，**按量计费**（部分模型有免费额度） | 2K/4K 生图与多轮改图、配音、作曲、视频、文档/音视频/YouTube 分析、转写 |

选择规则：
- 订阅通道能做的先走订阅通道。只有需要更高分辨率、指定比例、多轮改图，或者 agy 根本做不了（音频、视频、YouTube、转写）时，才走 API 通道。
- API 通道花的是用户的钱：**作曲和视频单价高，脚本默认拦下，必须先征得用户同意，再加 `--allow-paid`**。其余命令也要在汇报里写明调用了什么、调用了几次。
- 不要把 Antigravity 的登录令牌塞给 `gemini-api --access-token`，也不要用任何第三方反代（把订阅账号转成 API 的代理），社区有因此被封号的报告。

## 分工
- **Claude**：理解需求、定方案与接口、写任务说明或提示词、审改动、亲自验收、决定返工或接受。架构决策和验收不外包。
- **agy**：按任务说明实现并自测；回答问题、给评审意见；用内置 `generate_image`（Nano Banana 2）生图。
- **gemini-api**：无状态的单次调用。一条命令出一个文件（图片、音频、视频、字幕），或者一段分析结果。
- 不派：一两行的小改、需要本会话大量上下文才能做对的活——自己做更省。

## 首次使用（每台设备一次）
1. 本 skill 目录放在 `~/.claude/skills/gemini-dispatch/`；`scripts/` 下的脚本需要可执行权限（`chmod +x scripts/*`）。依赖 bash、python3（3.8+，只用标准库）。支持 macOS / Linux；Windows 请在 WSL 里用。两条通道互相独立，只装其中一条也能用。
2. **订阅通道**：装官方 Antigravity CLI（安装到 `~/.local/bin/agy`，之后后台自动更新）：
   ```
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```
   安装脚本最后会执行 `agy install` 修改 shell 配置（PATH、别名）。不想改的话，按脚本里的步骤手动下载、校验 SHA512，再把二进制复制到 `~/.local/bin/agy`。安装或复制这一步可能被自动审批拦下，这时请用户自己在终端执行。
   **登录必须由用户在终端里交互完成**：运行 `agy`，按提示完成 Google OAuth，再输入 `/exit` 退出。如果本机已登录 Antigravity 桌面 App，CLI 会共用钥匙串里的凭据，通常会自动登录。无交互模式不能登录，未登录时会报 `authentication required`。
   自检：`scripts/agy-dispatch --check`。
3. **API 通道**：装官方 Gemini API CLI：
   ```
   curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
   ```
   也可以从 GitHub Releases 下载对应平台的压缩包，用 `checksums.txt` 校验后，把 `gemini-api` 放进 PATH。
   **API key 必须由用户本人创建并配置**：在 Google AI Studio 建 key，然后用户自己在终端运行 `gemini-api configure --api-key "<key>"`（存进系统钥匙串）。Claude 不要替用户创建 key，不要经手 key 的明文，也不要替用户运行 configure。要用作曲、视频或超出免费额度的用量，还要在 AI Studio 给项目开通结算。
   自检：`scripts/gemini-media --check`（检查二进制、凭据来源，并调用一次不计费的模型查询）。
4. 可选：把两个脚本软链进 PATH（`ln -s ~/.claude/skills/gemini-dispatch/scripts/{agy-dispatch,gemini-media} ~/.local/bin/`）。下文 `$AD` 指 `agy-dispatch`，`$GM` 指 `gemini-media`。

## 一、订阅通道：agy-dispatch

### 用法
```
$AD -C <项目目录> [-m 档位] [-e 强度] tasks/T001-xxx.md      # 实现任务，stdout 打印 report.json
$AD --ask -C <目录> [-m 档位] [-e 强度] "问题"                # 问答/评审，只读，stdout 打印回答
$AD -C <目录> --resume <conversation_id> "返工意见"            # 续接同一会话
$AD --dry-run -m carbon -e high x                            # 只看会传给 agy 的模型参数
```
- 其他选项：`--mode auto|accept-edits|plan`、`--timeout 30m`、`--add-dir DIR`（可重复）、`--name SLUG`。
- 产物在 `<项目>/.agy-runs/<时间>-<slug>/`：`prompt.md`、`events.jsonl`、`result.json`（含 usage、耗时、模型）、`report.json`、`answer.md`、`conversation_id`、`stderr.log`。把 `.agy-runs/` 加进项目的 `.gitignore`。
- 退出码：0 done / 10 partial / 11 blocked / 1 agy 失败 / 2 用法错误。
- 任务通常要几十秒到十分钟，用 Bash 的 `run_in_background` 运行，等完成通知，不要 sleep 轮询。
- 报告格式见 `scripts/report.schema.json`：status、summary、files_changed、commands_run、tests、assets、open_questions、notes_for_architect。

### 选模型与推理强度（按任务挑最便宜够用的）
默认 `-m hydrogen -e medium`。**大多数任务用不到 Neon。**

| 任务 | 档位 `-m` | 强度 `-e` |
|---|---|---|
| 简单问答、查文件、解释代码 | hydrogen | low |
| 脚手架、样板代码、批量改名、依赖升级、写测试、小 bug | hydrogen | medium |
| 生图（不论多复杂，画图本身都由 Nano Banana 2 完成，模型只负责写提示词和自查） | hydrogen | medium；构图约束多、需要多轮自查时用 carbon/medium |
| 跨多个文件的功能开发、难定位的 bug、重构 | orch（Carbon 规划 + Hydrogen 执行；token 约为单模型的 2 倍） | 不适用 |
| 代码评审、方案第二意见、需要真正推理的问答 | carbon | medium（难题用 high） |
| 每一步都要最深推理的难题（算法、并发、复杂数学推导） | neon，或规划更强的 orch-neon | high；确实很难才用 xhigh |
| 想要 Claude 视角，又不想占 Claude 自己的额度 | sonnet / opus | medium |

- 强度：`low` < `medium` < `high` < `xhigh`。只有 Neon 和 Hydrogen 支持 `xhigh`，Carbon 最高 `high`（传 xhigh 时脚本会自动降为 high）。Orchestrator 的推理预算是固定的，不接受 `-e`。
- 也可以直接写 `agy models` 里的完整 slug（如 `gemini-4-neon-high`），这时强度已经写在名字里，`-e` 不生效。
- 套餐：Neon、Carbon、Orchestrator、Claude 5.5 需要 Google AI Pro 或 Ultra；Hydrogen 所有套餐都能用。账号是 Free/Plus 时只用 hydrogen。
- 额度分两个桶，每个桶都有周限额和 5 小时限额：所有 Gemini 模型共用一个桶，Claude 和 GPT 模型共用另一个桶。官方只说"任务越复杂消耗越多"，没有公布各档的消耗倍率。剩余额度可以在交互模式里用 `/usage` 查看。
- 参考实测（同一个小编码任务，单次，仅供量级参考）：hydrogen-low 14 秒、hydrogen-medium 17 秒、neon-medium 29 秒、carbon-medium 45 秒、orch 44 秒（token 约 2 倍）。问答类 hydrogen 约 15–25 秒。
- 官方会下线旧模型。写进长期脚本之前先跑 `agy models` 确认：模型名写错或已下线时会直接报错（exit 1），不会回退到别的模型。

### 能力与限制（实测）
- **编码**：在 `-C` 目录里读写文件、跑命令。`agy -p` 在沙箱可用时默认进 auto 模式，不需要额外授权。工作区就是 `-C`，需要读其他目录时加 `--add-dir`。
- **生图**：`generate_image` 原生输出 JPEG。16:9 约 1376×768，方图约 1024×1024，不能指定尺寸；需要 2K/4K 或精确比例时改走 `$GM image`。单次最多传 **3 张参考图**（`ImagePaths` 的 maxItems 为 3）。任务说明里要写明"先用工具打开参考图，再把它们传给 generate_image"、保存路径和格式；它会用 `sips` 或 PIL 转成 PNG。图片任务通常 2–8 分钟。
- **联网**：有 `search_web`、`read_url_content` 和整套浏览器工具。
- **问答**：用 `--ask`。**不要拿 `--mode plan` 做问答**：plan 模式会生成 implementation_plan.md 等人确认，不会直接回答。

### 流程
1. 写任务说明 `tasks/T<编号>-<slug>.md`：目标、背景、范围（要建或改的文件，以及**不许碰**的文件）、接口约定、可执行的验收命令。生图任务写清用途、尺寸、风格、配色、禁用元素和保存路径。
2. 按上表选档位，后台派发。会改同一批文件的任务要串行。
3. **验收**（报告只是 agy 的自述，不能当证据）：读 `report.json`；用 `git status` / `git diff` 查有没有改到范围外的文件（没有 git 时用 `find -newer 任务说明` 查）；自己重跑验收命令；图片用 Read 打开亲眼看，必要时拼成对比图。
4. **返工**：`--resume <conversation_id> "具体问题和期望"`，最多两轮。还不行就自己改，或者重写任务说明。
5. **向用户汇报**：做了什么、验了什么、哪些没验到、用的哪个模型和档位。

### 坑
- zsh 里 `$VAR` 不会按空格拆成多个参数，拼 agy 参数时用数组或函数，不要把参数塞进一个字符串变量。
- stream-json 的事件形如 `{"event":"result","result":{...}}`：载荷字段名和事件名相同，不叫 `payload`。
- 会话数据在 `~/.gemini/antigravity-cli/brain/<conversation_id>/`，生图的原始文件也在这里。
- 带参数的 prompt 必须加 `</dev/null`（脚本里已经加了），否则可能卡在等待 stdin。

## 二、API 通道：gemini-media

`gemini-media` 是对 `gemini-api` 的薄封装，参数与官方完全一致，只多做四件事：总是加 `--no-interactive`；生成类命令默认加 `-o json`，stdout 打印 `{path, mime_type, size_bytes, ...}`；在当前目录 `.gemini-runs/log.jsonl` 记一行调用日志；作曲和视频必须加 `--allow-paid` 才真的发请求。把 `.gemini-runs/` 加进项目的 `.gitignore`。

| 需求 | 命令 | 默认模型 |
|---|---|---|
| 生图 / 改图（指定比例、2K/4K、参考图、多轮编辑） | `$GM image "提示词" --aspect-ratio 16:9 --image-size 2K [-i 参考图] --out 路径` | gemini-nano-banana-2.1 |
| 配音（单人） | `$GM tts -f 台词.txt --voice Kore --style "语气" --out a.wav` | gemini-3.8-flash-tts |
| 多角色配音（最多 2 人） | `$GM tts "甲: …… 乙: ……" --multi-speaker "甲=Kore,乙=Puck" --out d.wav` | 同上 |
| 作曲（付费保护） | `$GM music "风格、乐器、速度、情绪、时长" --out ./ --allow-paid` | lyria-3.5 |
| 视频（付费保护） | `$GM video "镜头描述" --aspect-ratio 16:9 --resolution 720p --out v.mp4 --allow-paid` | gemini-omni-1.2-flash |
| 文档、图片、音视频、YouTube 分析 | `$GM analyze -i a.pdf [-i b.png] "问题"` | gemini-4-hydrogen |
| 转写 / 字幕 | `$GM transcribe -i 录音.m4a --format srt --out 录音.srt` | gemini-3.5-transcribe |
| 大文件（> 约 14 MB） | 先 `$GM files upload 大文件 --wait`，再用返回的 `files/<id>` 当 `-i` | — |

- **免费层（没开结算的 key）**：tts、transcribe、analyze 可用；**生图在免费层额度为 0**，所以没开结算时生图一律走订阅通道；music、video 本来就是付费功能。实测细节见 references/media.md 的“免费层”一节。
- 先加 `--dry-run` 预览请求（不联网、不读钥匙串、不计费），确认无误再去掉。
- 各命令的完整参数、提示词写法、模型挑选、费用控制和坑，见 [references/media.md](references/media.md)。用到某个命令前先读对应小节。
- 想看账号实际能用哪些模型（例如有没有开通 Veo）：`$GM models list --all`。
- 验收：生图用 Read 打开亲眼看；音频、视频至少用 `ffprobe` 或 `afinfo` 查时长和格式，必要时再用 `$GM analyze -i 产物 "描述内容"` 交叉检查；字幕抽查时间轴。
- 汇报：每次都写明用的是哪条通道、哪个模型、调用了几次；付费命令写明用户在哪一步同意的。
