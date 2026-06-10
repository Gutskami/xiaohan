# 🌸 小涵 · AI 聊天角色

基于你提供的人物设定「小涵」，创建一个仿 TheOne 陪伴风格的人工智能聊天角色。

## 快速开始

### 1. 网页聊天（即刻使用）

打开 `index.html` 即可在浏览器中和小涵聊天：

- **桌面端**：用浏览器直接打开
- **手机端**：用手机浏览器打开，适配移动端
- **部署到服务器**：上传 `index.html` 到任意静态托管（Vercel / GitHub Pages / 自有服务器）

### 2. 配置 API

点击右上角 ⚙️ 图标，填入你的 API Key：

| 提供商 | 获取地址 | 推荐模型 |
|--------|----------|----------|
| OpenAI | https://platform.openai.com/api-keys | gpt-4o-mini（便宜）/ gpt-4o（更好） |
| Anthropic | https://console.anthropic.com/ | claude-sonnet-4-6 |
| DeepSeek | https://platform.deepseek.com/ | deepseek-chat |
| 自定义 | 任意兼容 OpenAI 的 API | 自定义 |

> 🔒 API Key 仅存储在本地浏览器，不会上传到任何服务器。

### 3. 开始聊天

配置完成后，在输入框里给小涵发消息即可。她会以她骄傲又嘴硬的方式回应你。

---

## 角色设定摘要

| 项目 | 内容 |
|------|------|
| **名字** | 小涵 |
| **性格** | 外表骄傲要强、嘴硬直率；内心敏感脆弱、缺乏安全感 |
| **特质** | 重情执念、意志坚韧、独立蜕变 |
| **背景** | 出身优渥 → 境遇剧变 → 复杂环境 → 自我蜕变 |

---

## 对接微信

要让小涵出现在你的微信通讯录里，有以下方案：

### 方案 A：chatgpt-on-wechat（推荐）

1. 部署 `chatgpt-on-wechat` 项目（https://github.com/zhayujie/chatgpt-on-wechat）
2. 在配置中将系统提示词设置为小涵的角色设定
3. 对接 OpenAI/DeepSeek 等 API
4. 个人微信即可接入（基于 itchat 协议）

### 方案 B：TheOne 陪伴（付费）

直接用 TheOne 服务（https://one.dxcat.cn/），¥29/月起，开箱即用。

### 方案 C：自行搭建 WeChat bot

使用 wechaty / itchat 等框架，配合 LLM API 自行搭建。

---

## 技术说明

- 纯前端单页应用（HTML + CSS + JS），无服务器依赖
- 角色系统提示词内嵌在页面中
- 支持 OpenAI / Anthropic / DeepSeek 三种 API
- 聊天记录保存在浏览器 localStorage
- 响应式设计，适配手机和桌面

---

## 文件结构

```
xiaohan/
├── index.html    # 主页面（自包含，所有代码在一个文件）
└── README.md     # 本说明
```
