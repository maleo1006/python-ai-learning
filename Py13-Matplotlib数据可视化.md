---
tags:
  - Python
  - 数据分析
  - Matplotlib
  - 可视化
  - 折线图
  - 柱状图
  - 饼图
---
# Py13 - Matplotlib 数据可视化：折线图、柱状图、饼图与子图

> 数据处理完，用 **Matplotlib** 画图表。内容包括中文字体配置、折线图、`subplots` 多子图、柱状图、饼图，以及图片保存。核心一句话：**先配画布和字体 → 选图表类型 → 配标题/坐标/图例 → 保存或展示。**

## 一、基础配置：中文字体与画布

**中文乱码**是 Matplotlib 第一个坑：默认字体不含中文，标题和标签会显示成方框。

```python
import matplotlib.pyplot as plt

# 设置中文字体为黑体，解决中文乱码
plt.rcParams['font.sans-serif'] = ['SimHei']

# 画布尺寸：宽、高（英寸）
plt.figure(figsize=(10, 5))
```

## 二、折线图：`plt.plot`

模拟北京、西安两地 24 小时气温，画两条折线：

```python
plt.plot(x, y_bj, label='北京')    # 折线 + 图例标签
plt.plot(x, y_xa, label='西安')

plt.title('气温变化折线图', fontsize=15)
plt.xlabel('时间')
plt.ylabel('气温')
plt.xticks(x)                     # x 轴刻度
# plt.yticks(y_ticks)             # y 轴刻度
plt.grid(linestyle='--', alpha=0.3)          # 虚线网格，透明度 0.3
plt.legend(loc='upper right')    # 图例：右上角
plt.show()
```

**常用配置：**

| 方法 | 作用 |
|---|---|
| `plot(x, y, label=...)` | 画线，`label` 供图例使用 |
| `title / xlabel / ylabel` | 标题、轴标签 |
| `xticks / yticks` | 坐标轴刻度 |
| `grid` | 网格线，`linestyle` 线型、`alpha` 透明度 |
| `legend` | 图例，`loc` 控制位置 |

## 三、多子图：`plt.subplots`

一张画布放多张图，用面向对象写法：`figure` 是画布对象，`axes` 是子图对象数组。

```python
figure, axes = plt.subplots(nrows=1, ncols=2, figsize=(20, 6), dpi=100)
# axes[0] 左子图，axes[1] 右子图
```

- `nrows / ncols`：行列数；`dpi` 分辨率
- 子图上用 `axes.set_title(...)`、`axes.set_xlabel(...)`、`axes.set_ylabel(...)` 
  系列方法配置

## 四、柱状图：`axes.bar`

```python
axes1.bar(countries, values, width=0.7, color='g')
axes1.set_title('世界石油储备', fontsize=17)
axes1.set_xlabel('国家')
axes1.set_ylabel('石油储备(亿吨)')
axes1.grid(linestyle='--', alpha=0.3)
```

- `bar(x, height, width=..., color=...)`：柱子宽度、颜色
- 适合比较不同类别之间的数量大小

## 五、饼图：`axes.pie`

```python
axes2.pie(values, labels=countries2, autopct='%1.1f%%')
axes2.set_title('世界人口比例', fontsize=17)
# 图例：5 列排版，偏移到图表外部下方
axes2.legend(loc='lower center', ncol=5, bbox_to_anchor=(0.5, -0.08))
```

- `autopct='%1.1f%%'`：自动显示百分比，保留 1 位小数
- `ncol=5`：图例分 5 列排列，避免竖排过长
- `bbox_to_anchor=(0.5, -0.08)`：把图例放到饼图外部下方，`x=0.5` 水平居中

## 六、保存与展示

```python
plt.savefig('data/day16_01.png')   # 先保存
plt.show()                         # 再展示
```

- `savefig` 把画布存成图片文件；`show` 弹出图表窗口
- 一般先 `savefig` 再 `show`，避免展示后画布被清空

## 七、两种写法选型

| 写法 | 适用 |
|---|---|
| pyplot 简易写法 `plt.plot(...)` | 简单单图，代码少 |
| 面向对象 `figure/axes` 写法 | 多子图、复杂图表，用 `axes.set_xxx` |

多子图场景优先用 axes 对象的 `set_` 系列方法。

## ⚠️ 避坑 Tips

### 1. 中文乱码先配字体
- `plt.rcParams['font.sans-serif'] = ['SimHei']`；标题标签还是方框就先查这一步

### 2. 饼图图例过长会压住饼图
- 用 `ncol` 分成多列，再用 `bbox_to_anchor` 把图例挪到图表外部，避免重叠

### 3. 保存要在 `show()` 之前
- `show()` 后画布可能被清空，先 `savefig` 再 `show` 才存得出图

### 4. 多子图用 axes 对象，别混用 plt 和 axes
- 拿到 `axes` 后配置走 `axes.set_title/set_xlabel`；混着写容易配到错误的子图上

### 5. 网格、图例要按需开
- 网格 `alpha` 调低别抢数据；图例标签和 `plot/bar/pie` 里的 `label` 对应上

**小结：**
- 配置字体和画布 → 折线 `plot` / 柱状 `bar` / 饼图 `pie` → 子图 `subplots` 拿 figure 和 
  axes → 标题坐标图例配好 → `savefig` 存图、`show` 展示


py13，Matplotlib 数据可视化
本篇整理了 Matplotlib。先配 `SimHei` 中文字体和 `figsize` 画布；折线图 `plot` 配标题、轴标签、刻度、虚线网格、右上角图例；`subplots(1,2)` 建 1 行 2 列子图，拿到 figure 画布和 axes 子图数组；柱状图 `bar` 设柱宽和颜色；饼图 `pie` 用 `autopct` 显百分比，图例 `ncol=5` 多列、`bbox_to_anchor` 外置下方；`savefig` 存 png 再 `show`。踩坑：中文显示方框靠配字体解决；饼图图例太长压住图，拆多列并外置。单图用 `plt` 简易写法，多子图用 axes 面向对象写法更清楚。
