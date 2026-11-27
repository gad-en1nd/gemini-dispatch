# gemini-media 详细用法

`$GM` 指 `scripts/gemini-media`。下面的参数都是官方 `gemini-api` 的原生参数（以 v0.5.0 为准），封装脚本原样转发。官方 CLI 还在 beta 阶段，参数可能变化，拿不准时运行 `$GM <命令> --help` 查看，以帮助输出为准。

## 通用
- **预览**：任何命令加 `--dry-run`，会打印将要发出的 HTTP 请求（不联网、不读钥匙串、不计费）。加 `-o json` 时输出机器可读的 JSON。
- **输出**：生成类命令（image、tts、music、video、transcribe）把文件写到 `--out`（文件或目录），stdout 打印 JSON 元数据，取其中的 `path` 字段。`--out` 的扩展名会被改成与返回的 MIME 类型一致，例如 tts 永远写成 `.wav`。
- **输入**：`-i` 可以重复使用，接受本地路径、`files/<id>`，以及 YouTube 链接（transcribe 不支持 YouTube）。单个请求的本地文件上限约 14 MB，更大的文件先上传：
  ```
  URI=$($GM files upload big.mp4 --wait -q .name)   # 文件保留 48 小时，单文件最大 2 GB，PDF 最大 50 MB
  $GM analyze -i "$URI" "问题"
  ```
- **长提示词**：tts 和 music 用 `-f 文件`；image、video、analyze 用 `--stdin` 读管道输入。**不加 `--stdin` 时，管道输入会被当成 JSON `--body` 解析。**
- **高级参数**：`--body '{...}'` 或 `--body @req.json` 可以直接写 Interactions API 的请求体，会与命令行参数合并，键重复时报错退出。先用 `$GM <命令> --schema | python3 -m json.tool | less` 查字段。schema 有约 90 KB，不要整段读进上下文。
- **退出码**：0 成功、1 运行或 API 错误、2 用法错误、3 认证错误、4 被付费保护拦下（封装脚本自己的退出码）。认证错误时不要重试，也不要自己去配置 key，停下来请用户检查 `gemini-api whoami`。
- **模型**：`$GM models` 打印离线目录，`$GM models list --all` 查账号实际可用的模型。下文的默认模型名会随版本更新，以 `--help` 里的 `Defaults:` 一行为准。

## 免费层能做什么（2026-11 实测，gemini-api v0.5.0）
| 命令 | 免费层 | 实测 |
|---|---|---|
| tts（单人、双人） | 可用 | 中文和英文都正常；6 秒左右的台词约 6–7 秒出结果，24 kHz 单声道 WAV |
| transcribe | 可用 | 双人对话的说话人、时间戳和中文都正确；4–8 秒 |
| analyze（PDF、YouTube） | 可用，但 `gemini-4-hydrogen` 经常 503 过载 | 封装脚本会自动换 `gemini-3.5-flash-lite` 重试；PDF 抽取和 YouTube 概括都正确，约 4–5 秒 |
| image | **不可用**：所有图像模型免费层额度为 0（报 `limit: 0 ... Free Tier`） | 需要开通结算；不想花钱就走订阅通道生图 |
| music、video | 未测（官方定位为付费功能） | 只验证了 dry-run 请求构造和 `--allow-paid` 拦截 |

免费层限额和可用模型会变，以 AI Studio 的 rate limit 页面为准。另外实测 `gemini-3.8-flash` 有一次 5 分钟都没有返回，所以封装脚本默认给单次请求加了 `--timeout 5m`。

