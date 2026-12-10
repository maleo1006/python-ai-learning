---
tags:
  - Python
  - 爬虫
  - requests
  - lxml
  - xpath
  - CSV
---
# Py09 - 爬虫入门：requests 请求、lxml/xpath 解析、CSV 存取

> 这一篇进入**网络爬虫**第一阶段：`requests` 发请求拿 HTML，`lxml` 的 `html.fromstring` 把网页转成可解析文档，`xpath` 定位元素取文本，最后用内置 `csv` 模块把结果存成表格。核心一句话：**发请求 → 解析 HTML → 定位取数 → 落盘 CSV。**

## 一、requests：发送 HTTP 请求

```python
import requests

target_url = "https://www.tiobe.com/tiobe-index/"
response = requests.get(target_url)   # GET 请求
# response.text      # 响应正文（HTML 字符串）
# response.status_code  # 状态码
```

- `requests.get(url)`：发 GET 请求，返回响应对象
- `response.text`：拿到 HTML 源码字符串
- 后续要带请求头（User-Agent 等）时，可在 `headers` 参数里加，模拟浏览器访问

## 二、lxml + xpath：解析 HTML

### 1. 把 HTML 转成可解析文档

```python
from lxml import html

document = html.fromstring(response.text)
```

`html.fromstring(...)` 把 HTML 字符串解析成一棵节点树，之后才能用 xpath 在树上定位。

### 2. xpath 定位语法

```python
# 解析表头
th_list = document.xpath("//*[@id='top20']/thead/tr/th/text()")

# 解析表格行
tr_list = document.xpath("//*[@id='top20']/tbody/tr")
for tr in tr:
    td_list = tr.xpath("./td/text()")   # 相对路径，从当前 tr 往下找
    print(td_list)
```

**xpath 路径要点：**

| 写法 | 含义 |
|---|---|
| `//` | 从全文任意层级找 |
| `/` | 从根节点 / 当前节点往下一级 |
| `[@id='top20']` | 按属性筛选节点 |
| `text()` | 取节点文本 |
| `./` | **相对路径**，从当前循环节点往下找 |

**关键坑：** 循环每一行 `tr` 取内部 `td` 时，必须用相对路径 `./td/text()`；如果写成 `//td/text()` 会跳出当前行、把整张表的 td 都取出来。

## 三、CSV 存取

CSV 是逗号分隔的纯文本表格，存爬虫结果最常用。有两种写法。

### 方式一：手写字符串拼接

```python
# 写
with open("csv_data/01.csv", "w", encoding="utf-8") as f:
    f.write("姓名,年龄,性别,爱好\n")
    f.write("张三,18,男,'唱,跳,篮球'\n")
    f.write("李四,19,女,足球\n")

# 读
with open("csv_data/01.csv", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

- 字段里本身带逗号（`唱,跳,篮球`）手写容易把列撑乱，要手动加引号处理
- 读的时候按行遍历，自己切分

### 方式二：内置 csv 模块（推荐）

```python
import csv

# 写：DictWriter 按字典写，表头由 fieldnames 定义
with open("csv_data/02.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["姓名", "年龄", "性别", "爱好"])
    writer.writeheader()                                   # 写表头
    writer.writerow({"姓名": "张三", "年龄": "18", "性别": "男", "爱好": "唱,跳,篮球"})
    writer.writerow({"姓名": "李四", "年龄": "19", "性别": "女", "爱好": "足球"})

# 读：DictReader 每行直接返回字典，列名做 key
with open("csv_data/02.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```

**为什么推荐内置模块：**
- `DictWriter` / `DictReader` 自动处理字段内的逗号、引号、换行，不用手工拼
- 读出来直接是字典 `{"姓名": ..., "年龄": ...}`，按列名取数

## 四、写 CSV 的两个固定参数

```python
open(..., "w", encoding="utf-8", newline="")
```

- `encoding="utf-8"`：中文不乱码
- `newline=""`：**必加**，否则 Windows 下每行之间会多出一个空行（csv 模块自己管换行）

---
## ⚠️ 避坑 Tips

### 1. 循环解析子元素用相对 xpath `./`
- `tr.xpath("./td/text()")` 只取当前行；误写 `//td` 会跨整表取数

### 2. CSV 优先用内置 `csv` 模块，别手写拼接
- 字段含逗号/引号时手写很容易错列；`DictWriter` 自动转义

### 3. 写文件记得 `encoding="utf-8"` 和 `newline=""`
- 不加编码中文乱码；不加 `newline=""` Windows 下出现空行

### 4. 先确认响应是不是预期 HTML
- 状态码、正文都可能被反爬拦截；解析前先打印 `response.text` 看看拿到的是不是目标页面

### 5. 遵守 robots 与请求频率
- 爬虫不要高频连续请求，正式采集要尊重网站规则和接口约定

---
**小结：**
- `requests.get` 拿正文 → `html.fromstring` 解析成树 → `xpath` 绝对路径定位行、相对路径取单元格 → `csv.DictWriter` 写表、`DictReader` 读表

Python 基础 py09，网络爬虫入门。
本篇入门爬虫：requests.get 发请求拿 response.text；lxml 的 `html.fromstring` 解析 HTML，xpath 用 `//` 全文找、`/` 下一级、`[@id=...]` 属性筛选、`text()` 取文本；循环 tr 取 td 必须用相对路径 `./td/text()`。CSV 对比了手写拼接和内置 csv 模块，推荐 `DictWriter/DictReader`，写文件加 `encoding="utf-8"` 和 `newline=""` 防空行。踩坑：相对路径写成 `//` 会把整张表的数据都捞出来。
