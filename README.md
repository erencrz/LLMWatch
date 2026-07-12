<div align="center">

# 👁️ LLMWatch

[![PyPI](https://img.shields.io/pypi/v/llmstat.svg)](https://pypi.org/project/llmstat/)
[![CI](https://github.com/camelyello-88/llmstat/actions/workflows/ci.yml/badge.svg)](https://github.com/camelyello-88/llmstat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

### 实时查看你的 LLM 调用到底花了多少钱。

一个现代、好玩的终端仪表盘，架设在你使用的**任何 OpenAI 兼容 API** 前面
（OpenAI、DeepSeek、OpenRouter、LiteLLM、vLLM、Ollama、你自己的网关……），
实时显示 token 用量、费用和延迟。无需修改 SDK。无需云端。无需账号。

`pip install llmstat` → 把 base URL 指向它 → 看着数字跳动。

<table>
<tr>
<td align="center"><b>浅色主题</b><br><img src="docs/light.svg" alt="LLMWatch 浅色主题" width="420"></td>
<td align="center"><b>深色主题</b><br><img src="docs/dark.svg" alt="LLMWatch 深色主题" width="420"></td>
</tr>
</table>

<sub>两种柔和配色主题 — 按 <code>d</code> 切换。按 <code>t</code> 切换今日/全部数据。</sub>

</div>

---

## 为什么选择 LLMWatch

你是一个用 LLM 开发产品的独立开发者 — 自部署模型、个人网关、几个按量付费的 API key —
在账单送到之前，你根本不知道自己花了多少钱。那些大型可观测平台（Helicone、Langfuse……）是为企业打造的：
托管服务、需要注册、满是仪表盘、还觊觎你的数据。**LLMWatch** 恰恰相反 —
为那些只想要一个数字的开发者而生：一个轻量本地代理，一个 SQLite 文件，一个漂亮的终端界面。

- 🪶 **零代码改动** — 它就是一个即插即用的代理。改一行 base URL 即可。
- 🔌 **不挑供应商** — 任何兼容 OpenAI API 的服务都能用。
- 🌊 **感知流式响应** — 从 SSE 数据块中读取用量，而不仅仅是普通响应。
- 💸 **费用，不只是 token** — 内置定价表，也可以自定义你用的费率。
- 🔒 **本地优先** — 你的提示词不会触达我们的任何东西。因为根本就没有"我们的任何东西"。

## 安装

```bash
pip install llmstat
```

## 60 秒快速体验（无需 API key）

```bash
llmstat demo      # 生成一些模拟的真实流量数据
llmstat dash      # 打开仪表盘
llmstat top       # 或者只看一行状态栏
```

按 `t` 在**今日**和**全部**之间切换，按 `r` 刷新，按 `q` 退出。

## 实际使用

**1. 启动代理**，架在你的供应商前面：

```bash
llmstat serve --upstream https://api.openai.com
# llmstat 代理 -> https://api.openai.com
# 把客户端的 base_url 指向：http://127.0.0.1:8787/v1
```

**2. 把客户端指向它** — 只需要改 base URL：

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8787/v1")  # 原来是真实 URL
client.chat.completions.create(
    model="gpt-5-mini",
    messages=[{"role": "user", "content": "你好"}],
)
```

**3. 在另一个终端窗口实时查看**：

```bash
llmstat dash
```

就这样。你的应用发起的每次调用都会显示 token 用量、费用和延迟。

### 给流量打标签（可选）

发送 `X-Llmstat-Project` 请求头，LLMWatch 会按项目分组统计花费 —
当一台机器驱动多个应用时非常方便。

### 修改或添加定价

模型价格经常变动。在 `~/.llmstat/pricing.json` 中自定义：

```json
{ "my-self-hosted-llama": [0.0, 0.0], "gpt-5.5-pro": [2.5, 15.0] }
```

数值为每 **100万** token 的美元价格：`[输入, 输出]`。

## 工作原理

```
你的应用 ──▶ LLMWatch 代理 ──▶ 真实 LLM API
                  │
                  └─▶ SQLite (~/.llmstat/usage.db) ──▶ 终端仪表盘
```

代理原封不动地转发请求，并从响应中读取标准的 `usage` 块
（对于流式响应，它会分流 SSE 数据并抓取最后的 usage 数据块）。
除了你看到的统计数据之外，不会把任何东西写入磁盘。

## 路线图

- [x] `llmstat top` — 单行实时状态栏（`--watch` 持续刷新）
- [ ] 预算与告警（每日花费达到 $X 时警告）
- [ ] 导出为 CSV / Prometheus
- [ ] 按项目、按 key 的分类视图

欢迎提想法和 PR — 看到感兴趣的问题？直接开一个 issue。

## 许可证

MIT © LLMWatch 贡献者
