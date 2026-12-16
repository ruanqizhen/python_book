# 数据图形化和 Matplotlib

## 简介

Matplotlib 是一个绘图库，用于创建各种数据可视化图表。它功能强大，灵活性高，能够生成从简单到复杂的静态、交互式和动画式的图形。

Matplotlib 支持多种图表类型，比如：折线图（Line plot）、柱状图（Bar plot）、热图（Heatmap）等等。它可以自定义图表的标题、坐标轴标签、图例、网格、颜色、线型、标记样式等。还可以灵活调整图形的大小、布局和样式。

此外，Seaborn 也是常用的数据图形化库，它基于 Matplotlib 和 Pandas，提供了更加简单、优雅且美观的绘图功能，能够快速生成专业级别的统计图。

可以通过以下命令安装这几个库：

```sh
pip install matplotlib seaborn

```

在程序中导入功能：

```python
import seaborn as sns
import matplotlib.pyplot as plt

```

本章以面向对象（OO）接口为主线：先用 `fig, ax = plt.subplots()` 创建画布（Figure）和坐标轴（Axes），再用 `ax.plot()`、`ax.set_title()`、`ax.set_xlabel()` 等方法在明确的对象上绘图。网上常见的 `plt.title()`、`plt.xlabel()` 是状态机式的简写，它作用于“当前坐标轴”，快速试画时方便，但图一多、或把绘图代码封装成函数时，就容易画错地方。下文关键示例都按 OO 写法给出，个别简写保留作对照，两种写法效果相同；Seaborn 的绘图函数也可以通过 `ax=` 参数指定画到哪个坐标轴上。

换整体风格可用 `plt.style.use('seaborn-v0_8')`。注意这个名字的坑：旧教程里写的 `'seaborn'`、`'seaborn-whitegrid'` 等样式名在新版 Matplotlib 中已改名为带 `seaborn-v0_8` 前缀的版本（如 `'seaborn-v0_8-whitegrid'`），照抄旧名会直接报错。

## 数据集

在图形化显示数据之前，我们需要准备一些数据。在人工智能领域，几个经典的小数据集广泛用于教学示例，包括鸢尾花数据集、加州房价数据集和泰坦尼克号乘客数据集。我们也使用这些数据集演示如何使用 Matplotlib 库。

老教程里常见的波士顿房价数据集不要再用了：它有一个按街区黑人居民比例构造的特征，存在明显的伦理问题，Scikit-learn 已在 1.2 版移除了 `load_boston`。房价类示例现在一般改用加州房价数据集 `fetch_california_housing`（或 Ames 房价数据集）。注意 `fetch_` 开头的数据集第一次使用时需要联网下载并缓存，和下面随库打包、离线可用的 `load_iris` 不一样。

这些数据集通常以 CSV 格式存在，每一行代表一个数据项，例如一朵鸢尾花、一座房子或一位乘客。每个数据集包含不同的列，代表各种特征，例如花瓣长度、房子面积、乘客年龄等。

默认做法是直接用 Scikit-learn 打包好的本地数据，不依赖网络，课堂或离线环境也不会瘫痪：

```sh
pip install scikit-learn

```

```python
from sklearn.datasets import load_iris
import pandas as pd

# 加载数据
iris = load_iris()

# 转换为 DataFrame
df = pd.DataFrame(data=iris.data, columns=iris.feature_names)
df['species'] = iris.target
df['species_name'] = df['species'].apply(lambda x: iris.target_names[x])

# 查看数据
print(df.head())

```

**下文所有示例程序，都使用这里得到的鸢尾花 df。**

