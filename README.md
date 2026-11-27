# gemini-dispatch

一个 [Claude Code](https://claude.com/claude-code) skill：让 Claude 当架构师，把活派给 Google Gemini。

*A Claude Code skill that lets Claude delegate work to Google Gemini: coding and Q&A through the official Antigravity CLI (your Google AI subscription), and media generation / understanding through the official Gemini API CLI (your AI Studio API key).*

| 通道 | 底层工具 | 计费 | 能力 |
|---|---|---|---|
| 订阅通道 `scripts/agy-dispatch` | 官方 Antigravity CLI（`agy`） | Google AI 订阅额度 | 编码实现、问答与评审、简单生图；可选 Gemini 4 Hydrogen / Carbon / Neon / Orchestrator，以及 agy 里的 Claude 模型 |
| API 通道 `scripts/gemini-media` | 官方 [Gemini API CLI](https://github.com/google-gemini/gemini-api-cli)（`gemini-api`） | AI Studio API key，按量计费 | 2K/4K 生图与改图、单人或双人配音（TTS）、作曲（Lyria）、视频（Omni / Veo）、PDF/音视频/YouTube 分析、转写与字幕 |

两条通道互相独立，只装一条也能用。本仓库只包含封装脚本和给 Claude 看的说明，不包含、也不分发任何 Google 的二进制文件。

## 安装

```bash
git clone https://github.com/<owner>/gemini-dispatch ~/.claude/skills/gemini-dispatch
chmod +x ~/.claude/skills/gemini-dispatch/scripts/*
```

然后按 [SKILL.md](SKILL.md) 里“首次使用”一节：

1. **订阅通道**：安装 `agy`，在终端里运行一次 `agy` 完成 Google 登录，再运行 `scripts/agy-dispatch --check`。
2. **API 通道**：安装 `gemini-api`，在 [Google AI Studio](https://aistudio.google.com/) 创建 API key，自己运行 `gemini-api configure --api-key "<key>"`，再运行 `scripts/gemini-media --check`。

依赖：bash、python3（3.8+，只用标准库）。支持 macOS / Linux，Windows 请在 WSL 里使用。

## 用法示例

装好后直接对 Claude 说，例如：

- “让 Gemini 实现 tasks/T003-xxx.md，用 orch 档位”
- “问问 Gemini 这个方案有什么问题”
- “用 Gemini 画一张 16:9、2K 的封面图”
- “把这段对话做成两个人的配音”
- “总结这个 YouTube 视频 3 分钟之后的内容”
- “把 interview.m4a 转成 srt 字幕”

Claude 会按 SKILL.md 选通道和模型档位、写任务说明、后台派发，并自己验收产物。

脚本也可以直接在命令行使用：

```bash
scripts/agy-dispatch --ask -m carbon "评审一下 src/cache.ts 的并发安全"
scripts/gemini-media image "a lighthouse at dusk, flat vector style" --aspect-ratio 16:9 --image-size 2K --out cover.png
scripts/gemini-media tts "A: Ready? B: Let's go." --multi-speaker "A=Kore,B=Puck" --out dialog.wav
scripts/gemini-media transcribe -i talk.m4a --format srt --out talk.srt
```

## 测试情况（2026-11，gemini-api v0.5.0，agy 1.5.18）

- 订阅通道：问答、编码任务、`--resume` 续接、生图都做过真实调用测试。
- API 通道（免费层 key）：单人和双人配音、转写（md / srt）、PDF 分析、YouTube 分析都做过真实调用测试。生图在免费层额度为 0，作曲和视频是付费功能，这三项只验证了 dry-run 请求和付费拦截。

## 安全与费用

- 只调用 Google 官方 CLI，不使用任何把订阅账号转成 API 的第三方反代；社区有因使用反代被封号的报告。
- API key 由用户自己创建、自己配置，存放在系统钥匙串里。skill 明确要求 Claude 不经手 key。
- `gemini-media` 对作曲和视频默认拦截，必须显式加 `--allow-paid` 才会真正发出请求；每次调用都会记录到 `.gemini-runs/log.jsonl`。

## 许可

MIT，见 [LICENSE](LICENSE)。`agy` 和 `gemini-api` 是 Google 的产品，各自适用其许可与服务条款。
