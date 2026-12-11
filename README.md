# 🎬 具身视频动作切点 API 体验台 & 请求生成器

<p>
  <a href="https://luoliwoshang.github.io/annotation-test/">
    <img src="https://img.shields.io/badge/🚀_在线立即体验-点击直接打开_Playground-0284c7?style=for-the-badge" alt="在线立即体验" />
  </a>
  <img src="https://img.shields.io/badge/纯前端单文件-零后端依赖-0f172a?style=for-the-badge" alt="零后端" />
  <img src="https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge" alt="MIT License" />
</p>

面向**具身智能机器人采集视频、工业工序动作切分**等严肃时间轴标注场景的**纯静态单页测试工具**：无需部署任何后端服务，支持**直接用内置双臂机器人 Demo 开箱体验**，也支持**一键拖入你自己的 `.mp4` 视频**直连七牛云多模态网关（**Gemini Vertex 原生视频** & **豆包 Seed 原生视频**），并弹窗一键复制标准请求体与调用代码。

<p align="center">
  <a href="https://luoliwoshang.github.io/annotation-test/">
    <img src="assets/playground-preview.png" alt="视频动作切点 API 体验台界面预览（点击进入在线体验）" width="100%" />
  </a>
</p>

---

## ⚡ 一键直达：两种方式即刻体验

