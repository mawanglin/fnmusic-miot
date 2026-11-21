# fnmusic-miot

小米 / 红米智能音箱（小爱音箱）控制层，原生运行于 fnOS（飞牛音乐），不依赖 Docker。

以飞牛音乐为曲库与取流源，让局域网内的小爱音箱直接点播本地歌曲、收藏、音乐库，并通过语音口令播控。需要在线音源（QQ / 网易 / 酷狗 / 酷我）时可选装 `fnmusic-ext`；不装也完全可用，仅缺在线榜单与在线流。

## 功能特性

- 设备管理、播放 / 暂停 / 上下首 / 音量 / 进度拖动
- 语音口令：点播（`播放晴天`）、控制（`音量调到 30`）、自定义口令词（中文无乱码）
- 本地曲库：收藏、音乐库、全部歌曲；在线榜单（需 `fnmusic-ext`）
- 语音与面板搜索均直接接入飞牛音乐全库搜索，点击即播
- DLNA 投放、封面 / 歌词
- fnOS 桌面独立 app 入口
- AI 对话：自定义模型与角色、联网搜索开关、触发词约束；日期 / 天气问答带时间与城市锚点；长回答分段播报
- 飞牛音乐网关地址自动发现，端口可自定义（默认 8775 / 8776），网络瞬时失败自动重试

## 架构

| 目录 | 作用 |
|---|---|
| `miot-service/` | 控制层：Node 宿主（`host/`）、飞牛音乐适配（`adapter/`）、构建产物（`bundle/main.js`）、Vue 面板（`frontend/` → 构建到 `static/`） |
| `nodeconsole/` | 零依赖 Node 网关（替代旧 Python FastAPI 版 `webui/`）；`static/console.html` 仅保留 `/console` 兼容跳转 |
| `runtime/` | systemd 进程守护（`start.mjs`） |
| `packaging/fpk/` | fnOS 应用中心安装包定义（`manifest.in`、`build.sh`、`wizard/`、`cmd/`） |

控制层经本机 `trim_music` unix socket 读写飞牛音乐 API；面板经 8776 网关与 8775 控制层通信，token 由服务端注入，浏览器不持有。

## 上游项目

