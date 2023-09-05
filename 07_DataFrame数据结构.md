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


4. DataFrame数据结构示例

可以使用Pandas库中的DataFrame()函数来使用字典创建一个简单的DataFrame数据结构示例。下面是一个示例代码：

```python
import pandas as pd

# 创建字典
data = {'Name': ['Tom', 'John', 'Emma', 'Olivia'],
        'Age': [21, 25, 22, 24],
        'City': ['New York', 'London', 'Paris', 'Tokyo']}

# 创建DataFrame
df = pd.DataFrame(data)

# 打印DataFrame
print(df)
```

输出结果为：

```
     Name  Age      City
0     Tom   21  New York
1    John   25    London
2    Emma   22     Paris
3  Olivia   24     Tokyo
```

在示例代码中，首先创建了一个包含三个列（'Name'，'Age'，'City'）的字典数据。然后使用DataFrame()函数将字典数据转换为DataFrame数据结构。最后打印输出DataFrame内容。


# 2. 基本操作

- 一旦创建了 DataFrame，你可以执行许多基本操作，包括：

    - 查看头部数据：使用 df.head() 查看 DataFrame 的前几行，默认是前5行。

    - 查看尾部数据：使用 df.tail() 查看 DataFrame 的最后几行，默认是最后5行。

    - 查看列名：使用 df.columns 查看 DataFrame 的列名。

    - 查看索引：使用 df.index 查看 DataFrame 的索引。


```python
df.shape # (100, 6) 查看行数和列数
df.info() # 查看索引、数据类型和内存信息
df.describe() # 查看数值型列的汇总统计
df.dtypes # 查看各字段类型
df.axes # 显示数据行和列名
df.columns # 列名

df.mean() # 返回所有列的均值
df.mean(1) # 返回所有行的均值，下同
df.corr() # 返回列与列之间的相关系数
df.count() # 返回每一列中的非空值的个数
df.max() # 返回每一列的最大值
df.min() # 返回每一列的最小值
df.median() # 返回每一列的中位数
df.std() # 返回每一列的标准差
df.var() # 方差

df.sort_values(by='Q1') # 按Q1列数据升序排列
df.sort_values(by='Q1', ascending=False) # 降序

pd.read_csv(data, header=0) # 第一行
pd.read_csv(data, header=None) # 没有表头
pd.read_csv(data, header=[0,1,3]) # 多层索引MultiIndex





```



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

# 6. 查看、索引和选择示例

这段代码使用pandas库读取名为'data.txt'的文本文件中的数据，计算数据的相关性矩阵，然后将该相关性矩阵转换为NumPy数组，最终输出相关性矩阵和其对应的NumPy数组。

```python
import pandas as pd

# 从data.txt文件中读取数据，假设第一列是索引列
data = pd.read_csv('data.txt', sep='\t', index_col=0)

# 使用corr方法计算相关性矩阵，排除第一列
correlation_matrix = data.iloc[:, :].corr()

print(correlation_matrix)

# 将相关性矩阵转换为二维数组
correlation_array = correlation_matrix.values

print(correlation_array)
```

:dart: data.txt原始表格数据结构

```
Element  Distribution  X-O_BL  X-Si_BL
P         -1.277         1.57    2.33
Ti        -0.1411        1.79    2.59
Mg         0.3604        1.99    2.82
```

注意：返回的 DataFrame 数据结构中  Element 列为索引列，不同于常规的数据列



✍️ **pd.read_csv相关语法**

```python

data = pd.read_csv('data.txt', sep='\t', index_col=0)

df = pd.read_csv('data.txt', index_col=0, header=0, delimiter='\t')

# 打印数据框
print(df)

```

这里的关键点是：

1. `index_col=0 `指定将文件的第一列作为索引列。

2. `header=0 `指定将文件的第一行作为列名行。如果不设置这个参数，pandas 默认会将第一行作为数据行而不是列名行。

3. `delimiter='\t' `指定文件中的分隔符。这里假设文件中的数据是用制表符分隔的。如果是逗号分隔，可以将 delimiter 参数设置为逗号 ','。

- 要查看DataFrame的列名所在的第一行，可以使用df.columns属性，如下所示：

```python

# 查看表格的第一行，即列名所在行
column_names = df.columns
print(column_names)
```

◻️ 结果示例

```
[3 rows x 14 columns]
Index(['Distribution', 'BL(X-O)', 'BL(X-Si)', 'MBO(X-O)', 'MBO(X-Si)',
       'MC(Si)', 'MC(Silicate)', 'ΔPMF(X-O)', 'ΔPMF(X-Si)', 'CN(X-O)',
       'CN(X-Si)', 'Edensity(X-O)', 'Edensity(X-Si)', 'Electronegativity'],
      dtype='object')
```


- 查看数据的前几行或后几行：

```python

# 查看前几行，默认为前5行
print(df.head())

# 查看后几行，默认为后5行
print(df.tail())
```

◻️ 结果示例

