---
tags:
  - Python
  - 数据分析
  - Pandas
  - DataFrame
---
# Py12 - Pandas 数据处理：表格读写、筛选、清洗、排序与分组聚合

> 爬虫把数据存成 CSV 后，这一篇用 **Pandas** 做数据分析：读表格 → 查看结构 → 选行列 → 过滤条件 → 清洗缺失/重复/异常 → 排序 → 分组聚合。核心一句话：**把数据读进 `DataFrame`，然后按"选择 → 过滤 → 清洗 → 排序 → 聚合"一步步得到结果。**

## 一、核心数据结构

| 结构 | 含义 |
|---|---|
| `DataFrame` | 二维表格，行 + 列，最常用 |
| `Series` | 一维序列，可理解为 DataFrame 的单列 |

**DataFrame 常见创建方式：** 字典列表、字典（列名 → 列表）、二维列表 + `columns`、元组列表 + 自定义 `index`。
**Series 创建方式：** 列表、元组 + 自定义 index、字典、从 DataFrame 取单列。

**常用属性：** 索引 `index`、列名 `columns`、值 `values`、元素个数 `size`、数据类型 `dtypes`、形状 `shape`。

## 二、数据读取与写入

```python
import pandas as pd

# 读：只取需要的列、指定索引列
df = pd.read_csv('csv_data/movie_list2.csv',
                 usecols=['电影名', '类型', '评分', '语言', '简介'],
                 index_col='评分')

# 写：index=False 不把索引列写进文件
# df.to_csv('csv_data/movie_list3.csv', index=False)
```

- `usecols`：只读取指定列，省内存
- `index_col`：把某列设成行索引
- `to_csv(..., index=False)`：导出时不写入自动生成的索引列

## 三、数据查看

```python
df.head(10)       # 前 10 行（默认前 5）
df.tail(10)       # 后 10 行（默认后 5）
df.info()         # 列名、类型、非空个数等信息
df.describe()     # 数值列统计概览（计数、均值、最值、分位数）
df.shape          # (行数, 列数)
```

## 四、数据选择：列、行（iloc / loc）

```python
# 单列 / 多列
df['电影名']
df[['电影名', '评分']]

# iloc：基于行号切片（不包含结束位置）
df.iloc[0:5]

# loc：基于行索引切片（包含结束位置）
df.loc['评分']
```

> `iloc` 按位置、`loc` 按标签；切片边界是否包含是两者最容易混的点。

## 五、数据过滤

```python
# 比较运算
df[df['评分'] >= 87]

# isin：多值匹配
df[df['语言'].isin(['西班牙语', '荷兰语'])]

# between：区间
df[df['年份'].between(1994, 2000)]

# 多条件组合：& 与，| 或，每个条件用括号包起来
df[(df['语言'].isin(['英语'])) & (df['评分'] >= 87)]

# str.contains：字符串模糊匹配（支持正则）
df[(df['类型'].str.contains('爱情|犯罪')) & (df['语言'].isin(['西班牙语', '荷兰语']))]
```

## 六、数据清洗

### 1. 缺失值

```python
df.dropna()                          # 删除缺失值所在行
df.dropna(axis=1)                   # 删除缺失值所在列
df.fillna("--")                     # 用指定值填充
df.ffill()                          # 用上一行的值填充
df.bfill()                          # 用下一行的值填充
```

### 2. 重复值

```python
df.duplicated()                     # 查看哪些行重复（所有列都相同）
df.duplicated(subset=['订单号'])     # 按指定列判断重复
df.drop_duplicates(subset=['订单号']) # 按列去重
```

### 3. 异常值与格式统一

```python
df['单价'] = df['单价'].abs()        # 绝对值修复负价格

# 字符串格式统一：日期斜杠换横杠
df['订单日期'] = df['订单日期'].str.replace('/', '-')
```

## 七、排序

```python
df.sort_values('销售数量', ascending=False)              # 单字段降序
df.sort_values('单价', ascending=True)                   # 单字段升序
df.sort_values(['单价', '销售数量'], ascending=[True, False])  # 多字段组合
```

- `ascending=True` 升序（默认），`False` 降序
- 多字段时 `ascending` 传一个列表，和列列表一一对应

## 八、分组聚合 groupby + agg

```python
# 单指标聚合
df.groupby('产品类别')['订单号'].count()   # 计数
df.groupby('产品类别')['销售数量'].sum()    # 求和
df.groupby('产品类别')['单价'].min()        # 最小
df.groupby('产品类别')['单价'].max()       # 最大
df.groupby('产品类别')['单价'].mean()      # 均值

# 多指标 agg：一次返回多个统计量
df.groupby('产品类别')['单价'].agg(['mean', 'max', 'min'])
df.groupby('产品类别').agg({'销售数量': 'sum', '销售金额': 'sum', '单价': 'mean'})
```

- `groupby(分组列)` 先按类别拆开，再对指定列做聚合
- `agg` 可以给不同列配不同聚合函数，一行出多指标结果

---
## ⚠️ 避坑 Tips

### 1. Pandas 大多返回新对象，要变量接收结果
- `dropna()`、`sort_values()`、`fillna()` 不会原地改原 DataFrame；不接返回值，原表不变，结果丢失

### 2. 多条件过滤每个条件都要加括号
- `&` / `|` 优先级高于比较运算，`(条件A) & (条件B)` 括号不能省，否则报错

### 3. `iloc` 和 `loc` 边界别搞反
- `iloc` 按行号、不含结束；`loc` 按索引标签、包含结束

### 4. 字符串操作用 `.str` 访问器
- 对整列做 `replace`、`contains`、`upper` 等，写 `df['列'].str.xxx`，不能直接对列调字符串方法

### 5. 读文件注意编码与列名
- CSV 中文乱码先确认 `encoding`；列名带空格或中文时取值要和文件里完全一致

---
**小结：**
- 读进 DataFrame → `head/info/describe` 摸结构 → `iloc/loc` 选行列 → 条件/`isin/between/str.contains` 过滤 → 清洗缺失、重复、异常 → `sort_values` 排序 → `groupby + agg` 分组聚合

Python基础py12，Pandas数据处理
这一篇记录 Pandas：DataFrame 二维表、Series 一维序列；`read_csv` 配 `usecols/index_col`，`to_csv(index=False)`；`head/tail/info/describe/shape` 看数据；`iloc` 按行号、`loc` 按索引选行；过滤用比较、`isin`、`between`、多条件 `&`、`str.contains`；清洗缺失值 `dropna/fillna/ffill/bfill`、重复值 `duplicated/drop_duplicates`、异常值 `abs()`、日期 `str.replace` 统一格式；`sort_values` 单/多字段排序；`groupby` 分组做 count/sum/min/max/mean，`agg` 一次多指标聚合。最大体会：Pandas 操作大多返回新对象，必须用变量接收结果才生效。