备选做法是从网上直读 CSV：用 [Pandas](./pandas) 的 `read_csv` 直接打开 URL。常用数据源有 [UCI 机器学习数据集](https://archive.ics.uci.edu/) 和 [Kaggle 机器学习数据集](https://www.kaggle.com/datasets)。这种写法依赖网络和对方链接长期有效，正式使用前最好先把文件下载到本地、随项目一起保存，不要每次运行都现拉：

```python
import pandas as pd

# 鸢尾花数据集 URL
url = "https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data"

# 鸢尾花列名
columns = ['sepal_length', 'sepal_width', 'petal_length', 'petal_width', 'species']

# 加载鸢尾花数据集
iris = pd.read_csv(url, header=None, names=columns)
print(iris.head())

# 泰坦尼克乘客信息数据集
titanic_url = "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
titanic = pd.read_csv(titanic_url)
print(titanic.head())

```

## 中文显示

Matplotlib 默认字体 DejaVu Sans 不包含汉字，标题和标签里的中文会显示成一排方框（俗称“豆腐块”）。解决办法是在绘图前把中文字体加到 `font.sans-serif` 列表前面，并关掉负号的 Unicode 减号（否则负号也可能显示成方框）：

```python
import matplotlib.pyplot as plt

# 按顺序尝试：Windows 常见 SimHei / Microsoft YaHei，
# Linux 常见 Noto Sans CJK SC，macOS 常见 PingFang SC
plt.rcParams['font.sans-serif'] = ['SimHei', 'Microsoft YaHei',
                                   'Noto Sans CJK SC', 'PingFang SC',
                                   'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False  # 负号用普通连字符显示

```

列表里写多个字体名，Matplotlib 会用第一个本机已安装的，所以同一份代码换台机器也能跑。如果几个都没有，就需要先安装一个中文字体（如 Noto Sans CJK），装好后重启 Python/Jupyter 内核再画图。

## 常用图表

### 散点图（Scatter plot）

散点图用于显示两个变量之间的关系。我们选择 花瓣长度（petal length） 和 花瓣宽度（petal width），用点图展示不同类别的分布。

使用 Matplotlib 原生绘图：

```python
import matplotlib.pyplot as plt

# 设置颜色
colors = ['red', 'green', 'blue']
species = df['species_name'].unique()

# 绘制散点图
fig, ax = plt.subplots(figsize=(8, 6))
for i, specie in enumerate(species):
    subset = df[df['species_name'] == specie]
    ax.scatter(subset['petal length (cm)'], subset['petal width (cm)'],
               label=specie, color=colors[i])

# 添加标题和标签
ax.set_title("Iris Dataset - Petal Length vs Width")
ax.set_xlabel("Petal Length (cm)")
ax.set_ylabel("Petal Width (cm)")
ax.legend()
plt.show()

```

使用 Seaborn 绘图（代码通常更简洁）：

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 使用 seaborn 绘制散点图，ax= 指定画到哪个坐标轴
fig, ax = plt.subplots(figsize=(8, 6))
sns.scatterplot(data=df, x='petal length (cm)', y='petal width (cm)',
                hue='species_name', palette='deep', ax=ax)
ax.set_title("Iris Dataset - Petal Length vs Width")
plt.show()

```

### 折线图（Line plot）

折线图通常用于显示数据随时间变化的趋势。虽然鸢尾花数据集没有时间维度，但我们可以通过对数据进行排序，来观察某种属性的变化趋势。下面的代码展示了不同种类的花瓣长度变化曲线。

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 为了展示效果，我们先对数据按花瓣长度进行排序
df_sorted = df.sort_values(by='petal length (cm)').reset_index()

plt.figure(figsize=(10, 6))
# 绘制折线图
sns.lineplot(data=df_sorted, x=df_sorted.index, y='petal length (cm)', hue='species_name')

plt.title("Petal Length Trend by Species")
plt.xlabel("Sample Index (Sorted)")
plt.ylabel("Petal Length (cm)")
plt.show()

```

### 柱状图（Bar plot）

柱状图用于比较不同类别的数值。例如，我们可以计算每种鸢尾花的平均花瓣长度，并用柱状图进行对比。

```python
# 计算每种花的平均花瓣长度
avg_data = df.groupby('species_name')['petal length (cm)'].mean().reset_index()

fig, ax = plt.subplots(figsize=(8, 6))
# 使用 Seaborn 绘制柱状图。注意：只给 palette 不给 hue 的写法
# 从 seaborn 0.13 起已弃用（FutureWarning），0.14 起移除；
# 现在要把 hue 设成和 x 相同的列，再用 legend=False 关掉多余图例
sns.barplot(data=avg_data, x='species_name', y='petal length (cm)',
            hue='species_name', palette='viridis', legend=False, ax=ax)

ax.set_title("Average Petal Length per Species")
ax.set_ylabel("Average Length (cm)")
plt.show()

```

### 饼图（Pie chart）

饼图用于显示各部分占整体的比例。虽然 Seaborn 不直接支持饼图，但 Matplotlib 提供了 `pie` 函数。我们可以查看数据集中不同种类样本的数量比例（在鸢尾花数据集中，三类样本是均匀分布的，各占 50 个）。

```python
# 统计每种花的数量
species_counts = df['species_name'].value_counts()

plt.figure(figsize=(6, 6))
plt.pie(species_counts, labels=species_counts.index, autopct='%1.1f%%', colors=['#ff9999','#66b3ff','#99ff99'])
plt.title("Distribution of Species")
plt.show()

```

### 直方图（Histogram）

直方图用于展示单个变量的数据分布情况（例如数据集中在哪一个区间）。我们可以看看花萼长度（sepal length）的分布情况。

```python
plt.figure(figsize=(8, 6))
# kde=True 表示同时绘制核密度估计曲线（一条平滑的曲线）
sns.histplot(data=df, x='sepal length (cm)', kde=True, hue='species_name', element="step")

plt.title("Distribution of Sepal Length")
plt.show()

```

### 箱线图（Box plot）

箱线图是统计学中非常重要的图表，它能直观地显示数据的分散情况、中位数、四分位数以及异常值（Outliers）。

```python
fig, ax = plt.subplots(figsize=(8, 6))
# 同柱状图：palette 必须配合 hue 使用
sns.boxplot(data=df, x='species_name', y='sepal width (cm)',
            hue='species_name', palette="Set2", legend=False, ax=ax)

ax.set_title("Boxplot of Sepal Width by Species")
plt.show()

```

在上图中，箱子中间的线代表中位数，箱子的上下边界代表四分位数，而箱子外部的独立点则代表异常值。

### 极坐标图（Polar plot）

极坐标图（或雷达图）常用于多维数据的对比。比如我们可以对比三种鸢尾花在四个特征维度上的平均表现。

```python
import numpy as np

# 计算每种花的四个特征的均值
features = ['sepal length (cm)', 'sepal width (cm)', 'petal length (cm)', 'petal width (cm)']
mean_values = df.groupby('species_name')[features].mean()

# 设置雷达图的角度
angles = np.linspace(0, 2 * np.pi, len(features), endpoint=False).tolist()
angles += angles[:1]  # 闭合图形

fig, ax = plt.subplots(figsize=(6, 6), subplot_kw=dict(polar=True))

for species in mean_values.index:
    values = mean_values.loc[species].tolist()
    values += values[:1]  # 闭合图形
    ax.plot(angles, values, label=species)
    ax.fill(angles, values, alpha=0.25)

ax.set_xticks(angles[:-1])
ax.set_xticklabels(features)
ax.set_title("Average Features by Species (Radar Chart)")
ax.legend(loc='upper right', bbox_to_anchor=(1.3, 1.0))
plt.show()

```

### 热图（Heatmap）

热图通过颜色的深浅来表示数值的大小，常用于展示特征之间的相关性矩阵。

```python
# 计算特征之间的相关系数
corr = df.iloc[:, 0:4].corr()

plt.figure(figsize=(8, 6))
# annot=True 表示在格子里显示具体数值，cmap='coolwarm' 设置冷暖色调
sns.heatmap(corr, annot=True, cmap='coolwarm', fmt=".2f")

plt.title("Correlation Heatmap of Iris Features")
plt.show()

```

从热图中我们可以直观地看到，花瓣长度和花瓣宽度有极强的正相关性（红色，接近 1.0），而花萼宽度和花瓣长度则呈负相关。

## 布局

在实际应用中，我们经常需要将多个图表放在同一个画布上进行对比。Matplotlib 的 `subplots` 函数可以轻松实现这一点。

下面的代码创建了一个 2x2 的网格，并在每个格子里绘制不同的图表：

```python
# 创建 2x2 的子图布局，设置总画布大小
fig, axes = plt.subplots(2, 2, figsize=(15, 12))

# 图1：散点图 (左上)
sns.scatterplot(data=df, x='sepal length (cm)', y='sepal width (cm)', hue='species_name', ax=axes[0, 0])
axes[0, 0].set_title('Sepal Length vs Width')

# 图2：箱线图 (右上)
sns.boxplot(data=df, x='species_name', y='petal length (cm)', ax=axes[0, 1])
axes[0, 1].set_title('Petal Length Boxplot')

# 图3：直方图 (左下)
sns.histplot(data=df, x='petal width (cm)', kde=True, hue='species_name', ax=axes[1, 0])
axes[1, 0].set_title('Petal Width Distribution')

# 图4：小提琴图 (右下 - 类似箱线图，但能显示密度分布)
sns.violinplot(data=df, x='species_name', y='sepal length (cm)', ax=axes[1, 1])
axes[1, 1].set_title('Sepal Length Violin Plot')

# 自动调整布局，防止标签重叠
fig.tight_layout()
plt.show()

```

通过 `axes[row, col]` 我们可以精确控制每一个子图的内容，这对于生成综合的数据分析报告非常有用。

## 保存图片

图画好后用 `fig.savefig` 存成文件，而不是截图：

```python
fig, ax = plt.subplots(figsize=(8, 6))
sns.scatterplot(data=df, x='petal length (cm)', y='petal width (cm)',
                hue='species_name', ax=ax)
ax.set_title("Iris Dataset - Petal Length vs Width")

# dpi 控制分辨率；bbox_inches='tight' 自动裁掉多余白边、避免标签被切掉
fig.savefig('iris_scatter.png', dpi=300, bbox_inches='tight')
plt.show()

```

把文件名换成 `.pdf` 或 `.svg` 就得到矢量图，放大不糊，适合论文和印刷。注意要在 `plt.show()` 之前保存：有些后端在窗口关闭后会清空画布，之后再存可能得到空白图。

最后提一句：如果需要鼠标悬停显示数值、缩放、拖动等交互功能，可以看 Plotly（尤其是它的 `plotly.express` 接口），用法和 Seaborn 类似，生成的图可以直接嵌入网页；静态出版图则仍以 Matplotlib 为主。