```
         Distribution  BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Element                         ...                                   
P             -1.2770     1.57  ...           0.096               2.19
Ti            -0.1411     1.79  ...           0.057               1.54
Mg             0.3604     1.99  ...           0.018               1.31

[3 rows x 14 columns]
         Distribution  BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Element                         ...                                   
P             -1.2770     1.57  ...           0.096               2.19
Ti            -0.1411     1.79  ...           0.057               1.54
Mg             0.3604     1.99  ...           0.018               1.31

[3 rows x 14 columns]
```

- 选择单行：

```python

row = df.loc['P']  # 选择Element为'P'的行
print(row)
```

◻️ 结果示例

```
Distribution        -1.277
BL(X-O)              1.570
BL(X-Si)             2.330
MBO(X-O)             1.330
MBO(X-Si)            0.670
MC(Si)               0.065
MC(Silicate)         0.700
ΔPMF(X-O)            5.460
ΔPMF(X-Si)           1.220
CN(X-O)              3.870
CN(X-Si)             3.780
Edensity(X-O)        0.195
Edensity(X-Si)       0.096
Electronegativity    2.190
Name: P, dtype: float64
```

- 选择单列：

```python

element_column = df['Distribution']
print(element_column)
```

◻️ 结果示例

```
Element
P    -1.2770
Ti   -0.1411
Mg    0.3604
Name: Distribution, dtype: float64
```

- 选择多行和多列的子集：

```python

subset = df.loc[['P', 'Mg'], ['Distribution', 'X-O_BL']]
print(subset)
```

◻️ 结果示例

```
         Distribution  BL(X-O)
Element                       
P             -1.2770     1.57
Mg             0.3604     1.99
```

- 如果你想查看索引列的所有值，你可以使用以下方式：

```python

# 查看索引列的所有值
index_column_values = df.index
print(index_column_values)
```

📌 **df.loc和df.iloc区别**

loc和iloc是pandas中用于选择DataFrame或Series中数据的方法，它们具有以下区别：

- loc（标签定位）：
     - 使用标签来选择数据。这意味着你可以使用行和列的标签来定位数据。
     - 它的语法为df.loc[row_label, column_label]，其中row_label和column_label可以是标签值或标签切片。
     - 包括所选的行和列。

- iloc（整数定位）：
     - 使用整数位置来选择数据。这意味着你可以使用行和列的整数位置（从0开始）来定位数据。
     - 它的语法为df.iloc[row_index, column_index]，其中row_index和column_index是整数索引或整数切片。
     - 不包括所选的行和列。


# 7. 操作和处理数据

Pandas提供了丰富的函数和方法来操纵和处理DataFrame中的数据。以下是一些常用的DataFrame操作和处理函数，每个函数都附带了示例代码：

- 数据读取与创建：
     - pd.read_csv()：从CSV文件读取数据。
     - pd.DataFrame()：从Python数据结构（如字典或列表）创建DataFrame。

```python

import pandas as pd

# 从CSV文件读取数据
df = pd.read_csv('data.csv')

# 从字典创建DataFrame
data = {'A': [1, 2, 3], 'B': [4, 5, 6]}
df = pd.DataFrame(data)
```

- 基本信息查看：

     - df.head()：查看DataFrame的前几行。
     - df.tail()：查看DataFrame的后几行。
     - df.info()：查看DataFrame的基本信息。
     - df.describe()：生成统计摘要。

```python

print(df.head())
print(df.describe())
```

- 选择与过滤数据：

     - df['column_name']：选择单列。
     - df[['col1', 'col2']]：选择多列。
     - df.loc[row_label, col_label]：通过标签选择数据。
     - df.iloc[row_index, col_index]：通过整数位置选择数据。
     - df[df['column'] > value]：根据条件过滤数据。

```python

selected_column = df['A']
subset = df.loc[df['B'] > 4, ['A', 'B']]
```

- 数据排序：

     - df.sort_values(by='column_name')：按列值排序。
     - df.sort_index()：按索引排序。

```python

sorted_df = df.sort_values(by='A', ascending=False)
```

- 数据分组与聚合：

     - df.groupby('column_name').mean()：按列分组并计算均值。
     - df.groupby('column_name').sum()：按列分组并计算总和。

```python

grouped_mean = df.groupby('A').mean()
```

- 数据处理与转换：

     - df.apply(func)：对DataFrame的每个元素应用函数。
     - df.fillna(value)：填充缺失值。
     - df.dropna()：删除包含缺失值的行。
     - df.replace(old_value, new_value)：替换特定值。

```python

df['A'] = df['A'].apply(lambda x: x * 2)
df.fillna(0, inplace=True)
```

- 数据导出：

     - df.to_csv('filename.csv')：将DataFrame保存为CSV文件。
     - df.to_excel('filename.xlsx')：将DataFrame保存为Excel文件。

```python

df.to_csv('new_data.csv', index=False)
```
这些是一些常见的DataFrame操作和处理函数。根据具体任务需求，你可以结合这些函数来操作和处理数据。




