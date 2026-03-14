# MiGPT TTS API

> 让小爱音箱「按需播报」，openclaw可以说话了——通过简单的 HTTP API 触发播报

一个轻量级的 HTTP API 服务，将小米小爱音箱的 TTS 播报功能暴露为 RESTful API，方便从任何脚本、程序或服务触发语音播报。

## ✨ 特性

- 🎯 **简单易用**：一行 curl 命令即可触发播报
- 📦 **自动分段**：长文本自动分段播报，确保每段都能完整播报
- ⏱️ **智能等待**：根据文本长度动态计算等待时间，避免截断
- 🔗 **零依赖**：只需 Node.js，无需额外依赖
- 🚀 **稳定可靠**：基于 MiGPT-Next，复用已有的小米账号认证

## 🎯 应用场景

- 邮件通知播报
- 系统提醒（服务器重启、备份完成）
- 定时播报（天气、日程）
- 脚本自动化（cron 任务、监控告警）
- OpenClaw / Home Assistant 集成
- 任何需要语音播报的自动化场景

## 📦 前置要求

- Node.js >= 16
- MiGPT-Next 已安装并配置好小米账号
- 小爱音箱已连接并正常工作

## 🚀 快速开始

### 1. 安装 MiGPT-Next

```bash
# 克隆 MiGPT-Next 仓库
git clone https://github.com/idootop/migpt-next.git
cd migpt-next/apps/example
npm install

# 配置小米账号
cp config.local.js.example config.local.js
# 编辑 config.local.js，填入小米账号信息
```

### 2. 安装 MiGPT TTS API

```bash
# 克隆本仓库
git clone https://github.com/yourusername/migpt-tts-api.git
cd migpt-tts-api

# 复制 API 服务器到 MiGPT-Next 目录
cp tts-api.js /path/to/migpt-next/apps/example/
```

### 3. 启动服务

**开发模式：**
```bash
cd /path/to/migpt-next/apps/example
node tts-api.js
```

**生产模式（systemd）：**
```bash
# 复制 systemd 服务文件
cp systemd/migpt-tts-api.service /etc/systemd/system/

# 启用开机自启
sudo systemctl daemon-reload
sudo systemctl enable migpt-tts-api.service
sudo systemctl start migpt-tts-api.service

# 查看服务状态
sudo systemctl status migpt-tts-api.service

# 查看日志
sudo journalctl -u migpt-tts-api.service -f
```

### 4. 测试播报

```bash
# 简单播报
curl -X POST http://localhost:3000/speak \
  -H "Content-Type: application/json" \
  -d '{"text":"你好，世界"}'

# 长文本播报（自动分段）
curl -X POST http://localhost:3000/speak \
  -H "Content-Type: application/json" \
  -d '{"text":"这是一段很长的文本，会自动分段播报，确保每段都能完整播报。系统会根据文本长度动态计算等待时间，避免截断。"}'
```

## ⚙️ 配置

### 分段长度

默认每段 100 字，可根据需要调整：

```javascript
const CHUNK_LENGTH = 100; // 每段 100 字
```

### 等待时间

根据实际播报速度调整：

```javascript
const waitTime = Math.ceil(text.length * 0.27 + 1) * 1000;
```

- 实际播报速度约 0.27 秒/字
- 加 1 秒缓冲时间
- 可根据实际情况微调

## 📚 API 文档

### POST /speak

触发文本播报。

**请求：**
```http
POST /speak HTTP/1.1
Content-Type: application/json

{
  "text": "要播报的文字"
}
```

**响应：**
```json
{
  "success": true,
  "message": "播报成功",
  "chunks": 3,
  "totalLength": 287
}
```

**参数：**
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| text | string | 是 | 要播报的文本 |

## 🔧 集成示例

### OpenClaw 集成

```javascript
// OpenClaw 脚本中触发播报
const exec = require('child_process').exec;

function speak(text) {
  exec(`curl -X POST http://localhost:3000/speak -H "Content-Type: application/json" -d '{"text":"${text}"}'`);
}

// 使用示例
speak('系统重启完成');
```

### Bash 脚本

```bash
#!/bin/bash

# 播报函数
speak() {
  curl -s -X POST http://localhost:3000/speak \
    -H "Content-Type: application/json" \
    -d "{\"text\":\"$1\"}"
}

# 使用示例
speak "备份完成，共备份 100 个文件"
```

### Python 脚本

```python
import requests
import json

def speak(text):
    url = 'http://localhost:3000/speak'
    headers = {'Content-Type': 'application/json'}
    data = {'text': text}
    response = requests.post(url, headers=headers, json=data)
    return response.json()

# 使用示例
speak('任务执行完成')
```

### 定时播报（cron）

```bash
# 每天早上 8 点播报天气
0 8 * * * curl -s -X POST http://localhost:3000/speak -H "Content-Type: application/json" -d '{"text":"早上好，今天天气晴朗"}' > /dev/null 2>&1
```

## 🐛 故障排除

### 小爱音箱不播报

1. 检查 MiGPT-Next 服务是否正常运行
2. 检查小爱设备是否在线（米家 App）
3. 检查小爱设备音量是否正常
4. 查看服务日志：`sudo journalctl -u migpt-tts-api.service -f`

### 播报截断

1. 增加等待时间：调整 `chunkTimePerChar` 值
2. 减少分段长度：调整 `CHUNK_LENGTH` 值
3. 查看实际播报速度，根据情况微调

### 无法连接 API

1. 检查服务是否启动：`sudo systemctl status migpt-tts-api.service`
2. 检查端口是否被占用：`netstat -tlnp | grep 3000`
3. 检查防火墙设置

## 📝 系统要求

- Node.js >= 16
- MiGPT-Next
- 小米账号
- 小爱音箱pro

## 🔐 安全性

- 本地服务，默认监听 localhost
- 如需远程访问，建议配置反向代理（如 nginx）并添加认证
- 不暴露在公网，避免安全风险

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🙏 致谢

- [MiGPT-Next](https://github.com/idootop/migpt-next) - 核心功能实现


## 📞 联系方式

- GitHub Issues: https://github.com/yourusername/migpt-tts-api/issues


---

**让智能音箱真正智能化 🎯**