## image：生图与改图
```
$GM image "提示词" --aspect-ratio 16:9 --image-size 2K --out assets/hero.png
$GM image "把背景换成雪夜" -i assets/hero.png --out assets/hero-snow.png        # 带参考图改图
$GM image "天空再暗一点" --previous-interaction-id <上一次的 response_id> --out assets/hero-v3.png   # 多轮编辑
```
- 比例：`1:1 2:3 3:2 3:4 4:3 4:5 5:4 9:16 16:9 21:9`，以及 `1:4 4:1 1:8 8:1`（极端比例不是每个模型都支持）。尺寸：`512 1K 2K 4K`，不传时为 1K。
- 模型：默认 `gemini-nano-banana-2.1`；`gemini-3.1-flash-lite-image` 更便宜；`gemini-3-pro-image` 适合排版和文字更复杂的画面。
- 默认输出 PNG。需要 JPEG 时加 `--output-mime-type image/jpeg`。
- 多轮编辑要用上一轮的 `response_id`（`-o json` 输出里有这个字段）。
- 提示词写法：主体、构图位置、风格、配色、光线、留白，以及"不要出现的东西"（文字、水印、Logo 等）都要写进提示词；没有单独的 negative prompt 参数。
- 和订阅通道怎么选：agy 生图走订阅额度、不另花钱，但只能出约 1376×768，不能指定尺寸。只有需要 2K/4K、精确比例、多轮编辑或特定图像模型时，才用这里。

## tts：配音
```
$GM tts -f script.txt --voice Kore --style "温暖、语速稍慢、像深夜电台" --out vo/intro.wav
$GM tts "主持人: 欢迎收听。 嘉宾 [兴奋]: 很高兴来到这里！" --multi-speaker "主持人=Kore,嘉宾=Puck" --out vo/dialogue.wav
```
- 输出 24 kHz 单声道 WAV。需要 mp3 时用 `ffmpeg -i a.wav -b:a 192k a.mp3` 转换。
- 文本会被逐字读出来。语气、情绪、表演指示放在 `--style`；多人台词里可以写成 `名字 [语气]: 台词`。
- `--multi-speaker` **最多 2 个说话人**。每段台词以 `名字:` 开头，名字必须与映射表里的一致。超过 2 人时分段生成，再用 ffmpeg 拼接。
- 预置音色（部分）：Kore（坚定）、Puck（轻快）、Zephyr（明亮）、Charon（沉稳）、Fenrir（激昂）、Aoede、Leda、Orus 等，共约 30 种，完整列表和试听见官方 speech-generation 文档。
- 中文能直接读。读音不准时，可以加 `--language zh-CN`。
- `--voice-prompt "描述"` 会按描述设计并**保存**一个自定义音色 `voice_<id>`，占用项目配额。只有用户明确要求固定音色时才用；之后用 `--voice voice_<id>` 复用。
- 更便宜、更快的模型：`-m gemini-3.8-flash-lite-tts`。

## music：作曲（付费保护）
```
$GM music "lo-fi hip hop，85 BPM，温暖的电钢琴和黑胶底噪，适合深夜学习，约 60 秒，无人声" --out audio/ --allow-paid
```
- 默认 `lyria-3.5`（完整歌曲结构）；`lyria-3-clip-preview` 适合短片段和节奏要求精确的场景；`lyria-3-pro-preview` 用于复杂的段落过渡。
- 提示词写清：风格、速度（BPM）、调性或情绪、主奏乐器、有没有人声（要歌词就把歌词写进去）、时长、用途。
- 输出格式以返回的 MIME 类型为准（通常是 wav 或 mp3），从 `-o json` 的 `path` 字段取文件路径。
- **先征得用户同意再加 `--allow-paid`**；第一次可以先加 `--dry-run` 给用户看请求内容。

