DataFrame 是 pandas 中的核心数据结构之一，用于存储和处理二维表格数据。以下是 DataFrame 和相关函数的详细介绍：

# 1. DataFrame

DataFrame 是一个类似于电子表格或数据库表格的二维数据结构，它由行和列组成。每一列可以包含不同的数据类型（例如整数、浮点数、字符串等）。DataFrame 提供了丰富的功能来处理、分析和操作表格数据。
创建 DataFrame

你可以通过多种方式创建 DataFrame，包括：

1. 从字典创建：

```python

import pandas as pd

data = {'Name': ['Alice', 'Bob', 'Charlie'],
        'Age': [25, 30, 35]}
df = pd.DataFrame(data)
```

2. 从列表创建：

```python

import pandas as pd

data = [['Alice', 25], ['Bob', 30], ['Charlie', 35]]
df = pd.DataFrame(data, columns=['Name', 'Age'])
```

3. 从文件读取，如 CSV 文件：

```python

import pandas as pd

df = pd.read_csv('data.csv')
```

# 2. 基本操作

- 一旦创建了 DataFrame，你可以执行许多基本操作，包括：

    - 查看头部数据：使用 df.head() 查看 DataFrame 的前几行，默认是前5行。

    - 查看尾部数据：使用 df.tail() 查看 DataFrame 的最后几行，默认是最后5行。

    - 查看列名：使用 df.columns 查看 DataFrame 的列名。

    - 查看索引：使用 df.index 查看 DataFrame 的索引。

# 3. 索引和选择数据

- DataFrame 提供了多种方式来选择和访问数据：

    - 使用列名选择列数据：使用 df['ColumnName'] 来选择单列数据，返回一个 Series 对象。

    - 使用多列名选择多列数据：使用 df[['Column1', 'Column2']] 来选择多列数据，返回一个新的 DataFrame。

    - 使用 .loc[] 方法：通过标签进行选择，可以选择行和列的子集，如 df.loc[row_labels, column_labels]。

    - 使用 .iloc[] 方法：通过整数位置进行选择，如 df.iloc[row_positions, column_positions]。

# 4. 数据操作和处理

- DataFrame 提供了许多功能来操作和处理数据：

    - 过滤数据：使用条件表达式来过滤数据，例如 df[df['Age'] > 30] 会返回所有年龄大于30的行。

    - 排序数据：使用 df.sort_values(by='ColumnName') 对数据进行排序。

    - 聚合数据：使用 df.groupby('ColumnName').mean() 等方法来进行数据聚合操作。

    - 插入和删除列：使用 df['NewColumn'] = ... 来插入新列，使用 del df['ColumnName'] 来删除列。

    - 数据缺失处理：使用 df.dropna() 删除缺失值，使用 df.fillna(value) 填充缺失值。

# 5. 数据统计和描述

- DataFrame 提供了多种用于数据统计和描述的方法：

    - df.describe()：生成有关数值列的统计信息，如均值、标准差、最小值、最大值等。

    - df.mean()：计算每一列的均值。

    - df.median()：计算每一列的中位数。

    - df.std()：计算每一列的标准差。

    - df.corr()：计算列之间的相关性矩阵。

    - df.unique()：获取列中唯一值的数组。
