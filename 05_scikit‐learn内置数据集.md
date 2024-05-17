### 1. load_wine 数据集

load_wine 数据集是 scikit-learn（sklearn）库提供的内置数据集之一。这是一个在机器学习中非常著名的数据集，通常用于分类任务。以下是关于该数据集的一些信息：

* 数据集来源： "load_wine" 数据集是由 Forina 等人于 1991 年在美国加州大学欧文分校（UCI）创建的，通过对同一意大利地区不同品种葡萄酒的化学分析得到。

* 数据集描述： 该数据集包含对同一地区但来源于三个不同品种葡萄酒的化学分析结果。数据集中有 13 个数值特征，代表了葡萄酒的各种化学性质，目标变量是 3 个品种葡萄酒的标签。

* 特征（X）： 这 13 个特征包括葡萄酒的多个属性，例如酒精含量、苹果酸、灰分、灰分碱度、镁、总酚、类黄酮、非类黄酮酚、原花青素、颜色强度、色调、稀释葡萄酒中的OD280/OD315比值和脯氨酸。

* 目标（y）： 目标变量代表葡萄酒品种的类别标签。这里有三个类别：0、1 和 2。

* 用途： 该数据集常用于分类和模式识别任务，特别适用于支持向量机、决策树和 k 最近邻等算法。

* 数据规模： 数据集包含 178 个样本（实例），每个样本包含 13 个特征和一个目标变量。

使用该数据集的主要目标是构建能够根据化学分析特征准确分类葡萄酒样本到其相应品种的机器学习模型。

```py
import pandas as pd
import matplotlib.pyplot as plt

# 导入 sklearn 中的数据集
from sklearn.datasets import load_wine
data = load_wine()

# 创建 DataFrame，将数据集中的特征数据存储在 df_X 中
df_X = pd.DataFrame(data.data, columns=data.feature_names)

# 查看 df_X 的前几行数据
df_X.head()

# 创建 DataFrame，将数据集中的目标数据存储在 df_y 中，并指定列名为 "kind(target)"
df_y = pd.DataFrame(data.target, columns=["kind(target)"])

# 查看 df_y 的前几行数据
df_y.head()

# 合并 df_X 和 df_y，按列连接数据，构成最终的 DataFrame df
df = pd.concat([df_X, df_y], axis=1)

# 查看合并后的 DataFrame df 的前几行数据
df.head()

# 绘制 df 中 "alcohol" 列的直方图
plt.hist(df.loc[:, "alcohol"])

# 绘制 df 中 "alcohol" 列的箱线图
plt.boxplot(df.loc[:, "alcohol"])

# 计算 DataFrame df 中各列之间的相关系数
df.corr()

# 查看 DataFrame df 的统计信息，包括计数、均值、标准差、最小值、25% 分位数、中位数、75% 分位数、最大值等
df.describe()

```

通过 scatter_matrix 函数绘制了 DataFrame 中的散点图矩阵，以直观地展示数据中多个数值型列之间的相关性和分布情况。

```py
import pandas as pd
import matplotlib.pyplot as plt

# 导入 sklearn 中的数据集
from sklearn.datasets import load_wine
data = load_wine()

# 创建 DataFrame，将数据集中的特征数据存储在 df_X 中
df_X = pd.DataFrame(data.data, columns=data.feature_names)

# 创建 DataFrame，将数据集中的目标数据存储在 df_y 中，并指定列名为 "kind(target)"
df_y = pd.DataFrame(data.target, columns=["kind(target)"])

# 合并 df_X 和 df_y，按列连接数据，构成最终的 DataFrame df
df = pd.concat([df_X, df_y], axis=1)

# 绘制 DataFrame df 中所有数值型列之间的散点图矩阵
from pandas.plotting import scatter_matrix
_ = scatter_matrix(df, figsize=(15, 15))

# 绘制 DataFrame df 中的第 1、第 10 和倒数第 1 三个数值型列之间的散点图矩阵
_ = scatter_matrix(df.iloc[:, [0, 9, -1]])
```