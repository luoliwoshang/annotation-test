# 视频动作切点 API 离线体验与请求生成器 (Video Cutpoint Playground)

> **在线直接打开（GitHub Pages，免安装直连）**：**https://luoliwoshang.github.io/annotation-test/**

纯静态、零后端依赖的**多模态大模型视频动作切点识别体验与请求体生成工具**（既支持上方链接在线直用，也支持下载单文件 `index.html` 本地离线双击打开）。

适用于具身智能机器人操作视频、工业工序视频等**严肃时间轴切点场景**：内置标准物理切点规范示例，支持在浏览器本地导入任意单个 `.mp4` 视频自动转 `Base64` 直连七牛云 MaaS 双协议端点，并一键复制纯净请求体（Base64 留空供业务代码自行拼接）、`curl` 命令或 Python 脚本。

---

## 核心特性

1. **纯离线单 HTML 直连，零服务端**：无需启动 Node.js 或 Python 服务，双击打开 `index.html`（或通过 GitHub Pages 访问）即可直接在浏览器运行。API Key 与本地上传视频仅驻留当前浏览器内存。
2. **双协议原生视频直打与一键切换**：
   - **Gemini Vertex 原生视频协议**：`POST https://api.qnaigc.com/bypass/vertex/v1/models/gemini-4-hydrogen:generateContent`（`inlineData` + `videoMetadata.fps` + `thinkingConfig.thinkingLevel` + `maxOutputTokens: 30000`）。
   - **豆包 Seed 原生视频协议**：`POST https://api.qnaigc.com/v1/chat/completions`（`video_url` Base64 Data URL + `fps` + `thinking` + `reasoning_effort` + `max_tokens: 30000`）。
3. **严肃物理切点定义范式**：
   - 默认加载公开 MIT 许可的 **ALOHA 双臂开杯盖（8.0s）** 真机视频，预置 4 阶段首尾无缝共享切点规范（`grasp_cup → pry_lid → flip_lid → retract`，严格约束 `end == next.start`）；
   - 支持拖拽/选择本地任意单个 `.mp4` 视频（建议 `≤ 30 MB`），自由修改切点规范 Prompt 即时实测；
   - 内置双模型真实返回快照，未填 API Key 时亦可直接点击时间轴色块跳秒回放、预览双协议请求结构。
4. **开发者友好的请求体复制**：
   - **复制 JSON 请求体**：自动将冗长的视频 Base64 字符串留空（Gemini 为 `"data": ""`，Seed 为 `"url": "data:video/mp4;base64,"`），保持请求结构清爽不卡编辑器，开发者在代码中自行拼接 Base64 即可；
   - 同时支持一键复制完整可运行的 **Python 标准库脚本** 与 **`curl` 命令**。

---

## 快速使用

- **方式一 · 在线直接打开**：直接访问 **https://luoliwoshang.github.io/annotation-test/**
- **方式二 · 本地离线打开**：

```bash
git clone https://github.com/luoliwoshang/annotation-test.git
cd annotation-test
open index.html   # macOS 直接用浏览器打开（Windows 双击 index.html）
```

1. **体验默认案例或导入本地视频**：默认自动载入 `ALOHA 双臂开杯盖 (8.0s)`；点击视频区右上角「选择本地 MP4 视频」或将 `.mp4` 拖入虚线框即可替换为你的视频。
2. **选择协议与参数**：在顶部切换 `Gemini Vertex` 或 `豆包 Seed`，按需调整 `FPS`（默认 `4.0`）、思考强度（默认 `HIGH` / `high`）与最大输出预算（默认 `30000`）。
3. **运行或复制请求**：
   - 填入 API Key 点击 **「发起实测请求」**，下方自动渲染彩色动作切点时间轴（点击任意分段自动跳秒循环预览该动作区间）及输入/视频/思考/输出 Token 明细；
   - 在右侧 **「请求协议与代码复制」** 面板一键复制留空 Base64 的纯净 JSON 请求体、`curl` 或 Python 调用代码。

---

## 默认公开素材与开源许可

- 代码采用 [MIT License](LICENSE) 开源。
- 默认演示视频 `assets/aloha-cups.mp4` 来自公开数据集 `lerobot/aloha_static_cups_open`（MIT 许可），详细来源与 SHA-256 校验记录见 [assets/PROVENANCE.md](assets/PROVENANCE.md)。
