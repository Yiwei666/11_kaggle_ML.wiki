### jupyter notebook
---








### pandas入门
---

```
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