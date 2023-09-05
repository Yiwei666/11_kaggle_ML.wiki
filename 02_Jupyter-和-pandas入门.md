### 1. jupyter notebook
---

**1. 打开Jupyter Notebook**

* 在cmd窗口中，键入以下命令并按下Enter：

```shell
jupyter notebook                            # 使用默认浏览器打开

jupyter notebook --browser=firefox          # 指定浏览器打开
```

* 等待Jupyter Notebook启动

执行上述命令后，Jupyter Notebook将会启动，并在cmd中显示一些日志信息。稍等片刻，然后默认的web浏览器会自动打开一个新标签页，显示Jupyter Notebook的主页面。

**2. 创建一个新的Notebook**

在Jupyter Notebook的主页面，您可以看到文件浏览器和目录结构。点击右上角的“New”按钮，然后选择“Python 3”（或其他可用的内核，如R或Julia），这将创建一个新的Notebook。

**3. 使用Jupyter Notebook**

* 现在您已经进入了一个空白的Jupyter Notebook。每个Notebook由单元格组成，其中可以包含代码、文本或Markdown格式的内容。
* 在第一个单元格中，您可以输入Python代码。然后，按下Shift + Enter键或点击工具栏中的“运行”按钮来执行该单元格的代码。执行结果将会显示在下方的输出区域。
* 要添加新的单元格，可以在当前单元格上方或下方点击“+”按钮。通过这种方式，您可以逐步构建代码或文本内容。

**4. 保存和关闭**

* 在您使用Jupyter Notebook时，系统会自动保存Notebook的内容。但是最好定期手动保存一下，以防止意外关闭浏览器标签页时丢失未保存的更改。点击工具栏中的“保存”按钮即可保存当前Notebook。 
* 要关闭Notebook，可以点击主页面上的“Quit”按钮。关闭浏览器标签页或窗口也将关闭Jupyter Notebook。

**5. 额外提示：**

* 在Notebook中，您还可以使用Markdown语法来创建富文本内容，包括标题、列表、链接、图片等。这有助于更好地组织和展示您的代码和分析结果。
* Jupyter Notebook还支持在代码中使用图形库（如matplotlib、seaborn等）来绘制图表和可视化数据。
* 如果需要安装其他内核或扩展Jupyter Notebook的功能，可以使用pip或conda等包管理工具进行安装。

#### 6. jupyter删除代码和结果

在Jupyter Notebook中，你可以通过两种方式来删除已运行的代码和结果：

* 清除输出并重新运行：在Notebook菜单栏中，选择"Kernel" -> "Restart & Clear Output"。这将会重新启动内核并清除所有已运行的代码输出和结果。然后你可以逐个单元重新执行你需要的代码。

* 逐个清除输出：如果你只想清除某个代码单元格的输出，可以在该单元格中运行一下快捷键：按住Shift键并同时按下O键两次（即Shift + O）。这将会切换该单元格的输出显示和隐藏，但不会删除已运行的结果。

请注意，这些方法只是清除了输出和结果，而不会删除代码本身。如果你想删除整个代码单元格，可以通过点击单元格左侧的蓝色边框（使其变为绿色）来选中它，然后按下D键两次（即D + D）来删除选中的单元格。

使用这些方法，你可以灵活地管理和清除Jupyter Notebook中已运行的代码和结果，以便于重新执行和整理你的工作。


### 2. 绘制各种图形
---

使用 NumPy 和 Matplotlib 绘制散点图、直方图、条形图、折线图和箱线图，分别显示了数组 x2 和与其元素相关的随机数组 y2 的数据分布和统计信息。

```python
import numpy as np
import matplotlib.pyplot as plt

x2 = np.arange(100)  # 创建包含 0 到 99 的数组 x2

y2 = x2 * np.random.rand(100)  # 用 0 到 1 之间的随机数对 x2 进行元素级乘法，得到数组 y2

plt.scatter(x2, y2)  # 绘制散点图，以 x2 为横坐标，y2 为纵坐标

plt.hist(y2, bins=5)  # 绘制直方图，以 y2 的值为数据，将数据分为 5 个区间

plt.bar(x2, y2)  # 绘制条形图，以 x2 为横坐标，y2 为纵坐标

plt.plot(x2, y2)  # 绘制折线图，以 x2 为横坐标，y2 为纵坐标

plt.boxplot(y2)  # 绘制箱线图，显示 y2 的五数概括统计信息

```


### 3. pandas入门
---

```python
import pandas as pd

# 创建一个字典，包含姓名、年龄和城市信息
data = {'姓名': ['张三', '李四', '王五'],
        '年龄': [25, 30, 35],
        '城市': ['北京', '上海', '广州']}

# 用字典创建DataFrame
df = pd.DataFrame(data)

# 打印DataFrame
print(df)

print(df.info(), '\n')

print(df.describe(), '\n')

```