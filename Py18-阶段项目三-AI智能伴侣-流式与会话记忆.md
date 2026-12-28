---
tags:
  - Python
  - Streamlit
  - 项目实战
  - 大模型
  - 流式输出
  - 会话记忆
  - session_state
---
# Py18 - 项目三：AI 智能伴侣（Streamlit + 流式输出 + 会话记忆）

> phase2 第三个实战项目：一个能记住上下文的 AI 聊天网页。Streamlit 做界面，OpenAI 兼容接口**流式**返回，历史消息带进请求实现多轮记忆，会话可新建/加载/删除并落盘 JSON。核心一句话：**`session_state` 管内存状态，JSON 文件管磁盘持久化；历史消息解包进 `messages` 实现记忆；流式用占位容器逐片刷新。**

## 一、功能与架构

- 自定义 AI 昵称、性格，system 提示词按设定生成
- 流式回复：文字逐段冒出来
- 会话记忆：把历史对话一起传给模型
- 会话管理：新建、保存、加载历史、删除，每个会话存 `sessions/*.json`

**两层状态：**

| 层 | 载体 | 作用 |
|---|---|---|
| 内存 | `st.session_state` | 当前运行期间保存 messages、昵称、性格、会话 id；脚本重跑后保留 |
| 磁盘 | `sessions/*.json` | 会话关闭/刷新后仍能找回，加载时读回 `session_state` |

## 二、初始化内存状态

```python
if "messages" not in st.session_state:
    st.session_state.messages = []
if "nick_name" not in st.session_state:
    st.session_state.nick_name = "小甜甜"
if "nature" not in st.session_state:
    st.session_state.nature = "活泼开朗的东北姑娘"
if "current_session" not in st.session_state:
    st.session_state.current_session = generate_session_name()
```

- `st.session_state` 像一个字典，存跨脚本重跑需要保留的值
- 首次运行键不存在才初始化默认值；之后每次交互重跑脚本，值还在

**会话标识：** 时间戳命名，避免重名：

```python
def generate_session_name():
    return datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
```

## 三、提示词按昵称和性格生成

```python
system_prompt = """
你叫%s，现在是用户的真实伴侣，请完全代入伴侣角色。
规则：
1．每次只回1条消息
2．禁止任何场景或状态描述性文字
3．匹配用户的语言
4．回复简短，像微信聊天一样
5．有需要的话可以用❤️🌸等emoji表情
6．用符合伴侣性格的方式对话

伴侣性格：
- %s

你必须严格遵守上述规则来回复用户。
"""
```

- `%s` 占位，调用时 `system_prompt % (昵称, 性格)` 填进去
- 性格和昵称由侧边栏输入，动态拼进 system，不同人设生成不同风格回复

## 四、会话持久化：保存 / 加载 / 删除

### 1. 保存到 JSON

```python
def save_session():
    if st.session_state.current_session:
        session_data = {
            "nick_name": st.session_state.nick_name,
            "nature": st.session_state.nature,
            "current_session": st.session_state.current_session,
            "messages": st.session_state.messages
        }
        if not os.path.exists("sessions"):
            os.makedirs("sessions")
        with open(f"sessions/{st.session_state.current_session}.json", "w", encoding="utf-8") as f:
            json.dump(session_data, f, ensure_ascii=False, indent=4)
```

- `os.path.exists` 判断目录，不存在 `os.makedirs` 创建
- `json.dump` 落盘；`ensure_ascii=False` 保中文、`indent=4` 格式化

### 2. 加载历史会话

```python
def load_session(session_name):
    try:
        if os.path.exists(f"sessions/{session_name}.json"):
            with open(f"sessions/{session_name}.json", "r", encoding="utf-8") as f:
                session_data = json.load(f)
                st.session_state.messages = session_data["messages"]
                st.session_state.nick_name = session_data["nick_name"]
                st.session_state.nature = session_data["nature"]
                st.session_state.current_session = session_name
    except Exception:
        st.error("加载会话失败!")
```

读回 JSON，把字段填回 `session_state`，再 `st.rerun()` 刷新页面渲染。

### 3. 删除会话

```python
def delete_session(session_name):
    try:
        if os.path.exists(f"sessions/{session_name}.json"):
            os.remove(f"sessions/{session_name}.json")
            # 删的是当前会话，就清空记忆并开新会话
            if session_name == st.session_state.current_session:
                st.session_state.messages = []
                st.session_state.current_session = generate_session_name()
    except Exception:
        st.error("删除会话失败!")
```

- `os.remove` 删文件；删的是当前会话时重置内存状态
- 列历史会话时判断的是 **sessions 目录是否存在**，不是某个 json 文件（踩过的坑）

## 五、侧边栏布局与会话列表