👉 **在线入口：[https://luoliwoshang.github.io/annotation-test/](https://luoliwoshang.github.io/annotation-test/)**

### 方式 1：直接用内置「双臂开杯盖」Demo 零门槛体验
- **免 Key 即看交互效果**：打开页面默认载入公开 MIT 许可的 **ALOHA 双臂开杯盖（8.0s）** 真机视频，以及实测跑出的 **Gemini 4 Hydrogen** 与 **Doubao Seed 2.1 Pro** 切点快照。
- **点击色块跳秒核验**：视频正下方紧贴彩色动作时间轴（`grasp_cup → pry_lid → flip_lid → retract`），点击任意动作色块或表格行，上方视频自动跳到该动作的 `[start, end]` 区间精准回放。
- **填入 Key 实时重跑**：粘贴你的 API Key 点击 **「发起实测请求」**，即可现场感受不同模型的推理耗时、视频 Token 消耗与切点边界差异。

### 方式 2：上传你自己的本地视频实测业务切点
1. 打开 **[在线页面](https://luoliwoshang.github.io/annotation-test/)**，点击视频框右上角 **「选择本地 MP4 视频」**（或直接把你的 `.mp4` 拖入播放器下方虚线框，建议 `≤ 30 MB`）。
2. 在右侧点击 **「载入通用自定义视频切点模板」**，按你的业务场景修改原子动作名称和起止物理判据（例如：`拿起 → 放置 → 撤回`）。
3. 选择 **Gemini 原生视频** 或 **豆包 Seed 原生视频**，填入 API Key 点击 **「发起实测请求」** —— 视频仅在你的浏览器本地内存中转为 `Base64` 直发模型网关，**不经过任何中间服务器**。

---

## 🧩 为什么适合严肃动作切点场景？

不同于泛泛的“视频内容摘要”，本工具内置工程级**物理切点定义范式（Task Cutpoint Schema）**：

| 阶段标签 (`label`) | 起始触发事件 (`start`) | 结束转换事件 (`end`) | 连续性约束 |
| --- | --- | --- | --- |
| `grasp_cup` | 双臂从两侧静止位开始向中央小杯移动 | 左夹爪到达杯身且**两指完全闭合夹稳**的时刻 | 起点 |
| `pry_lid` | `grasp_cup` 结束的同一时刻 | 右夹爪撬松杯盖边缘后**开始脱离后撤**的时刻 | `end == next.start` |
| `flip_lid` | `pry_lid` 结束的同一时刻（翻腕调姿） | 右夹爪二次掀盖结束、**张开开始撤离杯口**的时刻 | `end == next.start` |
| `retract` | `flip_lid` 结束的同一时刻 | 右夹爪退回等待位姿**完全停止运动**的时刻 | `end == next.start` |

页面会自动检查模型输出的相邻动作是否严格满足 **`end == next.start` 首尾无缝共享切点**，并高亮核验返回体中的 **`VIDEO` 模态 Token 用量**，杜绝视频未生效导致的文本幻觉。

---

## 📐 模型返回 JSON 格式与自定义 `label` 支持

上传你自己的视频并自定义 Prompt 时，**页面不绑定任何固定动作标签**——只需让模型输出如下标准 JSON，可视化时间轴与跳秒表格即可全自动渲染：

```json
{
  "summary": "画面操作与完成情况简述",
  "segments": [
    {
      "start": 0.0,
      "end": 2.4,
      "label": "拿起锅具",
      "result": "成功"
    },
    {
      "start": 2.4,
      "end": 6.8,
      "label": "放置到炉头",
      "result": "成功"
    }
  ]
}
```

- **任意自定义 `label` 自动着色**：支持任意中文、英文、带空格或编号的自定义动作名称，不限类别数量；多轮循环作业（如 `抓积木 → 放积木 → 抓积木 → 放积木`）中，相同 `label` 会自动锁定同一种颜色。
- **宽容字段别名与时间格式兼容**：即使你修改 Prompt 后模型返回了顶层数组 `[...]`，或使用了常见别名字段，前端解析器也会自动归一化识别：
  - 列表字段：`segments`（推荐），兼容 `steps` / `actions` / `events` / `clips`
  - 标签字段：`label`（推荐），兼容 `action` / `step` / `name` / `category`
  - 起止时间：`start` / `end`（推荐相对 `0.0` 秒的浮点数），兼容 `start_time` / `end_time`、`startTime` / `endTime` 以及 `"01:12.5"` 分秒字符串
  - 结果状态：`result`（可选，如 `"成功"` / `"失败"` / `"空抓"`，兼容 `status`，缺省默认为 `"成功"`）

---

## 🔌 双协议原生视频直连与「留空 Base64」代码复制

点击页面上的 **「查看 / 复制请求体与代码」** 即可打开开发者弹窗，一键复制适配当前页面配置的标准代码：

| 对比维度 | Gemini 原生视频 (Vertex 协议) | 豆包 Seed 原生视频 (Chat 协议) |
| --- | --- | --- |
| **默认请求端点** | `POST https://api.qnaigc.com/bypass/vertex/v1/models/gemini-4-hydrogen:generateContent` | `POST https://api.qnaigc.com/v1/chat/completions` |
| **视频 Base64 字段** | `contents[0].parts[0].inlineData.data`（纯 Base64）+ `videoMetadata.fps` | `messages[0].content[0].video_url.url`（`data:video/mp4;base64,...`）+ `fps` |
| **思考强度配置** | `generationConfig.thinkingConfig.thinkingLevel` (`"HIGH"` / `"MEDIUM"` / `"LOW"`) | `thinking: {"type": "enabled"}` + `reasoning_effort` (`"high"` / `"medium"` / `"low"`) |
| **最大输出预算** | `maxOutputTokens: 30000`（含思考 + 正文总预算） | `max_tokens: 30000`（正文预算） |
| **JSON 请求体复制设计** | 自动将 `"data": ""` 留空，清爽不卡编辑器，粘回代码直接拼 Base64 | 自动将 `"url": "data:video/mp4;base64,"` 留空，粘回代码直接 `+= b64` |

*(弹窗内同时提供已写好本地文件读取与 Base64 拼接逻辑的 **Python 零依赖标准库脚本** 与 **`cURL` 命令行脚本**，复制即跑。)*

---

## 💻 本地离线打开（可选）

除了直接访问在线链接，你也可以克隆仓库或单独下载 `index.html`，**完全无需安装 Node.js / Python**，双击即可在本地浏览器离线运行：

```bash
git clone https://github.com/luoliwoshang/annotation-test.git
cd annotation-test
open index.html   # macOS 直接打开（Windows / Linux 用浏览器打开 index.html 即可）
```

---

## 📄 开源协议与公开素材说明

- 本工具源码基于 **[MIT License](LICENSE)** 开源，与具体硬件厂商解耦，可自由修改集成。
- 默认演示视频 [`assets/aloha-cups.mp4`](assets/aloha-cups.mp4) 源自公开机器人数据集 `lerobot/aloha_static_cups_open`（MIT 许可），完整来源、版本与 SHA-256 记录见 [`assets/PROVENANCE.md`](assets/PROVENANCE.md)。
