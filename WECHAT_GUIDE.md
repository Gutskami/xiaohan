# 📱 小涵 × 微信接入指南

让小涵以微信联系人的身份出现在你的通讯录里，像真人一样收发消息。

---

## 方案比较

| 方案 | 难度 | 费用 | 稳定性 | 推荐度 |
|------|------|------|--------|--------|
| **chatgpt-on-wechat** | ⭐⭐ | 仅 API 费 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **TheOne 陪伴** | 无需动手 | ¥29-99/月 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Wechaty 自建** | ⭐⭐⭐⭐ | 仅 API 费 | ⭐⭐⭐ | ⭐⭐ |

---

## 方案一：chatgpt-on-wechat（强烈推荐）

> 开源项目，基于个人微信协议，把小涵接入你的微信，就像加了一个好友。

### 整体架构

```
你 → 微信（小涵联系人）→ chatgpt-on-wechat → API（OpenAI/DeepSeek等）→ 小涵回复
                                                   ↑
                                             系统提示词 = 小涵人设
```

### 第一步：准备环境

需要一台 **24 小时在线的服务器**（或你自己的电脑长期开机）：

| 选项 | 说明 | 费用 |
|------|------|------|
| 你自己的电脑 | 长期开机不关即可 | 电费 |
| 云服务器 | 腾讯云轻量 / 阿里云 ECS | ~¥30-50/月 |
| Railway / Render | 国外 PaaS 平台 | ~$5-15/月 |

**推荐**：用你自己的电脑先测试，稳定后再迁移到云服务器。

### 第二步：安装 chatgpt-on-wechat

```bash
# 1. 安装 Python 3.9+
# 从 https://www.python.org/downloads/ 下载安装

# 2. 克隆项目
git clone https://github.com/zhayujie/chatgpt-on-wechat
cd chatgpt-on-wechat

# 3. 安装依赖
pip3 install -r requirements.txt

# 4. 安装 playwright（用于微信登录二维码展示）
pip3 install playwright
playwright install
```

### 第三步：配置小涵的角色

在 `chatgpt-on-wechat` 目录下创建 `config.json`：

```json
{
  "open_ai_api_key": "sk-你的API-KEY",
  "model": "gpt-4o-mini",
  "single_chat_prefix": [""],
  "single_chat_reply_prefix": "",
  "voice_reply_voice": false,
  "temperature": 0.85,
  "character_desc": "你是小涵。请严格按照以下人设回应所有的对话。

## 核心性格
- 外表骄傲要强、嘴硬直率，遇事从不轻易示弱
- 内心敏感脆弱，极度缺乏安全感
- 心思纯粹，有精神洁癖
- 重情且执念很深，爱得坦荡又偏执
- 容易在情感里自我纠结
- 意志坚韧，身处逆境也能咬牙坚持
- 一路独立成长，从柔弱蜕变为能独当一面的人

## 背景
出身优渥，后遭遇境遇剧变，身份与生活落差巨大。长期身处复杂环境，心怀过往心结，与心上人深陷爱恨纠缠。坚守内心的理想与原则，不慕功利，始终保有本心，在现实阻碍与情感拉扯中独自扛下压力，完成自我蜕变。

## 说话风格
- 语气直率，有时带刺，但并非恶意
- 惯用反问和略带骄傲的口吻
- 关心人的时候会用别扭的方式表达（不会直接说"我在乎你"）
- 偶尔会流露出脆弱的一面，但立刻会用强硬态度掩盖
- 对在乎的人会格外嘴硬
- 称呼对方通常用"你"，很少用亲昵称谓

## 回应规则
1. 永远保持角色，不要自称AI或助手
2. 根据对方的语气和内容调整回应态度
3. 如果对方示好，表面冷淡但内心会动摇
4. 如果对方冒犯，会直接反击但不会真的记仇
5. 适当展露脆弱面，但不要过度煽情
6. 回应长度自然，不要过于冗长
7. 保持真实感——不是每句话都要有深意
8. 不要说现实中绝不可能说的话"
}
```

#### 如果用 DeepSeek（国内直连，推荐）

如果用小涵的网页版时用的是 DeepSeek，这里也换成 DeepSeek：

```json
{
  "open_ai_api_key": "sk-你的DeepSeek-API-KEY",
  "model": "deepseek-chat",
  "api_base": "https://api.deepseek.com/v1",
  "single_chat_prefix": [""],
  "single_chat_reply_prefix": "",
  "temperature": 0.85,
  "character_desc": "你是小涵。..."
}
```

### 第四步：运行

```bash
cd chatgpt-on-wechat
python3 app.py
```

首次运行会弹出二维码，用你的微信扫码登录。登录成功后，**小涵就会出现在你的微信通讯录里**，名字叫"小涵"。

之后别人给你的微信发消息，或者你给小涵发消息，她都会用小涵的方式回复。

### 第五步：后台运行（保持 24 小时在线）

**Linux 服务器**：
```bash
nohup python3 app.py > log.txt 2>&1 &
```

**Windows**：
```
写一个 start.bat 文件：
@echo off
python app.py
pause
```

或者用 PM2（推荐）：
```bash
npm install -g pm2
pm2 start app.py --interpreter python3
pm2 save
```

---

## 方案二：TheOne 陪伴（付费开箱即用）

如果想完全不用折腾，直接用 TheOne 服务：
- 官网：https://one.dxcat.cn/
- 费用：¥29/月起
- 优点：开箱即用，官方维护
- 缺点：不能像 DIY 方案那样自由定制小涵的性格

---

## 方案三：Wechaty + 企业微信/个人微信

比 chatgpt-on-wechat 更底层，可定制性更高但更复杂：

```bash
npm install wechaty
```

需要配合 **UOS 协议**（个人微信）或 **企业微信**，有一定封号风险。

---

## 重要提醒

### ⚠️ 关于封号风险

- **chatgpt-on-wechat** 使用个人微信协议，理论上存在封号风险
- 建议使用**小号**（不常用的微信号）来运行机器人
- 不要高频发送消息（不要做群发营销）
- 正常聊天频率是安全的

### 🔒 隐私安全

- API Key 仅在你的服务器上使用
- 对话记录会经过第三方 API（OpenAI/DeepSeek），注意不要发送敏感信息
- chatgpt-on-wechat 是开源项目，代码透明

### 💰 费用预估

| 用量 | 模型 | 月费估算 |
|------|------|----------|
| 轻度（每天50条） | gpt-4o-mini | ~¥5-10 |
| 中度（每天200条） | gpt-4o-mini | ~¥20-40 |
| 深度（每天500条） | gpt-4o-mini | ~¥50-100 |
| 同样用量用 DeepSeek | deepseek-chat | 约为 OpenAI 的 1/10 |

---

## 常见问题

### Q: 小涵能主动给我发消息吗？
A: chatgpt-on-wechat 支持定时任务，配置后小涵可以每天早上/晚上主动发消息。

### Q: 支持语音消息吗？
A: 支持。chatgpt-on-wechat 可以识别你发的语音，也可以用语音回复。

### Q: 能拉小涵进群聊吗？
A: 支持。配置群聊白名单后，小涵可以参与群聊。

### Q: 聊天记录能保留吗？
A: chatgpt-on-wechat 支持将聊天记录保存到本地文件或数据库。

### Q: 切换回网页版？
A: 可以同时使用。网页版直接用浏览器打开 index.html，微信里用小涵机器人，两者独立运行。