```python
with st.sidebar:
    st.subheader("AI控制面板")
    # 新建会话按钮
    if st.button("新建会话", ...):
        save_session()
        if st.session_state.messages:
            st.session_state.messages = []
            st.session_state.current_session = generate_session_name()
            save_session()
            st.rerun()

    session_list = load_sessions()
    for session in session_list:
        col1, col2 = st.columns([4, 1])   # 两列：加载按钮 + 删除按钮
        with col1:
            if st.button(session, key=f"load_{session}", ...):
                load_session(session)
                st.rerun()
        with col2:
            if st.button("", icon="❌", key=f"delete_{session}"):
                delete_session(session)
                st.rerun()
```

- `st.sidebar`：侧边栏区域
- `st.columns([4,1])`：把一行按比例分成两列
- `st.rerun()`：手动触发脚本重跑，刷新会话列表和消息
- 每个按钮 `key` 唯一，否则 Streamlit 会报组件键冲突

## 六、发消息：解包历史实现记忆 + 流式输出

```python
user_input = st.chat_input("请输入您要问的问题：")
if user_input:
    st.chat_message("user").write(user_input)
    st.session_state.messages.append({"role": "user", "content": user_input})

    response = client.chat.completions.create(
        model="deepseek-v4-pro",
        messages=[
            {"role": "system", "content": system_prompt % (st.session_state.nick_name, st.session_state.nature)},
            *st.session_state.messages   # 解包列表：把历史对话铺进 messages
        ],
        stream=True
    )

    # 流式：占位容器，逐片刷新
    assistant_message = st.empty()
    full_response = ""
    for chunk in response:
        content = chunk.choices[0].delta.content
        if content is not None and content != "":
            full_response += content
            assistant_message.chat_message("assistant").write(full_response)

    st.session_state.messages.append({"role": "assistant", "content": full_response})
    save_session()
```

### 1. 会话记忆怎么来的

- `*st.session_state.messages`：星号解包，把历史消息列表逐个铺成 messages 元素
- 模型每次都能看到 system + 全部历史 + 本次输入，所以记得上下文
- 回复生成后把 assistant 消息追加进历史，再保存

### 2. 流式输出解析

- `stream=True`：响应是一个迭代器，逐片返回
- `chunk.choices[0].delta.content`：当前分片的增量文本（可能为 None）
- 累加 `full_response`，每片更新一次展示区域

### 3. `st.empty()` 占位容器（关键坑）

- 错误做法：循环里反复 `st.chat_message(...)`，每片新建一个气泡 → 出现大量空白消息框
- 正确做法：`st.empty()` 先占一个空容器，循环内只更新这个容器的内容，气泡只出现一个、文字逐步变长

## 七、消息渲染

```python
for message in st.session_state.messages:
    st.chat_message(message["role"]).write(message["content"])
```

- `st.chat_message(role)`：按 user / assistant 渲染左右气泡；页面加载时把历史逐条画出来

---
## ⚠️ 避坑 Tips

### 1. 流式用 `st.empty()` 占位，别在循环里新建气泡
- 反复 `chat_message` 会产生一堆空白气泡；占位容器内反复写同一组件才是逐字追加效果

### 2. 会话列表判断目录是否存在，不是判断某个 json
- 列历史前确认 `sessions` 目录存在；写成判断当前会话文件存在会导致列表被清空

### 3. `json.dump` 中文要 `ensure_ascii=False`
- 不加会把中文转成 `\uXXXX` 乱码；同时 `indent=4` 便于查看

### 4. 记忆靠每次重放历史，模型本身不记住
- 每轮请求都要把历史解包进 messages；`session_state` 存历史，JSON 落盘恢复历史，两层缺一不可

### 5. 按钮 `key` 必须唯一
- 循环里生成多个按钮，用 `key=f"load_{session}"` 区分；重复键会报组件冲突

---
**小结：**
- `session_state` 内存状态 + JSON 磁盘持久化；侧边栏/列布局管理会话
- 提示词 `%` 填昵称性格；`*messages` 解包历史实现多轮记忆
- `stream=True` 遍历 `delta.content` 流式拼接，`st.empty()` 占位逐片刷新

py18,AI 智能伴侣项目（阶段项目三）
本篇整理 AI 伴侣聊天网页：Streamlit 界面 + DeepSeek 大模型。`session_state` 存昵称、性格、消息、会话 id，JSON 落盘到 sessions 目录做持久化；system 提示词用 `%s` 填昵称和性格；`*st.session_state.messages` 解包历史带进请求实现会话记忆。流式 `stream=True`，遍历 `chunk.choices[0].delta.content` 累加展示；侧边栏 `st.sidebar`、`st.columns` 两列做加载/删除按钮，`st.rerun()` 刷新。
避开三个坑：流式循环反复建气泡出空白框，改用 `st.empty()` 占位更新；删会话后列表清空，是加载判断写成了判断当前 json 文件、应判断目录；中文乱码靠 `ensure_ascii=False` 解决。理解了内存状态和磁盘持久化的区别。