## video：视频（付费保护）
```
$GM video "低机位慢推：夜里的写字楼楼顶，雨后地面反光，远处城市灯火" --aspect-ratio 16:9 --resolution 720p --out clips/roof.mp4 --allow-paid
ID=$($GM video "……" --async --allow-paid)              # 立即返回任务 ID，不等待
$GM video --resume "$ID" --out clips/roof.mp4 --allow-paid   # 之后取回结果
$GM video "镜头再往左摇" --previous-interaction-id <id> --out clips/roof-v2.mp4 --allow-paid   # 在上一段基础上编辑或续写
```
- 比例只有 `16:9`、`9:16` 两种；分辨率 `360p 720p 1080p 4k`，默认 720p。先用 360p 或 720p 试，满意后再出高分辨率。
- 默认模型 `gemini-omni-1.2-flash`，支持对话式生成和编辑。2026-11 实测，`models list --all` 里没有单独的 `veo-*` 模型，视频统一由 gemini-omni 系列生成。如果以后出现 `veo-*`，用 `-m` 指定即可。
- `-i` 可以传首帧图片或参考视频。
- 视频生成通常要几分钟，用 Bash 的 `run_in_background` 运行，或者用 `--async` 加 `--resume`。可以用 `--poll-timeout 20m` 调长等待上限。
- **先征得用户同意再加 `--allow-paid`**。这是最贵的命令，汇报时写明分辨率和条数。

## analyze：文档、图片、音视频、YouTube 分析
```
$GM analyze -i report.pdf "按章节总结要点，并列出所有数据表"
$GM analyze -i before.png -i after.png "两张图在布局上有什么差异"
$GM analyze -i https://www.youtube.com/watch?v=XXXX "00:30 到 02:00 讲了什么？列出关键论点和时间戳"
$GM analyze -i meeting.m4a --system "你是会议秘书" "列出决议和待办，标注负责人和时间点"
```
- 默认模型 `gemini-4-hydrogen`；它过载（503）时，封装脚本会自动换 `gemini-3.5-flash-lite` 重试一次（只在没有手动指定 `-m` 时生效）。很长的文档或需要深入推理时，用 `-m gemini-4-carbon`。
- stdout 只打印回答，可以直接重定向到文件：`> notes.md`。请求不会保存在服务端。
- 要结构化输出时，用 `--body` 传 `response_format` 加 JSON schema（见官方 README 里 `generate` 的例子）。
- 和订阅通道怎么选：agy 也能读本地的 PDF、图片和代码。**音频、视频、YouTube** 只能走这里；超长 PDF 也优先走这里。

## transcribe：转写与字幕
```
$GM transcribe -i interview.m4a --out transcripts/interview.md            # Markdown，带说话人和时间戳
$GM transcribe -i talk.mp4 --format srt --out talk.srt                     # 字幕
$GM transcribe -i a.mp3 -i b.mp3 --format json --out transcripts/          # 多个输入时，--out 是目录
```
- 格式：`md`（默认）、`text`、`json`、`srt`。`--no-speakers` 关闭说话人标注，`--no-timestamps` 关闭时间戳（对 srt 无效）。
- 音频默认用 `gemini-3.5-transcribe`，视频默认用 `gemini-4-hydrogen`。说话人和时间戳在单段 30 分钟以内最可靠，更长的录音先用 `ffmpeg -f segment` 切开。
- 不支持 YouTube 链接。YouTube 内容要转写时，改用 `analyze -i <链接> "逐字转写，带时间戳"`。

## 托管 agent（可选）
官方 CLI 还能启动 Google 托管的 Deep Research 等后台 agent，通过 `raw` 子命令透传：
```
RUN=$($GM raw agent run "调研 xxx，给出来源" --agent deep-research-preview-04-2026 --background -q .id)
$GM raw agent status "$RUN" -q .status
```
这类任务按 API 计费、耗时长，只在用户明确要求时使用。

## 费用控制清单
1. 能走订阅通道的先走订阅通道。
2. 第一次调用某个命令时先加 `--dry-run`。
3. 先出低配版本试（512/1K 图、360p/720p 视频、短音乐），确认方向后再出正式版。
4. 作曲、视频必须征得用户同意；批量调用（> 5 次）前也要先告诉用户次数。
5. `.gemini-runs/log.jsonl` 记录了每次调用，汇报时据此写明次数和模型。
