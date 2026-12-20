---
tags:
  - Python
  - 大模型
  - OpenAI兼容SDK
  - 提示词工程
  - 文件读写
  - JSON
---
# Py15 - 大模型首次调用、提示词工程与文件 / JSON 读写

> phase2 开篇：从 Python 基础跨入大模型应用开发。这一篇三件事——用 **OpenAI 兼容 SDK** 调通第一个大模型、理解提示词怎么写、再把文件读写和 `json` 模块巩固一遍（后面会话记忆、知识库存储都靠它们）。核心一句话：**密钥走环境变量 → 配 model/messages 发请求 → 从 `choices[0].message.content` 取回答；数据落盘用 `with open` 和 `json`。**

## 一、OpenAI 兼容客户端调用大模型

很多国产大模型（DeepSeek、通义等）都提供 **OpenAI 兼容接口**，用同一个 `openai` SDK，只换 `base_url`、`api_key`、`model`。
**这里我之前用的是免费的agnes，只是简单对话。**

```python
import os
from openai import OpenAI

# 构建客户端：密钥从环境变量读，不硬编码进代码
client = OpenAI(
    api_key=os.environ['AGNES_API_KEY'],
    base_url="https://apihub.agnes-ai.com/v1"
)

# 与大模型交互
response = client.chat.completions.create(
    model="agnes-2.0-flash",     # 模型名称
    messages=[
        {"role": "system", "content": "你是一名资深的足球AI助手，你的名字叫leo，请你使用专业的语气回答用户的问题"},
        {"role": "user", "content": "你是谁，你能帮我做什么？"},
    ],
    stream=False                  # 非流式：一次性返回完整回答
)

# 取返回文本
print(response.choices[0].message.content)
```

**逐段拆解：**

- `OpenAI(...)`：建客户端，`api_key` 鉴权、`base_url` 指向服务方地址
- `chat.completions.create(...)`：发起对话补全请求
- `messages`：消息列表，`role` 区分 `system`（设定角色规则）/ `user`（用户提问）/ `assistant`（模型回复）
- `stream=False`：非流式，等整段生成完一次性返回；`stream=True` 则逐段返回（项目三 ai_partner 用流式）
- `response.choices[0].message.content`：从第一个候选回答里取出文本

### 密钥与环境变量

- 密钥放环境变量，`os.environ['变量名']` 读取；**不要把 API Key 硬编码进代码**，避免提交到仓库泄露
- 调用报 401：检查密钥是否生效、请求头 `Authorization: Bearer {密钥}` 前缀是否漏了；用 Apifox 调试时确认对应环境已激活

## 二、提示词工程（Prompt）要点

提示词决定模型输出的质量和方向，几条实用原则：

1. **设定角色与能力**：开头告诉模型"你是谁、擅长什么"（system）
2. **明确核心请求与任务**：要做什么说清楚；复杂任务按步骤拆解
3. **指定风格语气**：专业 / 轻松 / 简洁，避免模型自由发挥跑偏
4. **明确输出格式**：要 JSON、列表、表格都说明白；必要时给示例
5. **给约束和边界**：什么能答、什么不能答、不知道怎么回（汉字谜盒的 system 提示词就是这套思路）

> system 消息在每次请求里都要带上；它是给模型定的"身份和规矩"，user 才是这一轮的具体问题。

## 三、文件读写：`with open()` 上下文管理器

`with open(...) as f:` 进入块自动打开、离开块**自动关闭**，不用手写 `try-finally` 释放资源。

```python
# 写文件：a 追加模式
with open("resources/静夜思.txt", "a", encoding="utf-8") as f:
    f.write("静夜思（李白）\n\n")
    f.write("床前明月光，\n")
    f.write("疑是地上霜，\n")
```

**打开模式：**

| 模式 | 含义 | 文件不存在 |
|---|---|---|
| `w` | 覆盖写入（write） | 自动创建 |
| `a` | 追加写入（append） | 自动创建 |
| `r` | 读取（read） | 报错 |

- `encoding="utf-8"`：显式指定编码，避免中文乱码
- `f.write(...)`：写入文本；`\n` 换行

## 四、`json` 模块：字典 / 列表与 JSON 文件互转

### 1. 写入：`json.dump`

```python
import json

user = {
    "name": "王林",
    "age": 20,
    "gender": "男",
    "hobbies": ["足球", "篮球", "跑步"]
}

with open("resources/user.json", "w", encoding="utf-8") as f:
    json.dump(user, f, ensure_ascii=False, indent=4)
```

- `json.dump(Python对象, 文件对象)`：把字典/列表序列化写进文件
- `ensure_ascii=False`：中文直接写入，不转义成 `\uXXXX`
- `indent=4`：缩进 4 空格，文件可读

### 2. 读取：`json.load`

```python
with open("resources/user.json", "r", encoding="utf-8") as f:
    user = json.load(f)      # JSON 文本反序列化成 Python 字典
    print(user)
    print(type(user))
```

- `json.load(文件对象)`：读回 Python 字典/列表
- 对应关系：JSON 对象 ↔ Python 字典，JSON 数组 ↔ Python 列表

### 两个方向别混

| 操作 | 函数 | 方向 |
|---|---|---|
| 写文件 | `json.dump(对象, f)` | Python → JSON 文件 |
| 读文件 | `json.load(f)` | JSON 文件 → Python |
| （字符串层面） | `dumps` / `loads` | Python ↔ JSON 字符串 |

---
## ⚠️ 避坑 Tips

### 1. 密钥不硬编码，走环境变量
- 代码里只写 `os.environ['XXX']`；提交仓库前确认密钥没被写进源码；401 先查密钥、Bearer 前缀和环境是否激活
### 2. 文件 IO 优先 `with open`
- 自动关闭释放资源，不用手写 finally；模式分清 `w` 覆盖、`a` 追加、`r` 读
### 3. 写 JSON 记得 `ensure_ascii=False`
- 否则中文全变成 `\uXXXX` 转义；`indent=4` 让落盘文件带缩进、便于人工查看
### 4. messages 角色顺序要对
- 先 system 定规矩，再放历史和 user；role 写错模型可能误解身份
### 5. 读 JSON 后按 Python 结构取数
- 读回来是字典/列表，用键名或下标取；别再当成字符串手动解析

---
**小结：**
- OpenAI 兼容 SDK：环境变量取密钥 → 配 base_url/model/messages → `create` 发请求 → `choices[0].message.content` 取回答
- 提示词：角色、任务、风格、格式、约束写清楚
- `with open` 管文件资源；`json.dump/load` 完成字典与 JSON 文件互转

py15大模型调用与文件/JSON 读写。
本篇整理了调通大模型，用 OpenAI 兼容 SDK 建客户端，密钥从环境变量读，配 base_url、model、messages，`stream=False` 非流式拿完整回答，从 `response.choices[0].message.content` 取文本。提示词工程记了设定角色、明确任务、指定风格、输出格式、约束边界五条原则。文件读写用 `with open`，`w` 覆盖 / `a` 追加 / `r` 读，显式 `encoding="utf-8"`。json 模块 `dump` 写字典、`load` 读回来，`ensure_ascii=False` 保中文、`indent=4` 格式化。踩坑：401 是 Authorization 漏了 Bearer 前缀、Apifox 环境没激活导致环境变量没生效；体会是密钥不要硬编码，优先环境变量。