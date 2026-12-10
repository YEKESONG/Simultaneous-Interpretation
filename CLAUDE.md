# 项目约定（给 Claude Code 和协作者看）

## 协作方式
- 每完成一个小阶段，单独提交一次并推送到 `origin main`。
- 提交信息：`<type>(<scope>): [S<阶段号>] 中文标题`，正文写清楚“问题 / 做法 / 验证”。type 用 feat、fix、perf、docs、test、chore。
- 每个阶段同步在 `docs/DEVLOG.md` 追加一条中文记录（问题、做法、主要文件、验证、经验），并在它开头的进度清单里加一行。README（Windows 版 `README.md`、macOS 版 `README.macos.md`）只写给使用者看，不放开发进度。
- 提交前跑一遍 `.venv/bin/python -m pytest`（Windows 上是 `.venv\Scripts\python -m pytest`）。
- 只跟某一台开发机有关的说明（环境路径、重建命令等）写在不提交的 `CLAUDE.local.md` 里：@CLAUDE.local.md

## 运行环境
- `.venv` 是项目专属的环境：不继承系统包，依赖只按 `requirements.txt` 装（S39：借用共用环境的包，别的项目一装包就可能出问题）。
- 实时同传的识别模型默认用 large-v3-turbo（依据见 DEVLOG S12）。不要下载其他语音识别模型，需要换模型先问用户。
- `bench-asr` 的计时参照（`samples/*.ref.json`）由完整版 large-v3 生成，比较不同模型时沿用同一份，不要删。
- 翻译 API 的密钥只放在 `.env`，永远不要提交，也不要打印出来。

## Windows
Windows 部分在 Windows 11 实机上按清单测试通过（DEVLOG S27～S30）。改了 Windows 相关代码后，按 DEVLOG S30 记录的 10 项在 Windows 上回归测试，结果和那里的数字对比。用户看的安装说明在 `README.md`（GitHub 首页展示的就是它；macOS 版在 `README.macos.md`），实测和它不符的地方要同步修正。

## 不要提交
- `config.toml`、`.env`、`CLAUDE.local.md`、任何音频文件、`transcripts/`、`recordings/`、`bin/`。
- 真实录音只能在本地测试用，不能进仓库；录音里的原话和具体内容也不能出现在 DEVLOG、提交说明、测试数据和代码注释里（统计数字可以写；要举例子就编一句结构相同的）。
- 开发者的个人信息：开发机的环境细节、本机文件夹路径、个人邮箱等。仓库是公开的，提交历史也是：删掉文件不等于从历史里消失。

## 做真实内录测试之前
内录是系统级的：用 `afplay` 播放测试音频时，正在运行的其他同传实例也会录到、显示并翻译它（S14 踩过）。
播放之前先确认没有别的实例在跑（macOS：`pgrep -fl "simul_interp|si-audio-tap"`；Windows：`Get-CimInstance Win32_Process -Filter "Name like 'python%'" | Select-Object CommandLine`），测试的录音和记录写到临时目录（`--set recording.dir=… --set transcript.dir=…`），不要写进真实的录音文件夹。