基于开源项目 [songloft-org/songloft-plugin-miot](https://github.com/songloft-org/songloft-plugin-miot) 衍生，复用其 miot 控制层核心思路与协议适配，针对 fnOS（飞牛音乐）做了原生运行化改造（去 Docker、去 Python 依赖、接入飞牛音乐搜索与取流）。需要通用（非飞牛音乐定制）的小爱音箱控制方案，请直接参考上游项目。

> 本项目不使用 Songloft 宿主，也不使用 `.jsplugin.zip` 插件格式；交付物只有 fnOS 独立应用（`.fpk`）。

## 依赖

- **必需**：飞牛音乐（`trim.music`）本体
- **随包附带，无需另装**（按架构分 `x86` / `arm` 两个包，装在应用目录 `opt/`）：

  | 依赖 | 版本 | 用途 |
  |---|---|---|
  | Node.js | v24 LTS（官方二进制，仅 `node` 本体） | 控制层与控制台网关运行时 |
  | Python | 3.12（python-build-standalone，精简版） | `fnmusic_token.py` 读取飞牛音乐登录会话（标准库 sqlite3） |
  | ffmpeg / ffprobe | 7.0（静态构建） | WMA / APE 等格式转码、变速、探针 |

  下载时校验官方 SHA-256 / md5。systemd 单元与守护进程把 `opt/bin` 放在 `PATH` 最前，并通过 `.env` 的 `FFMPEG_BIN` / `FFPROBE_BIN` 指向随包 ffmpeg；安装时不再要求应用中心装 Node.js。
- **可选增强**：`fnmusic-ext` —— 提供在线音源、在线榜单、边听边存

> miot 本身不打包任何 Python / npm 第三方依赖，反代与控制台均为零 npm 依赖的 Node 实现。

## 安装（推荐：fnOS 应用中心）

按 NAS 架构下载对应的包（x86 用 `-x86`，ARM 用 `-arm`），在 fnOS 应用中心「安装本地应用」即可：

- `fnmusic-miot-<version>-x86.fpk`
- `fnmusic-miot-<version>-arm.fpk`

安装时会自动检测飞牛音乐；`fnmusic-ext` 为可选，未安装将自动降级为纯本地曲库模式。

## 卸载时保留或删除数据

卸载向导里有一个开关「保留应用数据」，**默认开启**：

- **保留**：小米账号登录状态、设备与口令设置、令牌、日志都留在 `<appdata>/fnmusic-miot/var`，重新安装后自动沿用，无需重新登录小米账号。
- **关闭**：彻底删除上述数据，不可恢复。只会删除本应用自己的数据目录，飞牛音乐的数据不受影响；路径异常时拒绝删除。
- 旧版卸载时会多复制一份数据到 `<卷>/fnmusic-miot-data`：保留时不再产生新的副本，重装时若发现旧副本且当前没有数据会自动恢复，选择彻底删除时一并清理。

## 从源码构建

```bash
packaging/fpk/build.sh              # x86 + arm，产物在 dist/（只保留最新 2 个版本）
packaging/fpk/build.sh --arch x86   # 只打一个架构
```

脚本会在缺少 `miot-service/bundle`、`static` 时自动执行 `npm install` 与 `npm run build:all`，并下载随包依赖（缓存在 `packaging/fpk/.cache/`）。需要 bash、curl、rsync、npm、tar/xz。也可单独构建控制层：

```bash
cd miot-service && npm install --no-audit --no-fund && npm run build:all
```

`bundle/` 与 `static/` 为构建产物，已被 `.gitignore` 忽略。`miot-service/src/data/`（拼音表、节假日、口令表）取自 songloft-plugin-miot，**必须入库**：此前 `miot-service/.gitignore` 的 `data/` 把它误忽略，导致干净克隆无法编译。

## 首次进入引导

主界面顶部会根据状态提示下一步（判断逻辑在 `miot-service/frontend/src/setupGuide.ts`，有单测）：

1. **还没有小米账号** →「第 1 步：登录小米账号」，点「去登录」跳到 设置 → 设备 并滚动到「添加账号」（扫码 / 账号密码 / 手动 Token）。
2. **账号登录已失效** →「小米账号需要重新登录」。
3. **已登录但没有启用的音箱** →「第 2 步：启用要控制的音箱」，区分"没找到音箱"（请确认已绑定到该账号）和"没勾选音箱"。
4. 登录并启用了至少一台音箱后，提示自动消失。账号加载完成前不显示，避免误报。

## 飞牛音乐网关地址（自动发现 + 手动设置）

本应用经 fnOS 的 HTTP 网关访问飞牛音乐，网关端口因机器而异（6688 / 5666 / 51666 / 任意自定义），端口不对会表现为「歌曲加载失败 fetch failed」。合并上游 2.3.x 后分工如下：

1. **安装时**（`packaging/fpk/cmd/_common`，上游逻辑为主）：解析 `/usr/trim/etc/network_gateway_setting.conf`（兼容 JSON / key=value / ini），纠正脚本自动生成但已过时的 `FNMUSIC_BASE_URL`，保留用户手填的地址与「强制 HTTPS」固化的地址；fork 额外用随包 Node 跑 `miot-service/scripts/detect-gateway.mjs` 实地验证（请求 `/music/api/v1/initialization/state`，只采信飞牛音乐特有的响应）。
2. **运行时自动发现**（上游 `miot-service/host/gateway.mjs`）：基址探测失败时按「配置文件 → 环境变量 → 本机 LISTEN 端口 × 回环 / 所有 LAN IP」逐个验证，支持强制 HTTPS，命中后写回 `.env`；fork 额外在**已登录后**连接失败时也触发恢复并重试一次（`adapter/fnmusic.mjs` 的 `recoverBaseUrl`）。
3. **设置页**（fork，`miot-service/host/gateway-settings.mjs`）：探测不到时主界面会提示并引导到 **设置 → 飞牛音乐**，可「自动探测」「测试连接」，填写后离开输入框即保存，立即生效。手动地址（`<数据目录>/fnmusic-gateway.json`）优先于自动发现，不会被覆盖；「恢复自动探测」可清除。

相关接口（需令牌）：`GET /fnmusic/status`、`POST /fnmusic/test`、`/fnmusic/detect`、`/fnmusic/config`。测试见 `miot-service/tests/gateway.test.mjs`（`npm test`）。

## AI 模型连接（OpenAI / Anthropic 两种格式）

设置 → AI 设置 →「默认模型连接」同时供口令分析与 AI 对话使用：

- **服务商**：与 Octop（mawanglin.octop）的预设一致，共 41 个，下拉框可搜索。包括阿里云百炼 / Coding Plan / Token Plan、火山方舟 / Coding Plan / Agent Plan、腾讯云 TokenHub / Coding Plan / Token Plan / 混元 Token Plan / HAI、智谱及其 Coding Plan、Kimi 及 Kimi Coding Plan、MiniMax、DeepSeek、硅基流动、小米 MiMo、讯飞星辰 Token Plan、魔搭、OpenCode Zen / Go（两种格式各一个）、OpenAI、Anthropic、Gemini、Groq、OpenRouter、Ollama。不含需 ChatGPT 登录的 OpenAI (ChatGPT) 和只做向量的预设。默认模型选低延迟的 Flash/Lite 档；未连上服务商时，模型下拉框显示预设里的模型清单。
- **接口格式**（始终显示）：`OpenAI 兼容`（`/chat/completions`，`Authorization: Bearer`）或 `Anthropic`（`/v1/messages`，`x-api-key` + `anthropic-version: 2023-06-01`，可用自定义请求头覆盖版本）。选预设会自动带上格式；手动切换格式时，同系列有对应格式的预设（如 OpenCode）就切过去，否则转为「自定义」并保留地址，便于改成服务商的 Anthropic 入口。
- **API 地址**（始终显示，可改）：地址与某个预设一致时自动识别为该预设。
- 套餐类接入点（Coding / Agent / Token Plan）需单独开通，部分服务条款限定在编程或 Agent 工具中使用，请先确认。
- AI 对话选「复用默认连接」时格式跟随默认连接；选「独立连接」时可单独选接口格式。
- Anthropic 格式下口令分析、对话（含流式）、模型列表均可用；**联网搜索暂不支持**。
- 预设由 `miot-service/scripts/gen-ai-presets.py` 从 Octop 导出的 JSON 生成，同步方法见脚本开头说明。

## 播放频谱动画（默认关闭）

设置 → 播放 →「界面效果」→「播放频谱动画」。打开后，底部播放栏和点封面进入的播放页会显示随音乐跳动的频谱。

- 声音在小爱音箱上播放，网页拿不到实际音频，所以不是实时采样：每首歌第一次播放时，NAS 用随包 ffmpeg 解码分析一遍（实测 0.3–1.2 秒），得到每秒 20 帧、24 个频段的数据（一首 4 分钟的歌约 150KB），缓存在 `<数据目录>/spectrum/`（保留最近 300 首），网页按播放进度同步绘制，和实际声音可能有零点几秒偏差。
- 「频谱配色」可选彩虹（默认，低频红 → 高频紫）、海洋、日落、极光、霓虹和主题色；每根柱子自下而上由暗变亮。
- 暂停、切到后台标签页或系统开启「减少动态效果」时停止绘制；关闭开关时不请求任何频谱数据。

## 配置

- 语音口令、设备绑定、播放偏好、AI 模型与角色均在面板「设置」内配置，持久化于应用数据目录
- 端口默认 8775（控制层）/ 8776（控制台），在「设置 → 设备 → 服务端口」中可改，升级不会覆盖
- 调试端点：`http://<NAS>:<MIOT_PORT>/compat/status`、`/compat/library-search?q=关键词`
- 排障：面板「设置 → 工具箱 → 导出诊断日志」

## 开源协议

[MIT](./LICENSE)。
