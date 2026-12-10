---
tags:
  - Python
  - 爬虫
  - 分页
  - 数据清洗
  - CSV
---
# Py10 - 爬虫实战：TMDB 高分电影榜单分页采集

## 一、整体流程

```
榜单列表页（1~5 页）
  └─ 遍历每部电影 → 取详情页 href → 拼基础域名
       └─ 请求详情页 → xpath 定位各字段
            └─ 清洗（年份 / 日期 / 时长 / 多值拼接）→ 收进列表
                 └─ writerows 批量写 CSV
```

## 二、分页请求

榜单第 1 页和后续页 URL 规则不同：第 1 页固定地址，第 2 页往后带 `page` 参数占位符。

```python
TMDB_TOP_URL_1 = "https://www.themoviedb.org/movie/top-rated"
TMDB_TOP_URL_2 = "https://www.themoviedb.org/movie/top‑rated?page={page_num}"

def main():
    movie_info_list = []
    for page_num in range(1, 6):          # 1~5 页
        if page_num == 1:
            response = requests.get(TMDB_TOP_URL_1, timeout=60)
        else:
            response = requests.get(TMDB_TOP_URL_2.format(page_num=page_num), timeout=60)
```

- `range(1, 6)`：左闭右开，覆盖 1 到 5
- 第 2 页起用字符串 `format(page_num=...)` 把页码填进占位符
- `timeout=60`：给请求设超时，避免一直挂起

## 三、列表页取详情链接，拼域名

```python
document = html.fromstring(response.text)
movie_list = document.xpath("/html/body/.../div[@id='page_{page_num}']/div[1]/div/div")

for movie in movie_list:
    movie_urls = movie.xpath("./div/div/a/@href")   # 相对路径取链接属性
    if movie_urls:
        movie_info_url = TMDB_BASE_URL + movie_urls[0]   # href 是相对路径，拼基础域名
        movie_info = get_movie_info(movie_info_url)
        movie_info_list.append(movie_info)
```

- `./div/div/a/@href`：`@href` 取链接属性值（不是文本 `text()`）
- 详情链接通常是 `/movie/xxx` 相对路径，要拼上 `TMDB_BASE_URL` 才是完整地址
- `if movie_urls:` 防空列表解包报错

## 四、详情页抓字段

```python
def get_movie_info(movie_info_url):
    movie_response = requests.get(movie_info_url, timeout=60)
    movie_doc = html.fromstring(movie_response.text)

    movie_names   = movie_doc.xpath("//*[@id='original_header']/.../h2/a/text()")
    movie_years  = movie_doc.xpath("//.../h2/span/text()")
    movie_dates  = movie_doc.xpath("//.../div/span[2]/text()")
    movie_genres = movie_doc.xpath("//.../div/span[3]/a/text()")
    movie_runtimes = movie_doc.xpath("//.../div/span[4]/text()")
    movie_scores = movie_doc.xpath("//.../@data-percent")
    ...
    movie_info = {
        "电影名": movie_names[0].strip() if movie_names else "",
        "年份": get_movie_years(movie_years),
        "上映日期": get_movie_dates(movie_dates),
        "类型": ",".join(movie_genres) if movie_genres else "",
        "时长": get_movie_runtimes(movie_runtimes),
        ...
    }
    return movie_info
```

**取数保护：** xpath 结果是列表，取第一项前先判断列表非空，否则索引越界；空就给空字符串兜底。

## 五、数据清洗（独立函数）

原始抓到的文本带括号、格式不统一，把每种字段的清洗封装成独立函数，主流程保持清爽。

### 1. 年份：去括号

```python
def get_movie_years(movie_years):
    movie_year = movie_years[0].strip() if movie_years else ""
    return movie_year.replace("(", "").replace(")", "")
```

### 2. 上映日期：正则提取标准日期

```python
def get_movie_dates(movie_dates):
    movie_date = movie_dates[0].strip() if movie_dates else ""
    return re.search(r"\d{4}-\d{2}-\d{2}", movie_date).group()
```

- `re.search` 在字符串里找第一个匹配；`\d{4}-\d{2}-\d{2}` 匹配 `YYYY-MM-DD`
- `.group()` 取出匹配到的文本

### 3. 时长：小时 + 分钟换算成总分钟

```python
def get_movie_runtimes(movie_runtimes):
    movie_runtime = movie_runtimes[0].strip() if movie_runtimes else ""  # 2h 20m / 40m
    h_re = re.search(r"(\d+)h", movie_runtime)
    m_re = re.search(r"(\d+)m", movie_runtime)
    h = int(h_re.group(1)) if h_re else 0
    m = int(m_re.group(1)) if m_re else 0
    return h * 60 + m
```

- 分别用正则抓小时数、分钟数；抓不到按 0 处理
- `h*60 + m` 统一成分钟，便于后续统计排序

### 4. 多值拼接：类型、导演可能有多个

```python
"类型": ",".join(movie_genres) if movie_genres else "",
"导演": ",".join(movie_directors) if movie_directors else "",
```

- 列表用 `",".join(...)` 拼成一个字符串单元格，多个值用逗号隔开

## 六、批量写 CSV

```python
def save_movie_info_list(movie_info_list):
    with open(MOVIE_LIST_FILE, "w", encoding="utf-8", newline="") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=[
            "电影名", "年份", "上映日期", "类型", "时长", "评分", "语言", "导演", "简介"])
        writer.writeheader()
        writer.writerows(movie_info_list)   # 一次性批量写入整个列表
```

- `writerows()`：批量写多行，循环内不用一条条 `writerow`
- `fieldnames` 定义列顺序；列表里每个字典对应一行

---
## ⚠️ 避坑 Tips

### 1. 清洗逻辑封装成独立函数
- 年份、日期、时长各自一个函数，主流程只调函数；字段规则变化时改函数即可，不污染抓取流程

### 2. xpath 结果先判空再取第一项
- `movie_names[0]` 前判断列表非空，否则页面结构一变就索引越界；空值给 `""` 兜底

### 3. 详情链接是相对路径，要拼基础域名
- 抓到的 `href` 不带域名，直接请求会失败；`基础域名 + href` 拼完整 URL

### 4. 多值字段用 `",".join`，别直接写列表
- 直接把列表塞进单元格会带着方括号和引号；join 成纯字符串才是干净的表格值

### 5. 已知遗留：第二页之后抓不到
- 本案例中从第 2 页起 `page` 参数没有正确解析到（列表节点定位/参数规则问题），当时选择先放过；正式采集中要核对分页 URL 与列表节点 xpath 是否随页码变化

---
**小结：**
- 列表页循环分页 → 取详情 href 拼域名 → 详情页 xpath 抓字段 → 独立函数清洗（去括号 / 正则取日期 / 时长换算 / 多值 join）→ `writerows` 批量写 CSV

遗留问题：第 2 页之后页面参数没解析到，当时先放过了。
