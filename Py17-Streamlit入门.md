---
tags:
  - Python
  - Streamlit
  - Web前端
  - AI应用界面
---
# Py17 - Streamlit 入门：纯 Python 快速搭建交互网页

> 大模型能调通后，需要一个界面给用户输入和展示结果。**Streamlit** 是一个用纯 Python 代码就能搭 Web 页面的库，不用写 HTML/CSS/JS，适合快速做演示原型和 AI 聊天 Demo。今天学页面配置、文本、媒体、表格和基础输入控件。

## 一、Streamlit 是什么、三步跑起来

Streamlit 把页面组件封装成 Python 函数，调用即渲染。上手三步：

1. **安装**：`pip install streamlit`
2. **搭页面**：用 Streamlit 的 API 写组件
3. **运行**：终端执行 `streamlit run xxx.py`，自动起本地服务并打开浏览器

> 特性：页面交互时脚本会从上到下重新执行一遍；输入控件的返回值就是用户当前的选择。

## 二、页面全局配置

```python
import streamlit as st

st.set_page_config(
    page_title="Streamlit入门",     # 浏览器标签标题
    page_icon="",                  # 标签图标
    layout="wide",                 # 布局：宽屏
    initial_sidebar_state="expanded",  # 侧边栏默认展开
    menu_items={}
)
```

- `set_page_config` 必须是脚本里第一个 Streamlit 命令，放在其他组件之前

## 三、文本组件

```python
st.title("Streamlit 入门演示")      # 大标题
st.header("Streamlit 一级标题")       # 一级标题
st.subheader("Streamlit 二级标题")   # 二级标题
st.write("布偶猫，被誉为“猫中仙女”……")  # 段落文字，也能输出变量、字典、Markdown
```

| 组件 | 用途 |
|---|---|
| `st.title` | 页面大标题 |
| `st.header` | 区块一级标题 |
| `st.subheader` | 区块二级标题 |
| `st.write` | 通用输出：文字、变量、数据都能渲染 |

## 四、媒体组件

```python
st.image("./resources/cat.png", width=200)  # 本地图片
# st.audio("...")   # 音频
# st.video("...")   # 视频
# st.logo("...")    # logo
```

路径按脚本当前目录写；图片、音频、视频用法同理，传文件路径即可。

## 五、表格组件

字典直接渲染成网页表格（键是列名，值是列数据）：

```python
students_data = {
    "姓名": ["王林", "李慕婉", "贝罗", "莫厉海", "石萧"],
    "学号": ["20260001", "20260002", "20260003", "20260004", "20260005"],
    "语文": [98, 90, 59, 29, 80],
    "数学": [88, 78, 65, 70, 39],
    "英语": [99, 89, 87, 59, 62],
    "总分": [285, 257, 211, 158, 181]
}
st.table(students_data)
```

- `st.table(字典/DataFrame)`：自动画成带表头的表格

## 六、输入控件

### 1. 文本输入框

```python
# 普通输入框
name = st.text_input("请输入姓名")
st.write(f"您输入的姓名为: {name}")

# 密码输入框：type="password" 隐藏显示
password = st.text_input("请输入密码", type="password")
st.write(f"您输入的密码为: {password}")
```

### 2. 单选按钮

```python
gender = st.radio("请输入您的性别", ["男", "女", "未知"], index=2)
st.write(f"您的性别为：{gender}")
```

- `st.radio(标题, 选项列表)`：返回用户选中的值
- `index=2`：默认选中第 3 项（从 0 开始）

> 控件返回值直接赋给变量，页面回显时用 `st.write` 输出；用户每次改动，脚本重跑，变量拿到最新值。

## 七、在 AI 应用里的位置

- Streamlit 做**前端界面**：输入框收问题、按钮触发、聊天/结果区域展示
- 后端逻辑（调大模型、查知识库）写在 Python 函数里，控件回调里调用
- 项目三 ai_partner、项目五 rag-project 的前端都是 Streamlit（侧边栏、会话列表、消息气泡）

---
## ⚠️ 避坑 Tips

### 1. `set_page_config` 要放在最前面
- 其他 Streamlit 组件调用之前先做页面配置，否则配置不生效或报警告

### 2. 控件返回值要接住
- `name = st.text_input(...)`，不接返回值就拿不到用户输入；回显用 `st.write`

### 3. 脚本会随交互重跑
- 每次点按钮、改输入，页面从上到下重新执行；要保留的状态放 `st.session_state`（项目三展开讲）

### 4. 资源路径相对脚本目录
- 图片等本地资源路径以运行脚本的目录为基准；路径不对先查工作目录

### 5. Streamlit 适合原型，不替代正式前端
- 复杂多页、精细交互仍需前端框架；AI Demo、数据看板用它最快

**小结：**
- 三步：安装 → 用 API 搭页面 → `streamlit run` 启动
- 文本 `title/header/subheader/write`、媒体 `image`、表格 `table`、输入 `text_input/radio`，控件返回值即用户选择



py17 Streamlit 入门
这一篇整理 Streamlit：纯 Python 搭 Web 页面，不用写 HTML/CSS。三步：`pip install streamlit` → 用 API 搭页面 → `streamlit run xxx.py` 启动。组件上，`set_page_config` 配标题/图标/宽布局/侧边栏；`title/header/subheader/write` 输出文本；`image/audio/video` 放媒体；`table` 把字典渲染成表格；`text_input` 普通输入、`type="password"` 密码框、`radio` 单选配 `index` 默认选中。Streamlit 搭演示原型和 AI 聊天 Demo 非常快，后端逻辑写进 Python 函数，控件里调用即可。
