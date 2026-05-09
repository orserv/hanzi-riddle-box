<div align="center">

# 🪄 汉字谜盒

**一个基于 AI 的汉字字谜互动游戏**

*与 AI 机器人猜字谜，在轻松互动中感受汉字的无穷魅力*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5--Turbo-412991?logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## 📖 项目简介

汉字谜盒是一款基于大语言模型的中文汉字字谜互动游戏。玩家与 AI 机器人进行实时对话式猜谜——AI 随机出一道经典字谜，玩家根据谜面猜出对应汉字，AI 会智能判题、给出提示或揭晓谜底。

项目后端采用 **FastAPI** 构建 RESTful API，前端使用原生 HTML/CSS/JavaScript 实现三栏式聊天界面，支持亮色/暗色主题切换，会话数据以 JSON 文件持久化存储。

## ✨ 功能特性

### 🎮 核心玩法
- **AI 出题**：基于大语言模型，随机生成经典、符合逻辑推理的汉字字谜
- **智能判题**：精准判断答案正误，答对即时夸奖，答错给出线索引导
- **提示系统**：玩家可主动请求提示，AI 给出简短线索但不泄露答案
- **谜底揭晓**：玩家说"公布答案"或"不知道"时，AI 揭晓谜底并解释
- **不重复出题**：会话内记忆已用谜题，确保题目不重复

### 📋 字谜类型
- **组合类**：如「一加一不是二」→ 王、「二人不是天」→ 夫
- **包含类**：如「一人在内」→ 肉、「口里有人」→ 囚、「田里长草」→ 苗
- **半取类**：如「半吃半拿」→ 哈、「半真半假」→ 值
- **象形类**：如「一口咬掉牛尾巴」→ 告、「三人又重逢」→ 众

### 💬 会话管理
- **新建游戏**：一键创建新的猜谜会话
- **游戏记录**：左侧栏展示所有历史会话，点击即可切换
- **会话持久化**：聊天记录自动保存为 JSON 文件，服务重启后不丢失
- **删除会话**：支持删除不需要的历史记录

### 🎨 界面设计
- **三栏布局**：左侧控制面板 / 中间聊天区域 / 右侧游戏简介
- **聊天气泡**：用户与 AI 消息分色展示，带头像标识
- **主题切换**：支持亮色 / 暗色两套主题，偏好自动记忆到 localStorage
- **加载动画**：AI 思考时展示弹跳圆点加载效果
- **消息动画**：消息气泡带淡入滑动动画
- **响应式设计**：移动端侧边栏可折叠

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| **Python 3.10+** | 后端开发语言 |
| **FastAPI** | 高性能 Web 框架，提供 RESTful API |
| **OpenAI SDK** | 对接大语言模型（GPT-3.5-Turbo / DeepSeek 等兼容接口） |
| **Pydantic** | 数据模型校验与序列化 |
| **Uvicorn** | ASGI 服务器 |
| **HTML/CSS/JS** | 原生前端，无框架依赖 |
| **JSON 文件** | 会话数据持久化存储 |

## 🚀 快速开始

### 环境要求

- [Python](https://python.org/) >= 3.10
- pip

### 安装与运行

```bash
# 克隆项目
git clone git@github_orserv:orserv/hanzi-riddle-box.git
cd hanzi-riddle-box

# 创建虚拟环境（推荐）
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
# 创建 .env 文件，填入以下内容：
# OPENAI_API_KEY_FREE0=your_api_key_here
# OPENAI_BASE_URL0=https://api.openai.com/v1

# 启动服务
python main.py
```

服务启动后访问 `http://localhost:8000` 即可开始游戏。

### 环境变量

| 变量名 | 说明 |
|--------|------|
| `OPENAI_API_KEY_FREE0` | OpenAI 或兼容接口的 API Key |
| `OPENAI_BASE_URL0` | API Base URL（支持 DeepSeek 等兼容接口） |

## 📁 项目结构

```
汉字谜盒/
├── main.py                 # FastAPI 后端入口（路由、会话管理、AI 交互）
├── a.py                    # 调试/测试脚本
├── requirements.txt        # Python 依赖清单
├── sessions/               # 会话数据存储目录（JSON 文件）
└── static/
    ├── index.html          # 前端页面（三栏布局）
    ├── style.css           # 样式（含亮色/暗色主题）
    └── app.js              # 前端交互逻辑
```

## 📡 API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/` | 访问前端页面 |
| `POST` | `/api/sessions` | 创建新会话 |
| `GET` | `/api/sessions` | 获取所有会话列表 |
| `GET` | `/api/sessions/{session_id}` | 获取指定会话详情 |
| `DELETE` | `/api/sessions/{session_id}` | 删除指定会话 |
| `POST` | `/api/chat` | 发送消息与 AI 交互 |

### 聊天接口示例

```json
// POST /api/chat
{
    "session_id": "2026-05-08_13-59-54",
    "message": "一口咬掉牛尾巴"
}

// 响应
{
    "code": 200,
    "message": "请求成功",
    "data": "太棒了！就是'告'字！要不要再来一题？"
}
```

## 🎯 游戏规则

1. AI 随机出一道字谜，格式为「谜面」（打一字）
2. 玩家在输入框中输入猜测的汉字并发送
3. AI 判断答案：
   - **答对** → 夸奖 + 揭晓谜底 + 询问是否继续
   - **答错** → 告知不对 + 给出简短提示 + 鼓励继续猜
4. 玩家可随时输入「提示一下」获取线索
5. 玩家可输入「公布答案」或「不知道」让 AI 揭晓谜底
6. 玩家可输入「换一题」或「再来一题」获取新谜语

## 📜 License

MIT

---

<div align="center">

**⭐ 如果觉得不错，请给个 Star 支持一下！**

</div>
