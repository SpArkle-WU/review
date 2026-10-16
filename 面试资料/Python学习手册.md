# 🐍 Python 完整学习手册

> 从环境搭建到 AI 模型训练，系统掌握 Python 编程与深度学习核心技能
>
> 涵盖 9 大章节 · 70+ 核心知识点 · 配套代码示例与流程图解

> 📌 **本次扩充内容**：常用内置函数、迭代器与生成器、深浅拷贝、上下文管理器、GIL 与多进程、正则表达式、类型注解、日志与 pytest、FastAPI 鉴权/中间件/SSE、Tokenizer 与 BPE、自注意力机制、RAG 进阶、Agent 记忆机制、MCP、端到端实战项目

---

## 📑 目录

- [第0章 Python 环境安装](#第0章-python-环境安装)
- [第1章 Python 基础入门](#第1章-python-基础入门)
- [第2章 Python 进阶编程](#第2章-python-进阶编程)
- [第3章 Python Web 开发](#第3章-python-web-开发)
- [第4章 AI 项目落地的痛点](#第4章-ai-项目落地的痛点)
- [第5章 模型微调与 LLM 应用技术](#第5章-模型微调与-llm-应用技术)
- [第6章 AI 开发环境搭建](#第6章-ai-开发环境搭建)
- [第7章 模型训练的核心流程](#第7章-模型训练的核心流程)
- [第8章 案例：手机价格区间预测](#第8章-案例手机价格区间预测)
- [第9章 LLM Agent 开发实战](#第9章-llm-agent-开发实战)

---

## 第0章 Python 环境安装

### 1. 安装 Anaconda3

#### 1.1 核心安装步骤

1. 双击安装包启动程序，进入欢迎界面，点击「Next」（下一步）
2. 阅读用户协议，直接点击「I Agree」（同意）
3. 安装类型选择：优先选「Just Me」（仅当前用户使用），避免「All Users」的管理员权限冲突，选完点击「Next」
4. 安装路径设置：点击「Browse」，选择提前新建的纯英文文件夹（如 D:\DevelopSoftware\Anaconda），确认后点击「Next」
5. 高级选项设置（关键步骤）：
   - 不勾选「Add Anaconda3 to my PATH environment variable」（避免与其他 Python 冲突）
   - 勾选「Register Anaconda3 as my default Python 3.x」

#### 1.2 环境变量配置

1. 右键「此电脑」→「属性」→「高级系统设置」→「环境变量」
2. 双击当前用户「Path」，点击「新建」，依次添加安装路径下 3 个目录：
   - `D:\DevelopSoftware\Anaconda`（安装根目录）
   - `D:\DevelopSoftware\Anaconda\Scripts`（conda 命令脚本目录）
   - `D:\DevelopSoftware\Anaconda\Library\bin`（库依赖目录）
3. 全部保存后，关闭环境变量窗口

#### 1.3 安装验证

```bash
# 查看 conda 版本，显示版本号即环境变量生效
conda --version

# 启动 Anaconda 导航器，能弹出界面则安装成功
anaconda-navigator
```

### 2. 安装 PyCharm

#### 2.1 核心安装步骤

1. 双击下载好的 .exe 安装包启动程序，进入欢迎界面后点击「Next」
2. 安装路径设置：点击「Browse」，选择纯英文文件夹，确认后点击「Next」
3. 组件选择（建议全勾选）：
   - Create Desktop Shortcut（创建桌面快捷方式）
   - Update PATH Variable（更新 PATH 变量）
   - .py（关联 .py 文件）
4. 等待进度条完成（耗时 3-5 分钟）
5. 安装完成后，勾选「I want to manually reboot later」，点击「Finish」结束

---

## 第1章 Python 基础入门

### 1. Python 介绍

#### 1.1 基本特点

- **面向对象的解释型编程语言**
- 1989 年由吉多·范罗苏姆（龟叔）发明
- 1991 年公开版本发行
- Python 3.X 于 2008 年发布，不兼容 Python 2.X
- 设计哲学：优雅、明确、简单
- 人生苦短，我用 Python
- TIOBE 排名长期位居第一

#### 1.2 应用领域

| 领域 | 代表技术/库 |
|------|-------------|
| 🤖 数据科学与 AI | TensorFlow, PyTorch, Pandas, NumPy, Matplotlib |
| 🌐 Web 开发 | Django, Flask, FastAPI, Scrapy |
| 🔧 自动化运维 | Ansible, SaltStack, Selenium, Appium |
| 🎨 其他 | 科学计算、图形图像处理、游戏开发、桌面应用 |

### 2. 环境搭建

#### 2.1 Python 解释器

| 解释器 | 说明 |
|--------|------|
| CPython | 官方提供，C 语言实现，最常用的 Python 实现 |
| JPython | Java 语言实现，将 Python 代码编译成 Java 字节码 |
| IronPython | 运行在 .NET 平台，编译成 .NET 字节码 |
| PyPy | Python 语言实现，速度更快，JIT 编译 |

#### 2.2 Anaconda 简介

> Anaconda（水蟒）是一个科学计算软件发行版，内置了 CPython，并集成了大量常用扩展包。

**Anaconda 优势：**
- 一键安装，开箱即用
- 虚拟环境隔离，互不干扰
- conda 包管理，自动处理依赖
- 内置数据科学常用库

```bash
# 查看已安装的环境
conda env list

# 新建环境
conda create -n 环境名称 python=3.12

# 切换环境
conda activate 环境名称

# 安装包
conda install 包名
```

#### 2.3 创建 Python 项目

> 💡 使用 PyCharm 创建项目时，注意配置 conda 环境，选择已创建的虚拟环境。

### 3. 基础语法

#### 3.1 入门案例：Hello World

```python
# 第一个 Python 程序
print('Hello World!')
```

#### 3.2 注释

```python
# 这是单行注释
print('这是单行注释!')

'''
    这是多行注释
    可以使用单引号或双引号
'''

"""
    这也是多行注释
    三个双引号
"""
print('这是多行注释!')
```

#### 3.3 变量

**变量命名规则：**
1. 必须由字母、数字、下划线组成
2. 不能以数字开头
3. 严格区分大小写
4. 不能使用内置关键字
5. 推荐使用下划线分割单词（snake_case）

```python
# 变量定义：变量名 = 值
name = '张三'
age = 18
height = 1.75
is_student = True

# 查看变量类型
print(type(name))      # <class 'str'>
print(type(age))       # <class 'int'>
print(type(height))    # <class 'float'>
```

> ⚠️ Python 是弱类型语言，变量的数据类型可以根据上下文自动改变。

#### 3.4 基础数据类型

| 类型 | 名称 | 示例 |
|------|------|------|
| int | 整数类型 | 10, -5, 0 |
| float | 浮点类型 | 3.14, -0.5, 1.0 |
| bool | 布尔类型 | True, False |
| str | 字符串类型 | "hello", 'Python' |

#### 3.5 运算符

##### ① 算术运算符

| 运算符 | 描述 | 示例 | 结果 |
|--------|------|------|------|
| + | 加法 | 5 + 3 | 8 |
| - | 减法 | 5 - 3 | 2 |
| * | 乘法 | 5 * 3 | 15 |
| / | 除法 | 5 / 2 | 2.5 |
| // | 整除 | 5 // 2 | 2 |
| ** | 幂运算 | 2 ** 3 | 8 |
| % | 取模（求余） | 5 % 2 | 1 |

##### ② 比较运算符

| 运算符 | 描述 |
|--------|------|
| == | 等于 |
| != | 不等于 |
| > | 大于 |
| < | 小于 |
| >= | 大于等于 |
| <= | 小于等于 |

##### ③ 赋值运算符

| 运算符 | 描述 | 等价于 |
|--------|------|--------|
| = | 简单赋值 | a = 10 |
| += | 加法赋值 | a += b → a = a + b |
| -= | 减法赋值 | a -= b → a = a - b |
| *= | 乘法赋值 | a *= b → a = a * b |
| /= | 除法赋值 | a /= b → a = a / b |

##### ④ 逻辑运算符

| 运算符 | 描述 | 特点 |
|--------|------|------|
| and | 与（且） | 两个都为 True 结果才为 True，支持短路 |
| or | 或 | 任意一个为 True 结果就为 True，支持短路 |
| not | 非（取反） | True 变 False，False 变 True |

#### 3.6 输入与输出

##### ① input() 输入

```python
# input() 返回值为字符串类型
name = input('请输入您的姓名：')
age = int(input('请输入您的年龄：'))  # 需要转换类型

print(f'姓名：{name}，年龄：{age}')
```

##### ② print() 输出

```python
# 基本用法
print('Hello')
print('张三', '李四', '王五', sep=',', end='!\n')

# f-string 格式化输出（推荐）
name = '小明'
age = 18
print(f'我叫{name}，今年{age}岁')
```

#### 3.7 分支结构

```python
# if-elif-else 结构
score = 85
if score >= 90:
    print('优秀')
elif score >= 80:
    print('良好')
elif score >= 60:
    print('及格')
else:
    print('不及格')

# 三目运算符
result = '及格' if score >= 60 else '不及格'

# match case (Python 3.10+)
day = '周一'
match day:
    case '周一':
        print('工作日')
    case '周六' | '周日':
        print('周末')
    case _:
        print('其他')
```

#### 3.8 循环结构

```python
# for 循环
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

for i in range(1, 10, 2):
    print(i)  # 1, 3, 5, 7, 9

# while 循环
count = 0
while count < 5:
    print(count)
    count += 1

# break: 跳出整个循环
# continue: 跳过本次循环，继续下一次
for i in range(10):
    if i == 5:
        break       # 遇到5就退出循环
    if i % 2 == 0:
        continue    # 偶数跳过
    print(i)
```

### 4. 数据容器

#### 4.1 字符串 String

```python
# 定义
s1 = 'hello'
s2 = "Python"
s3 = '''多行字符串'''

# 基本操作
print(s1 + s2)       # 拼接: helloPython
print(s1 * 3)        # 重复: hellohellohello
print(len(s1))       # 长度: 5
print('h' in s1)     # 包含: True

# 索引和切片
s = 'Python'
print(s[0])       # P
print(s[-1])      # n
print(s[1:4])     # yth (从索引1到3)
print(s[::2])     # Pto (步长为2)

# 常用方法
s.upper()           # 转大写
s.lower()           # 转小写
s.strip()           # 去除首尾空格
s.replace('P', 'p') # 替换
s.split(',')        # 分割成列表
s.find('th')        # 查找子串位置
s.startswith('Py')  # 是否以...开头
s.endswith('on')    # 是否以...结尾
```

#### 4.2 列表 List

> ℹ️ 列表是可变的有序容器，可以包含任意类型的元素，支持嵌套。

```python
# 定义
list1 = [1, 2, 3]
list2 = ['a', 1, True, [1, 2]]

# 基本操作
list1[0] = 10        # 修改元素
list1.append(4)      # 末尾添加
list1.insert(0, 0)   # 指定位置插入
list1.extend([5, 6]) # 扩展列表
list1.remove(2)      # 删除指定元素
del list1[0]         # 删除指定索引
list1.pop()          # 弹出末尾元素

# 切片（和字符串类似）
nums = [0, 1, 2, 3, 4, 5]
nums[1:4]            # [1, 2, 3]
nums[::-1]           # 反转: [5,4,3,2,1,0]

# 列表推导式
squares = [x**2 for x in range(10)]
evens = [x for x in nums if x % 2 == 0]

# 常用方法
list1.sort()         # 排序
list1.reverse()      # 反转
list1.count(3)       # 统计元素出现次数
list1.index(3)       # 查找元素索引
```

#### 4.3 元组 Tuple

> ⚠️ 元组是不可变的有序容器，一旦创建不能修改元素。

```python
t = (1, 2, 3)
# t[0] = 10  # 错误！元组不可修改

# 单个元素的元组需要加逗号
single = (1,)

# 元组解包
a, b, c = t
```

#### 4.4 字典 Dict

> ℹ️ 字典是键值对（key-value）形式的无序容器，key 必须唯一且不可变。

```python
# 定义
student = {
    'name': '张三',
    'age': 18,
    'gender': '男'
}

# 访问
student['name']              # 张三
student.get('score', 0)      # 安全访问，不存在返回默认值

# 增删改
student['score'] = 95        # 添加/修改
del student['gender']        # 删除
student.pop('age')           # 弹出

# 遍历
for key in student:
    print(key, student[key])

for k, v in student.items():
    print(k, v)

# 常用方法
student.keys()            # 获取所有键
student.values()          # 获取所有值
student.items()           # 获取所有键值对
```

#### 4.5 集合 Set

> ℹ️ 集合是无序、不重复的容器，常用于去重和集合运算。

```python
s1 = {1, 2, 3}
s2 = {2, 3, 4}

# 去重
nums = [1, 2, 2, 3, 3, 3]
unique = set(nums)  # {1, 2, 3}

# 集合运算
s1 & s2     # 交集: {2, 3}
s1 | s2     # 并集: {1, 2, 3, 4}
s1 - s2     # 差集: {1}
s1 ^ s2     # 对称差集: {1, 4}

# 增删
s1.add(4)
s1.remove(1)
```

#### 4.6 容器对比

| 类型 | 有序 | 可变 | 可重复 | 特点 |
|------|------|------|--------|------|
| str | ✅ | ❌ | ✅ | 字符序列，不可变 |
| list | ✅ | ✅ | ✅ | 最常用，灵活可变 |
| tuple | ✅ | ❌ | ✅ | 不可变，性能好 |
| dict | ❌ | ✅ | key不可 | 键值对，查找快 |
| set | ❌ | ✅ | ❌ | 去重，集合运算 |

### 5. 函数

#### 5.1 基本语法

```python
def 函数名(参数列表):
    """函数文档字符串"""
    函数体
    return 返回值

# 示例
def greet(name):
    """打招呼函数"""
    return f'你好，{name}！'

print(greet('小明'))
```

#### 5.2 参数传递

```python
# 位置参数
def add(a, b):
    return a + b
add(1, 2)

# 关键词参数
add(b=2, a=1)

# 默认参数
def power(x, n=2):
    return x ** n
power(3)      # 9，使用默认值
power(3, 3)   # 27

# 不定长参数 *args
def sum_all(*args):
    return sum(args)
sum_all(1, 2, 3, 4)

# 不定长关键词参数 **kwargs
def show_info(**kwargs):
    for k, v in kwargs.items():
        print(f'{k}: {v}')
show_info(name='张三', age=18)
```

#### 5.3 返回值

```python
# 单个返回值
def add(a, b):
    return a + b

# 多个返回值（自动打包成元组）
def calc(a, b):
    return a + b, a - b, a * b

result = calc(10, 5)
add_r, sub_r, mul_r = calc(10, 5)  # 解包
```

#### 5.4 lambda 匿名函数

```python
# 语法：lambda 参数: 表达式
square = lambda x: x ** 2
print(square(5))  # 25

# 常用于排序、过滤等场景
students = [('张三', 85), ('李四', 92), ('王五', 78)]
students.sort(key=lambda x: x[1])
```

#### 5.5 变量作用域

- **局部变量**：在函数内部定义，仅在函数内有效
- **全局变量**：在函数外部定义，整个模块有效
- **global**：在函数内修改全局变量需要声明
- **nonlocal**：在内层函数修改外层函数变量

#### 5.6 闭包

```python
def outer(x):
    def inner(y):
        return x + y
    return inner

add5 = outer(5)
print(add5(3))   # 8
print(add5(10))  # 15
```

### 6. 文件操作

#### 6.1 文件读取

```python
# 打开模式：r(读) w(写) a(追加) b(二进制) +(读写)

# 方式一：手动关闭
f = open('test.txt', 'r', encoding='utf-8')
content = f.read()        # 读取全部
f.close()

# 方式二：with 语句（推荐，自动关闭）
with open('test.txt', 'r', encoding='utf-8') as f:
    content = f.read()        # 全部内容
    line = f.readline()       # 一行
    lines = f.readlines()     # 所有行，返回列表

# 逐行读取（大文件推荐）
with open('test.txt', 'r', encoding='utf-8') as f:
    for line in f:
        print(line.strip())
```

#### 6.2 文件写入

```python
# 写入（覆盖）
with open('output.txt', 'w', encoding='utf-8') as f:
    f.write('Hello World\n')
    f.writelines(['第一行\n', '第二行\n'])

# 追加写入
with open('output.txt', 'a', encoding='utf-8') as f:
    f.write('追加的内容')
```

### 7. 编码规范

- 遵循 PEP 8 规范
- 缩进使用 4 个空格
- 变量名和函数名使用 snake_case（下划线命名）
- 类名使用 PascalCase（大驼峰）
- 常量名使用 UPPER_CASE
- 每行不超过 79 个字符
- 函数之间空两行，类之间空三行
- 适当添加注释和文档字符串

### 8. 常用内置函数

> ℹ️ 这些内置函数几乎在每个 Python 项目里都会用到，也是面试的常见考点。掌握它们可以让代码更简洁、更 Pythonic。

#### 8.1 enumerate：同时取索引和值

```python
fruits = ['苹果', '香蕉', '橙子']

# 不推荐：手动维护索引
i = 0
for fruit in fruits:
    print(i, fruit)
    i += 1

# 推荐：使用 enumerate
for i, fruit in enumerate(fruits):
    print(i, fruit)

# 指定起始索引
for i, fruit in enumerate(fruits, start=1):
    print(f'第{i}个：{fruit}')   # 第1个：苹果 ...
```

#### 8.2 zip：并行遍历多个序列

```python
names = ['张三', '李四', '王五']
scores = [85, 92, 78]

# 并行遍历，长度以最短序列为准
for name, score in zip(names, scores):
    print(f'{name}: {score}')

# 直接生成字典（高频用法）
score_dict = dict(zip(names, scores))
print(score_dict)   # {'张三': 85, '李四': 92, '王五': 78}

# 矩阵转置（行 ↔ 列互换）
matrix = [[1, 2, 3], [4, 5, 6]]
transposed = list(zip(*matrix))   # [(1, 4), (2, 5), (3, 6)]
```

#### 8.3 map / filter：函数式处理

```python
nums = [1, 2, 3, 4, 5]

# map：对每个元素应用函数
squares = list(map(lambda x: x ** 2, nums))   # [1, 4, 9, 16, 25]

# filter：筛选出满足条件的元素
evens = list(filter(lambda x: x % 2 == 0, nums))   # [2, 4]

# 生产环境更推荐推导式，可读性更好
squares2 = [x ** 2 for x in nums]
evens2 = [x for x in nums if x % 2 == 0]
```

#### 8.4 sorted / any / all

```python
students = [('张三', 85), ('李四', 92), ('王五', 78)]

# sorted 多级排序：先按分数降序，分数相同按姓名升序
result = sorted(students, key=lambda x: (-x[1], x[0]))

# sorted 排序字典
d = {'b': 2, 'a': 1, 'c': 3}
sorted_by_val = dict(sorted(d.items(), key=lambda kv: kv[1]))

# 注意：sorted 返回新列表，list.sort() 原地排序
nums = [3, 1, 2]
new_nums = sorted(nums)   # [1, 2, 3]，nums 不变
nums.sort()               # nums 变为 [1, 2, 3]

# any：任意一个为真则 True；all：全部为真才 True
print(any([False, True, False]))   # True
print(all([True, True, False]))    # False
```

**常见内置函数速查：**

| 函数 | 作用 | 示例 |
|------|------|------|
| `enumerate(seq, start=0)` | 返回 (索引, 元素) 对 | `for i, v in enumerate(lst)` |
| `zip(a, b)` | 并行打包多个序列 | `dict(zip(keys, values))` |
| `map(func, seq)` | 对每个元素应用函数 | `map(str, [1, 2, 3])` |
| `filter(func, seq)` | 过滤满足条件的元素 | `filter(None, lst)` |
| `sorted(seq, key=...)` | 排序，返回新列表 | `sorted(lst, reverse=True)` |
| `reversed(seq)` | 反转迭代器 | `list(reversed(lst))` |
| `any(seq)` / `all(seq)` | 逻辑或 / 逻辑与 | `any([...])` |
| `sum/min/max(seq, key=...)` | 求和 / 最值 | `max(lst, key=len)` |
| `isinstance(obj, type)` | 判断类型（支持元组多类型） | `isinstance(x, (int, float))` |

> 💡 **面试易错点**：`zip` 返回的是**迭代器**（惰性求值），只能消费一次；`map`/`filter` 在 Python 3 中同样返回迭代器，需要 `list()` 转换后才能重复访问。

---

## 第2章 Python 进阶编程

### 1. 面向对象

#### 1.1 类与对象

```python
# 类的定义
class Student:
    """学生类"""
    
    # 类属性
    school = '清华大学'
    
    # 构造方法（魔术方法）
    def __init__(self, name, age):
        # 实例属性
        self.name = name
        self.age = age
    
    # 实例方法
    def study(self):
        print(f'{self.name}正在学习')
    
    # 类方法
    @classmethod
    def change_school(cls, new_school):
        cls.school = new_school
    
    # 静态方法
    @staticmethod
    def homework():
        print('做作业')

# 创建对象
stu = Student('张三', 18)
stu.study()                  # 调用实例方法
Student.change_school('北大')  # 调用类方法
Student.homework()           # 调用静态方法
```

**常用魔术方法：**

| 方法 | 说明 |
|------|------|
| `__init__` | 构造方法，创建对象时调用 |
| `__str__` | 对象的字符串表示，print 时调用 |
| `__repr__` | 对象的官方字符串表示 |
| `__len__` | len() 函数调用 |
| `__del__` | 析构方法，对象销毁时调用 |

#### 1.2 封装

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.__age = age  # 私有属性（双下划线）
    
    # getter 方法
    def get_age(self):
        return self.__age
    
    # setter 方法
    def set_age(self, age):
        if age > 0:
            self.__age = age

# 使用 property 装饰器（推荐）
class Person:
    def __init__(self, name, age):
        self.name = name
        self.__age = age
    
    @property
    def age(self):
        return self.__age
    
    @age.setter
    def age(self, value):
        if value > 0:
            self.__age = value

p = Person('张三', 18)
print(p.age)   # 像属性一样访问
p.age = 20     # 像属性一样修改
```

#### 1.3 继承

```python
# 单继承
class Animal:
    def eat(self):
        print('吃东西')

class Dog(Animal):  # 继承 Animal
    def bark(self):
        print('汪汪汪')
    
    def eat(self):  # 方法重写
        super().eat()  # 调用父类方法
        print('狗啃骨头')

# 多重继承
class Flyable:
    def fly(self):
        print('会飞')

class Bat(Animal, Flyable):
    pass
```

#### 1.4 多态

> ℹ️ 多态：同一个方法调用，不同对象有不同的表现形式。Python 是动态语言，天生支持多态（鸭子类型）。

```python
class Cat:
    def speak(self):
        print('喵喵喵')

class Dog:
    def speak(self):
        print('汪汪汪')

def animal_speak(animal):
    animal.speak()

animal_speak(Cat())  # 喵喵喵
animal_speak(Dog())  # 汪汪汪
```

### 2. 异常

#### 2.1 异常处理

```python
try:
    # 可能出错的代码
    result = 10 / 0
except ZeroDivisionError as e:
    # 捕获特定异常
    print(f'除数不能为零: {e}')
except ValueError:
    print('值错误')
except Exception as e:
    # 捕获所有异常
    print(f'发生错误: {e}')
else:
    # 没有异常时执行
    print('计算成功')
finally:
    # 无论是否异常都执行（常用于资源清理）
    print('程序结束')
```

#### 2.2 抛出异常

```python
def divide(a, b):
    if b == 0:
        raise ValueError('除数不能为零')
    return a / b
```

#### 2.3 自定义异常

```python
class AgeError(Exception):
    """年龄异常"""
    def __init__(self, msg):
        self.msg = msg
    
    def __str__(self):
        return self.msg

def set_age(age):
    if age < 0 or age > 150:
        raise AgeError('年龄不合法')
```

### 3. 模块

#### 3.1 创建与导入模块

```python
# my_module.py
def greet(name):
    return f'Hello, {name}!'

PI = 3.14159

# 另一个文件中导入

# 方式一：导入整个模块
import my_module
my_module.greet('World')

# 方式二：导入指定内容
from my_module import greet, PI
greet('World')

# 方式三：导入并起别名
import my_module as mm
mm.greet('World')

# 方式四：导入所有（不推荐）
from my_module import *
```

#### 3.2 魔术变量

| 变量 | 说明 |
|------|------|
| `__name__` | 模块名，直接运行时为 `'__main__'` |
| `__file__` | 模块文件路径 |
| `__doc__` | 模块文档字符串 |
| `__all__` | 可导出的成员列表（影响 import *） |

```python
# 常用写法：只有直接运行时才执行
if __name__ == '__main__':
    print('直接运行此文件')
```

### 4. 包

#### 4.1 包的结构

```
my_package/
├── __init__.py    # 包的标识文件
├── module1.py
├── module2.py
└── sub_package/
    ├── __init__.py
    └── module3.py
```

#### 4.2 内置包与第三方包

**Python 内置包：**
- `os` - 操作系统接口
- `sys` - 系统相关
- `math` - 数学运算
- `random` - 随机数
- `datetime` - 日期时间
- `json` - JSON 处理
- `re` - 正则表达式

**安装第三方包：**

```bash
pip install 包名
pip install 包名==版本号
pip install -r requirements.txt
conda install 包名
pip list                    # 查看已安装包
pip freeze > requirements.txt
```

### 5. 装饰器

#### 5.1 基础语法

> ℹ️ 装饰器本质上是一个函数，它可以在不修改原函数代码的情况下，扩展函数的功能。基于闭包和语法糖实现。

```python
# 定义装饰器
def my_decorator(func):
    def wrapper():
        print('函数执行前')
        func()
        print('函数执行后')
    return wrapper

# 使用装饰器
@my_decorator
def say_hello():
    print('Hello!')

say_hello()
# 输出：
# 函数执行前
# Hello!
# 函数执行后
```

#### 5.2 有参数有返回值的装饰器

```python
def timer(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)  # 接收参数，传递返回值
        end = time.time()
        print(f'{func.__name__} 耗时: {end - start}s')
        return result
    return wrapper

@timer
def add(a, b):
    return a + b
```

### 6. 数据库操作

#### 6.1 操作步骤

1. 导入 pymysql 模块
2. 建立数据库连接（Connection）
3. 创建游标对象（Cursor）
4. 执行 SQL 语句
5. 处理结果
6. 关闭游标和连接

```python
import pymysql

# 建立连接
conn = pymysql.connect(
    host='localhost',
    port=3306,
    user='root',
    password='123456',
    database='test',
    charset='utf8mb4'
)

# 创建游标
cursor = conn.cursor()

# 执行 SQL
sql = 'SELECT * FROM users'
cursor.execute(sql)

# 获取结果
results = cursor.fetchall()  # 所有行
one = cursor.fetchone()      # 一行
many = cursor.fetchmany(5)   # 指定行数

# 增删改需要提交事务
conn.commit()

# 关闭资源
cursor.close()
conn.close()
```

#### 6.2 增删改查

```python
# 查询所有
def find_all():
    sql = 'SELECT * FROM users'
    cursor.execute(sql)
    return cursor.fetchall()

# 主键查询
def find_by_id(user_id):
    sql = 'SELECT * FROM users WHERE id = %s'
    cursor.execute(sql, (user_id,))
    return cursor.fetchone()

# 主键更新
def update(user_id, name):
    sql = 'UPDATE users SET name = %s WHERE id = %s'
    cursor.execute(sql, (name, user_id))
    conn.commit()

# 主键删除
def delete(user_id):
    sql = 'DELETE FROM users WHERE id = %s'
    cursor.execute(sql, (user_id,))
    conn.commit()
```

> ⚠️ 增删改操作必须调用 conn.commit() 提交事务，否则数据不会真正写入数据库。

### 7. 扩展：多线程

#### 7.1 基础语法

```python
import threading
import time

def task(name):
    for i in range(5):
        print(f'{name} 执行第 {i+1} 次')
        time.sleep(1)

# 创建线程
t1 = threading.Thread(target=task, args=('线程1',))
t2 = threading.Thread(target=task, args=('线程2',))

# 启动线程
t1.start()
t2.start()

# 等待线程结束
t1.join()
t2.join()
```

#### 7.2 线程锁

> ℹ️ 多个线程共享数据时可能出现数据不一致问题，需要使用锁来保证线程安全。

```python
lock = threading.Lock()
count = 0

def add():
    global count
    for _ in range(100000):
        lock.acquire()   # 获取锁
        count += 1
        lock.release()   # 释放锁

# 或者使用 with 语句（推荐）
def add2():
    global count
    for _ in range(100000):
        with lock:
            count += 1
```

#### 7.3 异步 I/O

```python
import asyncio

async def task1():
    print('任务1开始')
    await asyncio.sleep(1)
    print('任务1结束')

async def task2():
    print('任务2开始')
    await asyncio.sleep(2)
    print('任务2结束')

async def main():
    await asyncio.gather(task1(), task2())

asyncio.run(main())
```

#### 7.4 GIL 全局解释器锁（面试高频）

> ⚠️ GIL（Global Interpreter Lock）是 CPython 解释器的一把全局互斥锁，保证**同一时刻只有一个线程执行 Python 字节码**。

**为什么会有 GIL？**
- CPython 的内存管理（引用计数）不是线程安全的
- 用一把全局锁保护解释器内部状态，实现简单且单线程性能好

**GIL 带来的影响：**

| 任务类型 | 多线程是否有效 | 原因 |
|----------|---------------|------|
| CPU 密集（计算、循环） | ❌ 几乎无提升 | 线程争抢 GIL，同一时刻只有一个线程跑 |
| I/O 密集（网络、文件、数据库） | ✅ 有效 | 等待 I/O 时会主动释放 GIL，其他线程可运行 |

```mermaid
flowchart TB
    subgraph CPU["CPU 密集型：多线程被 GIL 串行化"]
        direction LR
        C1["线程1 持锁执行"] --> C2["线程2 排队等待（无法并行）"]
    end
    subgraph IO["I/O 密集型：等待时释放锁"]
        direction LR
        I1["线程1 发起 IO 并释放 GIL"] --> I2["线程2 拿到 GIL 执行"]
    end
```

**绕过 GIL 的三种方式：**
1. **多进程 `multiprocessing`**：每个进程独立的解释器和 GIL，真正并行（见 7.5）
2. **C 扩展 / NumPy / PyTorch**：在 C 层释放 GIL，做真正的并行计算（这也是 AI 计算快的部分原因）
3. **换解释器**：Jython、PyPy 等无 GIL（生态兼容性有代价）

> 💡 **面试标准回答**：Python 多线程受 GIL 限制，CPU 密集型任务无法利用多核，应该用多进程；I/O 密集型任务多线程/协程依然有效，因为阻塞时会释放 GIL。

#### 7.5 多进程 multiprocessing（CPU 密集型首选）

> ℹ️ 多进程通过创建独立进程绕过 GIL，每个进程有独立的 Python 解释器与内存空间，是 CPU 密集型任务的标准方案。

```python
from multiprocessing import Process, Pool
import time

def cpu_task(n):
    """CPU 密集任务：累加求和"""
    total = 0
    for i in range(n):
        total += i * i
    return total

if __name__ == '__main__':   # Windows 下必须放在 main 保护内
    # 方式一：Process 手动创建
    p1 = Process(target=cpu_task, args=(10_000_000,))
    p2 = Process(target=cpu_task, args=(10_000_000,))
    p1.start(); p2.start()
    p1.join();  p2.join()        # 等待子进程结束

    # 方式二：进程池 Pool（推荐）
    with Pool(processes=4) as pool:
        results = pool.map(cpu_task, [10_000_000, 10_000_000, 10_000_000])
        print(results)
```

**进程间通信（IPC）：** 进程内存独立，不能直接共享变量，需要用 `Queue`、`Pipe` 或共享内存。

```python
from multiprocessing import Process, Queue

def producer(q):
    q.put('来自子进程的数据')

if __name__ == '__main__':
    q = Queue()
    p = Process(target=producer, args=(q,))
    p.start()
    print(q.get())   # 来自子进程的数据
    p.join()
```

#### 7.6 多线程 / 多进程 / 协程选型

```mermaid
flowchart TD
    Q{"任务类型？"} -->|"CPU 密集"| P["多进程 multiprocessing<br/>真正的并行计算"]
    Q -->|"I/O 密集 且 高并发"| A["协程 asyncio<br/>单线程事件循环，开销最小"]
    Q -->|"I/O 密集 且 需阻塞库"| T["多线程 threading<br/>阻塞时释放 GIL"]
```

| 方案 | 并行能力 | 开销 | 适用场景 | 代表 API |
|------|----------|------|----------|----------|
| 多线程 | 无法真并行（受 GIL） | 轻 | I/O 密集、需调用阻塞库 | `threading` |
| 多进程 | ✅ 真并行（多核） | 重（内存独立） | CPU 密集（计算、图像处理） | `multiprocessing` |
| 协程 | ❌ 单线程，靠切换 | 极轻 | 高并发 I/O（爬虫、网关、LLM 流式） | `asyncio` |

> 💡 **一句话记忆**：算得多用**多进程**，等得多用**协程**，要兼容老阻塞库用**多线程**。

### 8. 迭代器与生成器

#### 8.1 可迭代对象与迭代器协议

Python 的 `for` 循环背后依赖**迭代器协议**：

| 概念 | 要求 | 说明 |
|------|------|------|
| 可迭代对象 Iterable | 实现 `__iter__()` | list、tuple、dict、str、set 都是 |
| 迭代器 Iterator | 同时实现 `__iter__()` 和 `__next__()` | 每次 `next()` 返回下一个值，耗尽抛 `StopIteration` |

```mermaid
flowchart LR
    A["for x in obj"] --> B{"obj 有 __iter__ ?"}
    B -->|是| C["调用 __iter__ 得到迭代器"]
    C --> D["反复调用 __next__"]
    D -->|有值| E["执行循环体"]
    E --> D
    D -->|StopIteration| F["循环结束"]
```

```python
# for 循环的本质
nums = [1, 2, 3]
it = iter(nums)          # 调用 __iter__ 得到迭代器
while True:
    try:
        x = next(it)     # 调用 __next__
        print(x)
    except StopIteration:
        break

# 自定义迭代器
class CountDown:
    def __init__(self, start):
        self.n = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

for i in CountDown(3):
    print(i)   # 3 2 1
```

#### 8.2 生成器（Generator）

> 💡 生成器是**用函数语法创建迭代器**的便捷方式，核心关键字是 `yield`。调用生成器函数不会立即执行，而是返回一个生成器对象。

```python
def count_up(n):
    """生成器函数：遇到 yield 就暂停，下次 next 从暂停处继续"""
    i = 0
    while i < n:
        yield i          # 产出值并暂停，保留现场
        i += 1

g = count_up(3)
print(next(g))   # 0
print(next(g))   # 1
for x in g:      # 继续从 2 开始
    print(x)     # 2
```

**生成器的两大优势：**
1. **惰性求值**：用到才计算，不一次性占用内存
2. **状态保持**：函数执行现场自动保存，代码比手写迭代器简洁

```python
import sys

# 对比内存：列表 vs 生成器
list_comp = [i for i in range(10_000_000)]     # 一次性占用大量内存
gen_expr  = (i for i in range(10_000_000))     # 生成器表达式，几乎不占内存

print(sys.getsizeof(list_comp))   # 约 80 MB
print(sys.getsizeof(gen_expr))    # 约 200 字节（固定大小）
```

**典型应用：逐行读取大文件（不会撑爆内存）**

```python
def read_large_file(path):
    with open(path, 'r', encoding='utf-8') as f:
        for line in f:            # 文件对象本身就是迭代器
            yield line.strip()

for line in read_large_file('huge.log'):
    if 'ERROR' in line:
        print(line)
```

> ⚠️ **易错点**：生成器只能遍历一次，遍历完就耗尽了；`yield` 与 `return` 的区别是——`return` 结束函数，`yield` 暂停函数并交出值。

### 9. 深浅拷贝

> ⚠️ 面试高频陷阱：Python 中 `b = a` 只是**引用赋值**，不是拷贝。

```python
import copy

a = [1, 2, [3, 4]]

# ① 赋值：a 和 b 指向同一个对象
b = a
b[0] = 99
print(a)   # [99, 2, [3, 4]] —— a 也被改了！

# ② 浅拷贝：只拷贝最外层，内层嵌套对象仍是共享引用
c = copy.copy(a)          # 等价于 a[:]、list(a)、copy.copy(a)
c[0] = 88                 # 改第一层，不影响 a
c[2][0] = 77              # 改嵌套层，a 也被改了！
print(a)   # [99, 2, [77, 4]]

# ③ 深拷贝：递归拷贝所有层级，完全独立
d = copy.deepcopy(a)
d[2][0] = 55
print(a)   # [99, 2, [77, 4]] —— a 不受影响
```

```mermaid
flowchart LR
    subgraph SC["浅拷贝 copy(a)"]
        A1["a 外层列表"] --> O1["内层 [3, 4]（共享引用）"]
        C1["c 外层新列表"] --> O1
    end
    subgraph DC["深拷贝 deepcopy(a)"]
        A2["a 外层列表"] --> O2["内层 [3, 4]"]
        D2["d 外层新列表"] --> O2b["内层 [3, 4]（新对象）"]
    end
```

| 方式 | 外层新对象 | 嵌套对象 | 适用 |
|------|-----------|----------|------|
| `b = a` | ❌ 同一对象 | 共享 | 只想加个别名 |
| `copy.copy(a)` | ✅ | 共享引用 | 一维结构 |
| `copy.deepcopy(a)` | ✅ | 递归新对象 | 嵌套结构、需要完全独立 |

> 💡 **注意**：`copy.deepcopy` 性能开销较大，且会递归拷贝，深层大对象慎用；不可变对象（int、str、tuple）赋值的"修改"其实是创建新对象，不会相互影响。

### 10. 上下文管理器

> ℹ️ `with` 语句背后的协议是**上下文管理器**，它在代码块前后自动执行进入和清理逻辑（如关闭文件、释放锁、提交/回滚事务）。

#### 10.1 with 的原理

```mermaid
flowchart LR
    A["with 表达式 as 变量"] --> B["调用 __enter__()<br/>返回值绑定给变量"]
    B --> C["执行 with 代码块"]
    C -->|正常/异常| D["调用 __exit__()<br/>关闭资源"]
```

```python
# 等价关系
with open('test.txt') as f:
    data = f.read()

# 上面等价于：
f = open('test.txt')
try:
    data = f.read()
finally:
    f.close()   # 无论是否异常都会关闭
```

#### 10.2 自定义上下文管理器

```python
# 方式一：实现 __enter__ / __exit__
class Timer:
    def __enter__(self):
        import time
        self.start = time.time()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        print(f'耗时: {time.time() - self.start:.3f}s')
        # 返回 True 会吞掉异常，通常返回 None/False 让异常继续抛出
        return False

with Timer():
    sum(range(1_000_000))

# 方式二：contextlib.contextmanager 装饰器（更简洁）
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    try:
        yield               # yield 之前的代码相当于 __enter__
        print('执行中...')
    finally:
        print(f'耗时: {time.time() - start:.3f}s')   # 相当于 __exit__

with timer():
    sum(range(1_000_000))
```

### 11. 正则表达式

> ℹ️ 正则表达式用于**匹配、提取、替换**文本，Python 通过内置 `re` 模块支持。

```python
import re

text = '我的手机号是 13812345678，另一个是 13998765432。'

# 1. findall：找所有匹配，返回列表
phones = re.findall(r'1[3-9]\d{9}', text)
print(phones)   # ['13812345678', '13998765432']

# 2. search：找到第一个匹配，返回 Match 对象
m = re.search(r'1[3-9]\d{9}', text)
if m:
    print(m.group())   # 13812345678

# 3. match：从字符串开头匹配
print(re.match(r'我的', text).group())   # 我的

# 4. sub：替换
masked = re.sub(r'1[3-9]\d{9}', '***', text)
print(masked)   # 我的手机号是 ***，另一个是 ***。

# 5. split：按模式分割
print(re.split(r'[，。]', text))

# 6. compile：预编译提升重复使用性能
pattern = re.compile(r'\d+')
print(pattern.findall('a1b22c333'))   # ['1', '22', '333']
```

**常用元字符速查：**

| 元字符 | 含义 | 示例 |
|--------|------|------|
| `.` | 任意字符（除换行） | `a.c` 匹配 abc |
| `\d` / `\D` | 数字 / 非数字 | `\d{3}` 匹配 3 位数字 |
| `\w` / `\W` | 字母数字下划线 / 非 | `\w+` 匹配单词 |
| `\s` / `\S` | 空白字符 / 非空白 | `\s+` 匹配空格 |
| `*` `+` `?` | 0+ / 1+ / 0 或 1 次 | `ab*` |
| `{n,m}` | n 到 m 次 | `\d{2,4}` |
| `[]` | 字符集合 | `[abc]`、`[0-9]` |
| `()` | 分组捕获 | `(\d+)` |
| `^` / `$` | 行首 / 行尾 | `^\d+$` 纯数字 |
| `\|` | 或 | `cat\|dog` |

**常用模式模板：**

```python
# 手机号
r'1[3-9]\d{9}'
# 邮箱
r'[\w.+-]+@[\w-]+(\.[\w-]+)+'
# 中文
r'[\u4e00-\u9fa5]+'
# 18 位身份证
r'\d{17}[\dXx]'
# 分组提取（命名分组）
m = re.match(r'(?P<year>\d{4})-(?P<month>\d{2})', '2026-10')
print(m.group('year'), m.group('month'))   # 2026 10
```

> 💡 **贪婪 vs 非贪婪**：`.*` 是贪婪匹配（尽可能长），`.*?` 是非贪婪匹配（尽可能短）。`re.findall(r'<.+>', '<a><b>')` 返回整个 `<a><b>`，而 `r'<.+?>'` 返回 `<a>` 和 `<b>`。

### 12. 类型注解 typing

> ℹ️ Python 是动态类型语言，类型注解（Type Hints）**不强制运行**，但能提升可读性，并让 IDE、FastAPI、Pydantic 等做静态检查与校验。

```python
from typing import Optional, Union, List, Dict, Tuple, Callable, Any

# 基础注解：变量 : 类型，函数 参数:类型 -> 返回类型
name: str = '张三'
age: int = 18

def greet(name: str, times: int = 1) -> str:
    return f'你好 {name} ' * times

# Optional：等价于 Union[X, None]，表示可为 None
def find_user(uid: int) -> Optional[str]:
    return None if uid < 0 else '张三'

# 容器类型
scores: List[int] = [85, 92]
mapping: Dict[str, int] = {'语文': 85}
pair: Tuple[str, int] = ('张三', 85)
callback: Callable[[int, int], int] = lambda a, b: a + b
```

**Python 3.10+ 新写法（推荐）：**

```python
# 用 | 代替 Union，用内置类型直接泛型化（无需从 typing 导入）
def process(data: list[int], name: str | None = None) -> dict[str, int]:
    return {'count': len(data)}
```

| 旧写法（typing） | 新写法（3.10+） |
|------------------|-----------------|
| `Optional[int]` | `int \| None` |
| `Union[int, str]` | `int \| str` |
| `List[int]` | `list[int]` |
| `Dict[str, int]` | `dict[str, int]` |

> 💡 **与 FastAPI/Pydantic 的关系**：FastAPI 正是靠类型注解 + Pydantic 自动完成请求参数校验和 API 文档生成，这也是它"少写代码多得功能"的关键（详见第 3 章）。

### 13. 日志与单元测试

#### 13.1 logging 日志

> ⚠️ 生产环境不要用 `print` 调试，应该用 `logging`，它支持级别、格式、文件输出、按大小/时间切割。

```python
import logging

# 基础配置（简单场景）
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logging.info('服务启动成功')
logging.warning('磁盘空间不足')
logging.error('数据库连接失败')

# 生产推荐：命名 logger（写日志是模块级的习惯）
logger = logging.getLogger(__name__)

# 输出到文件
handler = logging.FileHandler('app.log', encoding='utf-8')
handler.setFormatter(logging.Formatter('%(asctime)s [%(levelname)s] %(message)s'))
logger.addHandler(handler)
logger.info('写入日志文件')
```

| 级别 | 数值 | 使用场景 |
|------|------|----------|
| DEBUG | 10 | 调试细节 |
| INFO | 20 | 正常运行信息 |
| WARNING | 30 | 潜在问题（默认级别） |
| ERROR | 40 | 出错了但不影响继续运行 |
| CRITICAL | 50 | 严重错误，程序可能崩溃 |

#### 13.2 pytest 单元测试

```python
# 被测试代码 calc.py
def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError('除数不能为零')
    return a / b
```

```python
# 测试代码 test_calc.py
import pytest
from calc import add, divide

# 1. 用 assert 断言（pytest 会自动发现 test_ 开头的函数）
def test_add():
    assert add(1, 2) == 3
    assert add(-1, 1) == 0

# 2. 测试异常
def test_divide_zero():
    with pytest.raises(ValueError):
        divide(1, 0)

# 3. 参数化测试（一组输入跑多次）
@pytest.mark.parametrize('a, b, expected', [
    (1, 2, 3),
    (0, 0, 0),
    (-1, -2, -3),
])
def test_add_params(a, b, expected):
    assert add(a, b) == expected

# 4. fixture：测试前置/后置（如准备数据库连接）
@pytest.fixture
def sample_data():
    print('\n准备测试数据')
    yield [1, 2, 3]        # yield 前是 setup，后是 teardown
    print('\n清理测试数据')

def test_length(sample_data):
    assert len(sample_data) == 3
```

```bash
# 运行测试
pytest                      # 运行当前目录所有测试
pytest -v                   # 显示每个用例
pytest test_calc.py::test_add   # 只跑某个用例
pytest --cov=calc           # 统计覆盖率（需 pytest-cov）
```

> 💡 **单元测试的价值**：保证重构不破坏已有功能。面试中"如何保证代码质量"这一题，可以答：**类型注解 + logging + pytest 单元测试 + CI 自动运行**。

---

## 第3章 Python Web 开发

### 1. FastAPI 介绍

#### 1.1 框架简介

**⚡ 高性能：**
- 基于 Starlette 和 Pydantic
- 性能接近 NodeJS 和 Go
- 异步原生支持
- 自动类型校验

**📝 开发体验：**
- 自动生成 API 文档（Swagger）
- 类型提示（Type Hints）
- 代码编辑器智能提示
- 学习曲线平缓

#### 1.2 依赖安装

```bash
# 安装 FastAPI
pip install fastapi

# 安装 ASGI 服务器（uvicorn）
pip install uvicorn

# 一键安装（包含所有依赖）
pip install fastapi[all]
```

#### 1.3 入门代码

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get('/')
async def root():
    return {'message': 'Hello World'}

@app.get('/items/{item_id}')
async def read_item(item_id: int, q: str | None = None):
    return {'item_id': item_id, 'q': q}
```

#### 1.4 运行服务

```bash
# 基本运行
uvicorn main:app --reload

# 指定主机和端口
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# 参数说明：
# main:app  →  main.py 文件中的 app 对象
# --reload  →  代码修改后自动重启（开发时使用）
# --host    →  监听地址
# --port    →  监听端口
```

#### 1.5 Swagger 文档

> ℹ️ FastAPI 自动生成交互式 API 文档，启动服务后访问：
> - **Swagger UI:** http://127.0.0.1:8000/docs
> - **ReDoc:** http://127.0.0.1:8000/redoc

#### 1.6 接收参数

```python
from fastapi import FastAPI, Query, Path, Body
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

# 1. 路径参数
@app.get('/items/{item_id}')
async def get_item(item_id: int = Path(..., ge=1)):
    return {'item_id': item_id}

# 2. 查询参数
@app.get('/items/')
async def list_items(
    skip: int = 0,
    limit: int = 10,
    q: Optional[str] = Query(None, max_length=50)
):
    return {'skip': skip, 'limit': limit, 'q': q}

# 3. 请求体（JSON）
class Item(BaseModel):
    name: str
    price: float
    description: Optional[str] = None

@app.post('/items/')
async def create_item(item: Item):
    return item

# 4. 表单数据
from fastapi import Form

@app.post('/login/')
async def login(username: str = Form(...), password: str = Form(...)):
    return {'username': username}
```

### 2. Web 案例

#### 2.1 项目结构

```
my_project/
├── main.py           # 入口文件
├── models.py         # 数据模型（Pydantic / ORM）
├── schemas.py        # 请求/响应模式
├── database.py       # 数据库配置
├── routers/          # 路由模块
│   ├── __init__.py
│   ├── items.py
│   └── users.py
├── requirements.txt  # 依赖清单
└── .env              # 环境变量
```

#### 2.2 实现代码示例

```python
# database.py - 数据库配置
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = 'sqlite:///./test.db'

engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    connect_args={'check_same_thread': False}
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# models.py - 数据模型
from sqlalchemy import Column, Integer, String, Float
from database import Base

class Item(Base):
    __tablename__ = 'items'
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, index=True)
    price = Column(Float)
    description = Column(String)

# main.py - 主入口
from fastapi import FastAPI, Depends, HTTPException
from sqlalchemy.orm import Session
import models
from database import engine, SessionLocal

models.Base.metadata.create_all(bind=engine)

app = FastAPI()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get('/items/')
def list_items(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    items = db.query(models.Item).offset(skip).limit(limit).all()
    return items

@app.post('/items/')
def create_item(name: str, price: float, db: Session = Depends(get_db)):
    db_item = models.Item(name=name, price=price)
    db.add(db_item)
    db.commit()
    db.refresh(db_item)
    return db_item
```

### 3. REST API 接口文档

> ℹ️ 以下是博客系统的完整 REST API 接口设计，包含 CRUD 五个接口。

#### 3.1 查询所有博客

| 项目 | 说明 |
|------|------|
| 请求方式 | `GET` |
| 请求路径 | `/posts/` |
| 请求参数 | 无 |

**响应示例：**

```json
{
    "code": 200,
    "msg": "查询成功",
    "data": [
        {
            "id": 1,
            "title": "Python编程入门指南",
            "content": "Python程序设计...",
            "author": "叩丁狼"
        }
    ]
}
```

#### 3.2 根据 ID 查询

| 项目 | 说明 |
|------|------|
| 请求方式 | `GET` |
| 请求路径 | `/posts/{post_id}` |
| 请求参数 | 路径参数，博客 ID |

**响应示例：**

```json
{
    "code": 200,
    "msg": "查询成功",
    "data": {
        "id": 1,
        "title": "Python编程入门指南",
        "content": "Python程序设计...",
        "author": "叩丁狼"
    }
}
```

#### 3.3 新增博客

| 项目 | 说明 |
|------|------|
| 请求方式 | `POST` |
| 请求路径 | `/posts/` |
| 请求参数 | JSON 请求体 |

**请求参数：**

```json
{
    "author": "叩丁狼",
    "content": "Python程序设计...",
    "title": "Python编程入门指南"
}
```

#### 3.4 更新博客

| 项目 | 说明 |
|------|------|
| 请求方式 | `PUT` |
| 请求路径 | `/posts/{id}` |
| 请求参数 | 路径参数（博客 ID）+ JSON 请求体 |

**请求参数：**

```json
{
    "author": "叩丁狼",
    "content": "更新后的内容...",
    "title": "更新后的标题"
}
```

#### 3.5 删除博客

| 项目 | 说明 |
|------|------|
| 请求方式 | `DELETE` |
| 请求路径 | `/posts/{post_id}` |
| 请求参数 | 路径参数，博客 ID |

**响应示例：**

```json
{
    "status": 200,
    "msg": "删除成功"
}
```

#### 3.6 接口汇总

| 接口 | 方法 | 路径 | 参数 |
|------|------|------|------|
| 查询所有 | GET | `/posts/` | 无 |
| 根据 ID 查询 | GET | `/posts/{post_id}` | 路径参数 |
| 新增 | POST | `/posts/` | JSON 请求体 |
| 更新 | PUT | `/posts/{id}` | 路径参数 + JSON 请求体 |
| 删除 | DELETE | `/posts/{post_id}` | 路径参数 |

### 4. FastAPI 进阶

#### 4.1 依赖注入（Depends）

> ℹ️ 依赖注入是 FastAPI 的核心设计：把"公共逻辑"（数据库会话、当前用户、分页参数）抽成依赖，用 `Depends` 注入到路由函数中，实现复用与解耦。

```python
from fastapi import FastAPI, Depends, Query

app = FastAPI()

# 1. 定义依赖：公共分页参数
def pagination(skip: int = 0, limit: int = Query(10, le=100)):
    return {'skip': skip, 'limit': limit}

# 2. 定义依赖：模拟数据库会话（可 yield，请求结束自动清理）
def get_db():
    db = 'db_session'
    try:
        yield db          # yield 前是准备，后是清理
    finally:
        print('关闭数据库连接')

# 3. 在路由中注入多个依赖
@app.get('/items/')
def list_items(page: dict = Depends(pagination), db: str = Depends(get_db)):
    return {'page': page, 'db': db}
```

**依赖嵌套与类依赖：**

```python
# 依赖可以嵌套：get_current_user 依赖 token 解析
from fastapi import Header, HTTPException

def get_current_user(token: str = Header(...)):
    if token != 'valid_token':
        raise HTTPException(status_code=401, detail='无效令牌')
    return {'user_id': 1, 'name': '张三'}

@app.get('/profile/')
def profile(user: dict = Depends(get_current_user)):
    return user
```

#### 4.2 中间件（Middleware）

> ℹ️ 中间件在**每个请求进入路由前**和**响应返回前**执行，常用于日志、耗时统计、CORS、统一异常处理。

```mermaid
flowchart LR
    A["客户端请求"] --> B["中间件<br/>记录耗时/CORS"]
    B --> C["路由处理函数"]
    C --> D["中间件<br/>追加响应头"]
    D --> E["客户端响应"]
```

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware('http')
async def add_process_time(request: Request, call_next):
    start = time.time()
    response = await call_next(request)          # 继续交给下一个处理环节
    response.headers['X-Process-Time'] = f'{time.time() - start:.4f}'
    return response

# 跨域 CORS（前后端分离必备）
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=['*'],
    allow_methods=['*'],
    allow_headers=['*'],
)
```

#### 4.3 JWT 用户鉴权

> ℹ️ JWT（JSON Web Token）是无状态鉴权方案：服务端签发 token，客户端每次请求带上它，服务端校验签名和过期时间，无需在服务端保存会话。

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as FastAPI
    U->>S: POST /login 提交用户名+密码
    S->>S: 校验密码，生成 JWT（含用户ID+过期时间，密钥签名）
    S-->>U: 返回 access_token
    U->>S: 请求 /me，Header 携带 Bearer token
    S->>S: 校验签名与过期时间
    S-->>U: 返回受保护资源
```

```python
# pip install python-jose[cryptography] passlib[bcrypt]
from datetime import datetime, timedelta
from jose import jwt, JWTError
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer

SECRET_KEY = 'your-secret-key'     # 生产环境应放在环境变量
ALGORITHM = 'HS256'
oauth2_scheme = OAuth2PasswordBearer(tokenUrl='login')
app = FastAPI()

def create_token(user_id: int) -> str:
    payload = {
        'sub': str(user_id),
        'exp': datetime.utcnow() + timedelta(hours=2)   # 过期时间
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def get_current_user(token: str = Depends(oauth2_scheme)) -> int:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return int(payload['sub'])
    except JWTError:
        raise HTTPException(status_code=401, detail='令牌无效或已过期')

@app.post('/login')
def login(username: str, password: str):
    # 实际应校验数据库中的用户名密码
    return {'access_token': create_token(1), 'token_type': 'bearer'}

@app.get('/me')
def me(user_id: int = Depends(get_current_user)):
    return {'user_id': user_id}
```

#### 4.4 SSE 流式输出（LLM 场景必备）

> ℹ️ 大模型逐字输出靠 **SSE（Server-Sent Events）**：服务端保持一个 HTTP 长连接，持续 `yield` 数据块，前端逐段渲染。

```python
import asyncio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def generate_text(prompt: str):
    """模拟大模型流式生成"""
    for ch in f'你问的是：{prompt}。这是逐字生成的回答……':
        yield f'data: {ch}\n\n'      # SSE 规范：每条消息以 data: 开头，\n\n 结尾
        await asyncio.sleep(0.1)

@app.get('/chat')
async def chat(prompt: str):
    return StreamingResponse(
        generate_text(prompt),
        media_type='text/event-stream'   # SSE 固定 MIME 类型
    )
```

```javascript
// 前端消费 SSE
const es = new EventSource('/chat?prompt=你好');
es.onmessage = (e) => { document.getElementById('out').textContent += e.data; };
```

| 方案 | 方向 | 特点 | 适用 |
|------|------|------|------|
| SSE | 单向（服务端→客户端） | 基于 HTTP，自动重连，简单 | LLM 流式回答、进度推送 |
| WebSocket | 双向 | 全双工，需握手升级 | 实时聊天、协同编辑 |
| 轮询 | 客户端→服务端 | 简单但浪费请求 | 低频状态查询 |

---

## 第4章 AI 项目落地的痛点

### 1. 概述

从短视频的火爆热议到新闻的权威报道，仿佛只要搭上 AI 这趟快车，就能"一飞冲天"。然而现实很尴尬：大多数企业的 AI 项目"雷声大，雨点小"，前期宣传得轰轰烈烈，真正落地实施时却无声无息。下面剖析 AI 项目落地过程中的核心痛点。

### 2. 痛点分析

#### 2.1 领域知识缺失

模型不懂行业术语、公司内部黑话和产品信息，导致回答不专业、不准确，甚至产生错误。

> **案例：金融客服机器人**
> - 业务需求：在金融领域，用户 OTC 指"场外交易"
> - 用户问："我的 OTC 怎么还没审核通过"
> - 模型回答了错误或无关的信息，直接损害客户信任
> - 原因：模型学习了大量公共知识，但没学过公司的业务知识

#### 2.2 格式与任务不匹配

业务需要结构化输出（如意图标签、JSON 格式），但模型倾向于生成自由文本，导致输出结果难以被后端系统解析和集成。

> **案例：商品信息抽取**
> - 业务需求：商品信息需要固定 JSON 格式以录入数据库
> - 用户问：从"Apple/苹果 iPhone 15 Pro Max 国行原装 1TB 蓝色"中提取信息
> - 期望回答：`{"brand": "Apple", "model": "iPhone 15 Pro Max", ...}`

#### 2.3 价值观和风格偏差

模型风格随机，可能不符合企业所需的严谨、中立、专业的客服语调，甚至存在安全风险。

> **案例：高端品牌客服**
> - 业务需求：客服回复需体现专业、矜持、高端的品牌形象
> - 用户问："你们这款奢侈品包怎么这么容易有划痕？"
> - 期望回答体现品牌调性，而非随意回答

#### 2.4 数据分布偏移

模型无法获取和理解公司内部的非公开文档、知识库和最新政策，无法构建基于私有知识的智能问答应用。

> **案例：企业内部知识库问答**
> - 业务需求：模型需要能阅读公司内部《员工福利政策 V2.3.pdf》并给出准确答案
> - 用户问："我们公司今年的团建预算标准是多少？什么时候申请？"

#### 2.5 部署与推理成本高

1. **巨大的部署与推理成本**：训好的大模型对计算资源（GPU 显存）要求极高。一个 7B 参数的模型仅加载就需要约 14GB 显存。参数少速度快，参数多更准确。
2. **推理速度慢**：用户问一个问题，模型需要较长时间才能给出答案，影响用户体验。

### 3. 总结

| 痛点 | 核心问题 |
|------|----------|
| 领域知识缺失 | 模型缺乏行业术语、企业内部知识，回答不专业 |
| 格式与任务不匹配 | 输出为自由文本而非结构化数据，难以集成 |
| 价值观和风格偏差 | 模型风格随机，不符合品牌调性，存在合规风险 |
| 数据分布偏移 | 无法访问企业内部非公开文档和最新政策 |
| 部署与推理成本高 | GPU 显存要求高，推理速度慢，运营成本高昂 |

> 💡 这些痛点正是**模型微调**要解决的核心问题，通过微调可以让预训练模型适应特定领域和任务。

---

## 第5章 模型微调与 LLM 应用技术

### 1. 什么是模型？

模型的核心功能在于描述**输入数据**与**输出结果**之间的关系，并把这个关系变成一个可以反复使用的工具。模型就是机器学习算法从**数据**中**学**到的一个"规律"，然后保存下来变成可以反复使用的**工具**。

> 业务越复杂，训练集就需要越多。

### 2. 什么是模型微调？

模型微调是**迁移学习**在深度学习中的一种核心技术。迁移学习的主要思想是将从一个领域（源领域）学习到的知识、经验或技能，应用到另一个相关但不同的领域（目标领域）中，核心在于实现知识的有效迁移与再利用。

#### 2.1 预训练模型

预训练模型是指已经在大量数据上训练过的模型，这些数据通常是通用的、广泛的语料库或数据集。

**特点：**
- **大规模训练**：在 Wikipedia、Common Crawl、BooksCorpus 等大规模数据集上训练
- **通用特征**：学习到丰富的语言特征表示
- **可迁移**：能在多种下游任务中应用

#### 2.2 模型微调

微调是指将预训练模型应用到特定任务的数据集上，并调整模型的参数，使其更好地适应新任务。

**微调的作用：**
- **保留通用知识**：预训练模型已学到语法、句法、基础语义和部分常识
- **适应特定任务**：让模型学习特定任务的特征
- **降低训练成本**：不需要从零开始训练

#### 2.3 微调的分类

| 微调类型 | 说明 | 代表方法 |
|----------|------|----------|
| 全量微调（Full Fine-Tuning） | 更新模型所有参数，效果最好但成本极高 | Full FT |
| 参数高效微调（PEFT） | 只更新极少部分参数，大幅降低显存和存储成本 | LoRA, QLoRA, Adapter, Prefix Tuning |
| 指令微调（SFT） | 用指令-回答对训练模型遵循指令 | Alpaca, Vicuna |
| 人类反馈强化学习（RLHF） | 通过人类偏好对齐模型输出 | InstructGPT |
| 直接偏好优化（DPO） | 无需奖励模型，直接用偏好数据优化 | DPO, KTO |

### 3. 常用的预训练模型及其微调方法

> **概念辨析：**
> - NLP（自然语言处理）= NLU（自然语言理解）+ NLG（自然语言生成）
> - 普通模型 = NLU + NLG
> - 推理模型 = NLU + NLI（自然语言推理）+ NLG

#### 3.1 AE 模型（BERT 模型）

BERT（Bidirectional Encoder Representations from Transformers）由 Google 于 2018 年 10 月提出，基于 Transformer 的预训练语言模型。**适合语言理解任务，不适合生成式任务。**

##### 3.1.1 BERT 的预训练

BERT 包含两个预训练任务（自监督学习）：

**任务一：Masked Language Model（MLM，带 mask 的语言模型训练）**
- 在原始训练文本中，随机抽取 15% 的 token 作为 MASK 任务对象
- 被选中的 token 有 3 种情况：
  - 80% 概率：用 `[MASK]` 标记替换
  - 10% 概率：用随机词替换
  - 10% 概率：保持不变

**任务二：Next Sentence Prediction（NSP，下一句预测）**

> **自监督学习**：从文本数据本身自动构造标签，不需要人工打标签。数据是裸文本，自己造出标签来训练自己。

##### 3.1.2 BERT 微调

四大典型 NLP 微调任务：

| 任务类型 | 输入格式 | 输出说明 |
|----------|----------|----------|
| 句子对任务 | `[CLS]` + 句子1 + `[SEP]` + 句子2 + `[SEP]` | 分类结果（如是否相似） |
| 文本分类（最常用） | `[CLS]` + 句子 + `[SEP]` | `[CLS]` 隐藏状态经全连接层输出分类 |
| 问答任务 | `[CLS]` + 问题 + `[SEP]` + 段落 + `[SEP]` | 标注答案起始和结束位置 |
| 序列标注 | `[CLS]` + 句子 + `[SEP]` | 每个token的标注结果 |

#### 3.2 AR 模型（GPT 模型）

GPT 是大模型的典型代表，采用**无监督预训练 + 有监督微调**的方式，适用于**自然语言生成（NLG）**任务。与 BERT 最大区别：GPT 使用上文预测单词（自回归），BERT 使用双向上下文预测单词。

##### 3.2.1 GPT 的预训练

基于**自回归（Autoregressive）**原理，根据已知上下文预测下一个词的概率。通过在大规模文本数据上训练，捕捉语言的统计规律和语义信息。

##### 3.2.2 GPT 的微调

GPT 大模型微调包含：

| 任务类型 | 说明 |
|----------|------|
| 分类任务 | 给定文本，输出分类结果（如情感分类） |
| 蕴含任务 | 从第一句话能否推出第二句话 |
| 相似度任务 | 判断两句话的语义相似度 |
| 多选任务 | 从多个选项中选择正确答案 |

#### 3.3 BERT vs GPT 对比

| 对比维度 | BERT（AE 模型） | GPT（AR 模型） |
|----------|-----------------|----------------|
| 预训练方式 | 双向上下文预测（MLM） | 自回归（上文预测下文） |
| 擅长任务 | 语言理解（NLU） | 语言生成（NLG） |
| 架构 | Transformer 编码器 | Transformer 解码器 |
| 典型应用 | 文本分类、问答、序列标注 | 文本生成、对话、代码生成 |

### 4. 大模型微调技术详解

> 随着大语言模型（LLM）的崛起，微调技术从传统 NLP 微调发展为专门针对大模型的参数高效微调方法。

#### 4.1 全量微调 vs 参数高效微调

| 对比维度 | 全量微调（Full FT） | 参数高效微调（PEFT） |
|----------|---------------------|----------------------|
| 更新参数量 | 100%（数十亿参数） | <1%（几百万参数） |
| 显存需求 | 极高（需多张 A100） | 低（单卡可完成） |
| 存储成本 | 每个任务存一份完整模型 | 只存几 MB 的增量权重 |
| 效果 | 最好 | 接近全量微调（差距很小） |
| 适用场景 | 资源充足、追求最优效果 | 资源有限、多任务部署 |

#### 4.2 LoRA（Low-Rank Adaptation）

> 💡 目前工业界最主流的微调方法。

**核心思想**：不直接修改原始权重矩阵 W，而是在旁边加一个低秩分解矩阵 ΔW = A × B，其中 A 和 B 的维度远小于 W。

```
原始：h = W × x
LoRA：h = W × x + B × A × x
            └── 只训练 A 和 B ─┘
```

**关键参数：**

| 参数 | 说明 | 典型值 |
|------|------|--------|
| `r`（rank） | 低秩矩阵的秩，越大表达能力越强但参数越多 | 8, 16, 32, 64 |
| `alpha` | 缩放因子，控制 LoRA 分支的权重，通常 `alpha/r` 作为缩放比 | 16, 32, 64 |
| `target_modules` | 对哪些模块应用 LoRA | q_proj, v_proj, k_proj, o_proj |
| `dropout` | LoRA 层的 dropout 比例 | 0.05, 0.1 |

**LoRA 代码示例（PEFT 库）：**

```python
from peft import LoraConfig, get_peft_model, TaskType

# 配置 LoRA
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,       # 任务类型
    r=8,                                 # 低秩矩阵的秩
    lora_alpha=32,                      # 缩放因子
    lora_dropout=0.1,                   # dropout
    target_modules=["q_proj", "v_proj"] # 应用 LoRA 的模块
)

# 应用 LoRA 到模型
model = get_peft_model(base_model, lora_config)
model.print_trainable_parameters()
# 输出: trainable params: 1,572,864 || all params: 7,000,000,000 || trainable%: 0.02
```

#### 4.3 QLoRA（Quantized LoRA）

> 💡 QLoRA = 4-bit 量化 + LoRA，让单张消费级显卡也能微调 65B 大模型。

**核心创新：**
1. **4-bit NormalFloat 量化**：将基础模型权重量化到 4-bit，大幅减少显存
2. **双重量化**：对量化常数本身再量化，进一步节省显存
3. **分页优化器**：使用 NVIDIA 统一内存，避免显存溢出

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
from peft import LoraConfig, get_peft_model
import torch

# 4-bit 量化配置
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                    # 4-bit 量化
    bnb_4bit_quant_type="nf4",           # NormalFloat4
    bnb_4bit_compute_dtype=torch.float16, # 计算精度
    bnb_4bit_use_double_quant=True,      # 双重量化
)

# 加载模型（4-bit）
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b",
    quantization_config=bnb_config,
    device_map="auto"
)

# 应用 LoRA
lora_config = LoraConfig(
    r=8, lora_alpha=16, lora_dropout=0.1,
    target_modules=["q_proj", "v_proj", "k_proj", "o_proj"]
)
model = get_peft_model(model, lora_config)
```

**显存对比：**

| 模型规模 | 全量微调 | LoRA | QLoRA |
|----------|----------|------|-------|
| 7B | ~80GB | ~20GB | **~6GB** |
| 13B | ~160GB | ~40GB | ~12GB |
| 65B | ~800GB | ~200GB | ~48GB |

#### 4.4 其他 PEFT 方法

| 方法 | 核心思想 | 特点 |
|------|----------|------|
| **Adapter Tuning** | 在 Transformer 层间插入小型瓶颈网络 | 增加推理延迟 |
| **Prefix Tuning** | 在输入前加可学习的虚拟前缀 token | 不改变模型结构 |
| **P-Tuning v2** | 在每层都加可学习的前缀 | 适配各种任务规模 |
| **Prompt Tuning** | 只优化输入嵌入层的虚拟 prompt | 参数量最少，效果稍弱 |

#### 4.5 SFT 指令微调

> 指令微调（Supervised Fine-Tuning）是让模型学会"听从人类指令"的关键步骤。

**数据格式（Alpaca 格式）：**

```json
{
    "instruction": "请将以下英文翻译为中文",
    "input": "Hello, how are you?",
    "output": "你好，你怎么样？"
}
```

**代码示例（使用 LLaMA-Factory 框架）：**

```bash
# 使用 LLaMA-Factory 进行 LoRA 微调
llamafactory-cli train \
    --model_name_or_path meta-llama/Llama-2-7b \
    --dataset alpaca_gpt4_zh \
    --finetuning_type lora \
    --lora_rank 8 \
    --lora_alpha 32 \
    --output_dir ./output/lora_model \
    --per_device_train_batch_size 4 \
    --gradient_accumulation_steps 4 \
    --learning_rate 5e-5 \
    --num_train_epochs 3
```

#### 4.6 RLHF 与 DPO

> 指令微调后的模型能"听话"了，但回答质量和对齐人类偏好还需要进一步优化。

| 阶段 | 方法 | 说明 |
|------|------|------|
| SFT | 指令微调 | 让模型学会遵循指令 |
| 奖励模型训练 | RM | 训练一个打分模型评估回答质量 |
| PPO | 强化学习优化 | 用奖励模型的分数引导模型优化 |
| DPO | 直接偏好优化 | 跳过奖励模型，直接用偏好对训练 |

**RLHF 三阶段流程：**

```
预训练模型 → SFT（指令微调） → RM（奖励模型） → PPO（强化学习）
```

**DPO 简化流程：**

```
预训练模型 → SFT（指令微调） → DPO（直接偏好优化）
```

**DPO 偏好数据格式：**

```json
{
    "prompt": "如何学习Python？",
    "chosen": "建议从基础语法开始，依次学习...",
    "rejected": "随便学学就行"
}
```

### 5. 微调后的模型评估

#### 5.1 常用评估指标

| 任务类型 | 评估指标 |
|----------|----------|
| 文本分类 | Accuracy, Precision, Recall, F1 |
| 问答任务 | Exact Match (EM), F1 |
| 文本生成 | BLEU, ROUGE, Perplexity |
| 对话质量 | 人工评估, GPT-4 自动评估 |
| 指令遵循 | IFEval (Instruction Following Eval) |

#### 5.2 大模型专用基准

| 基准测试 | 评估能力 |
|----------|----------|
| MMLU | 多任务语言理解（57 个学科） |
| HumanEval | 代码生成能力 |
| GSM8K | 数学推理 |
| C-Eval | 中文综合能力 |
| MT-Bench | 多轮对话能力 |

### 6. 微调技术总结

| 技术层次 | 方法 | 适用场景 |
|----------|------|----------|
| 基础微调 | 全量微调 | 资源充足，追求最优效果 |
| 参数高效微调 | LoRA / QLoRA | 资源有限，多任务部署 |
| 指令对齐 | SFT | 让模型遵循指令 |
| 偏好对齐 | RLHF / DPO | 对齐人类偏好，提升回答质量 |
| 垂直领域 | 领域 SFT + DPO | 医疗、法律、金融等垂直场景 |

> 💡 **微调 vs 提示工程 vs RAG：**
> - **提示工程**：不改模型，靠 prompt 引导，零成本但能力有限
> - **RAG**：不改模型，外挂知识库，适合动态知识更新
> - **微调**：改模型参数，适合固定领域、特定风格、格式约束
> - 实际项目中三者结合使用效果最佳

---

## 第6章 AI 开发环境搭建

### 1. 基础环境

#### 1.1 处理器概念

| 处理器 | 全称 | 说明 |
|--------|------|------|
| CPU | Central Processing Unit | 中央处理器，擅长逻辑、调度、串行计算 |
| GPU | Graphics Processing Unit | 图形处理器，擅长大规模并行，AI 训练主力 |
| NPU | Neural Processing Unit | 神经网络处理器，AI 推理专用 |
| TPU | Tensor Processing Unit | 谷歌张量处理器 |
| DPU | Data Processing Unit | 数据处理器，网络/存储加速 |
| XPU | - | 通用名词，泛指所有 AI 加速卡 |

#### 1.2 确认 GPU 支持

> ⚠️ 必须拥有 NVIDIA（英伟达）显卡，AMD 显卡无法使用 CUDA 进行加速。

**检查方式：**
- 右键桌面，查看是否有"NVIDIA 控制面板"选项
- 通过任务管理器 → 性能 → GPU 查看
- 通过设备管理器 → 显示适配器查看

#### 1.3 安装 Python

推荐使用 Python 3.10 或更高版本。安装 Anaconda 或 Miniconda 管理独立 Python 环境。

```bash
# 可从清华大学开源软件镜像站下载获得更快速度
# 创建虚拟环境
conda create -n ai_dev python=3.10
conda activate ai_dev
```

### 2. 安装 NVIDIA 驱动与 CUDA 工具包

需要安装三个组件：

| 组件 | 说明 |
|------|------|
| NVIDIA 驱动 | 硬件显卡驱动，告诉系统如何使用显卡 |
| CUDA | NVIDIA 高性能计算库，用于 3D 渲染和深度学习 |
| cuDNN | NVIDIA 针对深度学习的工具库，在 CUDA 之上 |

#### 2.1 NVIDIA 驱动

1. **检查**：设备管理器 → 显示适配器，确认是否有 NVIDIA 显卡
2. **安装**：前往 NVIDIA 驱动下载网站，选择适合自己显卡的驱动
3. **验证**：打开 cmd，输入 `nvidia-smi`，显示显卡信息即安装成功

#### 2.2 查看支持的 CUDA 版本

1. 打开 NVIDIA 控制面板 → 左下角"系统信息"
2. 点击"组件"，查看 NVCUDA64.DLL 的驱动型号
3. 支持的最高 CUDA 版本及以下版本均可使用

#### 2.3 安装 CUDA

CUDA（Compute Unified Device Architecture）是 NVIDIA 开发的通用并行计算平台和编程模型。

1. 前往 CUDA 下载网站，选择对应版本
2. 选择操作系统、系统架构、系统版本、安装类型
3. 下载后按提示安装

**环境变量配置：**
- 在系统环境变量 Path 中添加：
  - `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\bin`
  - `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\libnvvp`

**验证**：打开 cmd，输入 `nvcc -V`，正确输出 CUDA 版本信息即安装成功。

#### 2.4 安装 cuDNN

前往 cuDNN 下载页面，下载对应版本的 cuDNN 库，按步骤安装即可。

### 3. 安装 PyTorch

PyTorch 是开源深度学习框架，用于构建神经网络、完成模型训练和预测。支持多种 AI 模型训练与部署，具备灵活性和易用性。

#### 3.1 创建虚拟环境

```bash
# 为每个项目创建独立的虚拟环境
conda create -n ai_dev python=3.10
conda activate ai_dev
```

#### 3.2 安装 PyTorch

访问 PyTorch 官网，根据操作系统、包管理器、CUDA 版本选择对应安装命令。

```bash
# 使用 CUDA 12.6 和 pip 安装
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu126

# 国内镜像加速
pip3 install torch torchvision -i https://mirrors.aliyun.com/pypi/simple/
```

### 4. 环境验证

```python
# 1. 导入必要的库
import torch

# 2. 检查 PyTorch 和 CUDA
print(f"PyTorch版本: {torch.__version__}")
print(f"CUDA是否可用: {torch.cuda.is_available()}")

# 3. 查看 GPU 信息
if torch.cuda.is_available():
    print(f"GPU数量: {torch.cuda.device_count()}")
    print(f"GPU名称: {torch.cuda.get_device_name(0)}")
```

### 5. 总结

| 步骤 | 验证命令 |
|------|----------|
| NVIDIA 驱动 | `nvidia-smi` |
| CUDA 工具包 | `nvcc -V` |
| PyTorch + CUDA | `torch.cuda.is_available()` |

**常见问题：**
- **CUDA not found 错误**：PyTorch 与本地 CUDA 版本不匹配，请在 PyTorch 官网重新核对安装命令
- **GPU 显存不足**：减小 batch_size 或使用更小的模型

---

## 第7章 模型训练的核心流程

> 模型训练是使用与最终应用场景紧密相关的**样本任务数据集（训练集）**，来"教导"机器学习模型以提升（优化）其性能的关键过程。

### 1. 数据准备

数据定义了模型的知识边界，决定了模型的性能上限。

#### 1.1 数据的组成要素

| 组成 | 说明 | 示例（波士顿房价） |
|------|------|-------------------|
| 特征 | 模型的输入数据 | 犯罪率、房间数、学区评分等 |
| 标签/目标值 | 模型输出结果 | 房屋价格（单位：千美元） |
| 样本 | 包含特征和标签的完整记录 | 一条房屋记录 |

#### 1.2 数据划分

| 数据集类型 | 主要用途 | 占比 | 理解 |
|-----------|----------|------|------|
| 训练集 | 模型学习的数据，用于训练模型参数 | 60-80% | 教科书与课堂练习 |
| 验证集 | 验证模型效果，选择最佳模型 | 10-20% | 模拟考试与作业 |
| 测试集 | 最终评估模型性能 | 10-20% | 期末考试 |

#### 1.3 PyTorch 中的数据表示

对于任何 AI 模型，数据必须以数字形式表征。PyTorch 通过**张量（Tensor）**实现数据表征。

```python
import torch
import numpy as np

# 张量是多维数字数组
# 标量：零维张量
data = torch.tensor(5)

# 向量：一维张量
data = torch.tensor([1, 2, 3])

# 矩阵：二维张量
data = torch.tensor([[1, 2], [3, 4]])

# NumPy 转换为 Tensor
np_data = np.array([1, 2, 3])
tensor_data = torch.from_numpy(np_data)
```

#### 1.4 文本预处理

文本数据需要转换为数字形式：**分词 → 构建词表 → 转换为词向量**。

##### 1.4.1 分词

将连续的字序列按照规范重新组合成词序列。

```
原文：叩丁狼教育是一家公司，旗下有狼码程序员品牌。
分词：['叩丁狼', '教育', '是', '一家', '公司', '，', '旗下', '有', '狼码', '程序员', '品牌', '。']
```

##### 1.4.2 词表构建

词表是将单词映射到唯一整数 ID 的字典。

| 词语 | ID（索引） |
|------|-----------|
| 叩丁狼 | 0 |
| 教育 | 1 |
| 是 | 2 |
| 一家 | 3 |

**构建流程：**
1. 文本收集与加载
2. 文本预处理（分词）
3. 统计词频，过滤低频词
4. 建立 词→ID 和 ID→词 的映射

##### 1.4.3 词向量

将词语映射到实数向量空间，将人类可读的文本转换为机器可理解的数值形式。

**① One-Hot 编码**

每个词对应向量中的一个位置，该位置为 1，其他为 0。向量长度等于词表大小。

```python
import numpy as np

vocab = {'<UNK>': 0, '教育': 1, '是': 2, '一家': 3}
# '教育' 的 one-hot 编码: [0, 1, 0, 0]
```

> ⚠️ One-Hot 编码的缺点：维度高、稀疏、无法表达词语间语义关系。

**② 词嵌入（Embedding）**

`nn.Embedding` 将离散的单词索引映射到连续的稠密向量。

```python
import torch
import torch.nn as nn

vocab = {'<PAD>': 0, '<UNK>': 1, '猫': 2, '狗': 3, '老虎': 4, '狮子': 5}
# 词嵌入层
embedding = nn.Embedding(num_embeddings=len(vocab), embedding_dim=3)
# 查词向量
input_ids = torch.tensor([2, 3])  # '猫', '狗'
output = embedding(input_ids)
```

**③ 大模型中的词向量（扩展）**

大模型使用 Tokenizer 完成词嵌入过程。

```bash
# 安装 transformers 库
pip install transformers
pip install transformers -i https://mirrors.aliyun.com/pypi/simple/
```

**④ 分词器（Tokenizer）与 BPE 算法**

> ℹ️ 大模型不直接处理"字/词"，而是先把文本切成 **Token（子词）** 再映射为 ID。主流算法是 **BPE（Byte-Pair Encoding，字节对编码）**。

**三种分词粒度：**

| 粒度 | 说明 | 缺点 |
|------|------|------|
| 字符级 | 每个字/字母一个 token | 序列太长，语义弱 |
| 词级 | 每个词一个 token | 词表爆炸，无法处理未登录词 |
| **子词级（BPE）** | 高频词整体存、低频词拆成子词 | 兼顾词表大小与泛化 ← 主流 |

**BPE 核心思想：从字符开始，反复合并出现频率最高的相邻字符对。**

```mermaid
flowchart LR
    A["初始词表：字符集合<br/>l o w e r s t ..."] --> B["统计相邻字符对频率"]
    B --> C["合并最高频的一对<br/>如 (e,s) → es"]
    C --> D{"词表达到目标大小？"}
    D -->|否| B
    D -->|是| E["得到最终子词词表"]
```

```
示例：low / lower / lowest
第1轮：最高频对 (e,s) → 合并为 "es"
第2轮：(es,t) → "est"
第3轮：(l,o) → "lo"
最终："low" 独立成词，"lowest" → "low" + "est" 两个 token
```

```python
from transformers import AutoTokenizer

# 加载分词器（每个模型配套自己的词表）
tokenizer = AutoTokenizer.from_pretrained('bert-base-chinese')

text = '叩丁狼教育'
encoded = tokenizer(text)
print(encoded['input_ids'])                       # [101, ...]
print(tokenizer.convert_ids_to_tokens(encoded['input_ids']))
# ['[CLS]', '叩', '丁', '狼', '教', '育', '[SEP]']

# 解码回到文本
print(tokenizer.decode(encoded['input_ids']))     # [CLS] 叩丁狼教育 [SEP]
```

**常见特殊 Token：**

| Token | 作用 |
|-------|------|
| `[CLS]` / `[SEP]` | BERT 的句首标志 / 句子分隔符 |
| `[PAD]` | 填充，把不同长度序列补齐到同一长度 |
| `[UNK]` | 未知词，词表中不存在的 token |
| `<BOS>` / `<EOS>` | 生成模型的序列开始 / 结束标志 |

### 2. 模型选择

#### 2.1 什么是神经网络

人工神经网络（ANN）是一种模仿生物神经网络结构和功能的计算模型。当电信号通过树突进入细胞核时，逐渐聚集电荷，达到一定电位后，通过轴突输出信号。

#### 2.2 激活函数

激活函数为网络注入**非线性因素**，使神经网络可以拟合各种曲线。不使用激活函数，网络本质上只是线性模型。

##### 2.2.1 常见激活函数

**① Sigmoid**

将任意输入映射到 (0, 1) 区间，适合输出概率值。

- 优点：输出可解释为概率
- 缺点：输入值大致在 <-6 或 >6 时丢失信息，梯度消失问题

**② Tanh（双曲正切函数）**

将输入映射到 (-1, 1) 之间，图像以 0 为中心。

- 优点：以 0 为中心，收敛速度比 Sigmoid 快
- 缺点：输入大致在 <-3 或 >3 时梯度消失

**③ ReLU**

小于 0 的值映射为 0，大于 0 的值保持不变。

- 优点：运算简单，提高训练效率，缓解梯度消失
- 缺点：Dead ReLU 问题（神经元恒输出 0）

**④ GELU**

Gaussian Error Linear Unit，ReLU 的平滑变体。在 Transformer 模型（BERT、GPT）中取得巨大成功，已成为 NLP 领域的默认激活函数。

**⑤ SoftMax**

用于多分类输出层，将 logits 映射为 (0, 1) 的概率值，总和为 1。

##### 2.2.2 激活函数选择方法

| 层级 | 推荐选择 |
|------|----------|
| 隐藏层 | 优先选择 ReLU → 效果不好尝试 Leaky ReLU → 不用 Sigmoid/Tanh |
| 输出层（二分类） | Sigmoid |
| 输出层（多分类） | SoftMax |
| 输出层（回归） | 不使用激活函数 |

#### 2.3 神经网络搭建

##### 2.3.1 构建简单神经网络

PyTorch 中定义神经网络就是层堆叠过程，继承 `nn.Module`，实现两个方法：

```python
import torch
import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self, input_dim, output_dim):
        super(MyModel, self).__init__()
        self.linear1 = nn.Linear(input_dim, 16)  # 输入层 → 隐藏层
        self.relu = nn.ReLU()
        self.linear2 = nn.Linear(16, output_dim) # 隐藏层 → 输出层
    
    def forward(self, x):
        out = self.linear1(x)
        out = self.relu(out)
        out = self.linear2(out)
        return out
```

**模型参数计算：**
- 每层参数数量 = 权重参数 + 偏置参数 = `in_features × out_features + out_features`

##### 2.3.2 Transformer 模型

Transformer 整体结构是**编码器-解码器**架构：

| 组件 | 职责 | 擅长 |
|------|------|------|
| 编码器 | 将输入序列转换为富含上下文信息的特征 | 理解和分类 |
| 解码器 | 根据编码器输出自回归生成目标序列 | 生成内容 |

**编码器（AE 模型）结构：**
- N 个相同层堆叠（原论文 N=6）
- 每层包含两个子层：
  - **多头自注意力层**：每个词与其他所有词交互，捕捉远距离依赖
  - **前馈神经网络层**：对每个位置的表示进行独立变换
- 每个子层有残差连接 + 层归一化（LayerNorm）
- 输入处理：词嵌入 + 位置编码

**解码器（AR 模型）结构：**
- N 个相同层堆叠
- 每层包含三个子层：
  - **掩码多头自注意力层**：预测第 t 个位置时只能看到 t 之前的位置
  - **多头编码器-解码器注意力层**：连接编码器和解码器
  - **前馈神经网络层**
- 输出：通过线性层和 SoftMax 转换为下一个词的概率分布

> 💡 现阶段大部分模型分开使用编码器或解码器，也有结合使用的。BERT 使用编码器，GPT 使用解码器。

#### 2.3.3 自注意力机制详解

> ℹ️ 自注意力（Self-Attention）是 Transformer 的核心，也是大模型面试的高频深入题：**让序列中每个词都能"看到"其他所有词，并动态决定关注谁。**

##### 为什么需要注意力？

RNN/LSTM 逐词处理，长序列会出现**长距离依赖丢失**和**无法并行**。自注意力一次性计算所有词两两之间的关系，既解决长依赖，又能并行计算。

##### Q / K / V 的直觉

用"图书馆检索"类比：

| 向量 | 类比 | 含义 |
|------|------|------|
| **Q (Query)** | 你的检索词 | 当前词"我想找什么信息" |
| **K (Key)** | 每本书的书名/索引 | 每个词"我能提供什么" |
| **V (Value)** | 书里的实际内容 | 每个词"我真正承载的信息" |

```mermaid
flowchart LR
    X["输入向量 X"] --> Q["Q = X·Wq<br/>Query 我要找什么"]
    X --> K["K = X·Wk<br/>Key 我能提供什么"]
    X --> V["V = X·Wv<br/>Value 实际内容"]
    Q --> S["Q·Kᵀ<br/>两两相似度打分"]
    K --> S
    S --> SM["÷ √dₖ 后 softmax<br/>归一化为注意力权重"]
    SM --> O["权重 × V<br/>加权求和得输出"]
    V --> O
```

##### 计算流程（单头）

```
① 输入 X（n 个词，每个词 d 维）
② 分别乘三个权重矩阵得到 Q、K、V
③ 打分：Scores = Q · Kᵀ          → 形状 (n × n)，第 i 行表示"第 i 个词对每个词的关注度"
④ 缩放：Scores = Scores / √dₖ     → 防止维度大时点积过大导致 softmax 梯度消失
⑤ 归一化：Weights = softmax(Scores) → 每行权重和为 1
⑥ 输出：Output = Weights · V      → 每个词得到融合了全局信息的新表示
```

**公式：**

```
Attention(Q, K, V) = softmax( Q·Kᵀ / √dₖ ) · V
```

> ⚠️ **面试追问：为什么除以 √dₖ？**
> 维度 dₖ 越大，点积结果的方差越大，数值可能极大或极小，softmax 会变得"尖锐"（几乎 one-hot），导致梯度接近 0 难以训练。除以 √dₖ 把方差拉回 1 量级，稳定训练。

##### 多头注意力（Multi-Head Attention）

> 💡 用多组独立的 Q/K/V 并行做注意力，每组关注不同子空间的关系（如语法、指代、语义），最后拼接。

```mermaid
flowchart LR
    X["输入 X"] --> H1["头1：关注语法关系"]
    X --> H2["头2：关注指代关系"]
    X --> H3["头3：关注语义关系"]
    H1 --> C["拼接 Concat"]
    H2 --> C
    H3 --> C
    C --> W["线性变换 Wo"]
    W --> O["最终输出"]
```

##### 位置编码（Positional Encoding）

> ⚠️ 自注意力本身**不包含顺序信息**（把它当成"词袋"），所以必须显式注入位置。

| 方式 | 代表 | 说明 |
|------|------|------|
| 正弦/余弦位置编码 | 原始 Transformer | 用 sin/cos 函数生成固定位置向量，可与词嵌入相加 |
| 可学习位置嵌入 | BERT | 位置向量作为参数一起训练 |
| 相对位置 / RoPE | LLaMA、Qwen 等 | 旋转位置编码，关注相对距离，外推性更好（当前主流） |

```
位置编码注入：
最终输入 = 词嵌入(Token Embedding) + 位置编码(Positional Encoding)

  "猫"  [0.2, 0.5, ...]   (词嵌入，表示"猫"的语义)
+ 位置1 [0.0, 1.0, ...]   (位置编码，表示"这是第1个词")
= 输入向量 [...]          (同时携带语义 + 位置)
```

> 💡 **复杂度要点**：自注意力的计算与内存复杂度为 **O(n²)**（n 为序列长度），这是长文本处理成本高的根本原因，也是各种"稀疏注意力/线性注意力"优化的动机。

### 3. 模型训练

#### 3.1 损失函数

损失函数衡量模型参数的质量，比较网络输出和真实输出的差异。

**① 交叉熵损失（多分类）**

多分类任务使用 SoftMax 将 logits 转换为概率，交叉熵损失公式：

```python
import torch.nn as nn

loss_fn = nn.CrossEntropyLoss()
```

**② 二分类交叉熵**

二分类任务使用 Sigmoid 激活函数，损失函数使用 BCELoss：

```python
loss_fn = nn.BCELoss()
```

#### 3.2 优化器

##### 3.2.1 梯度下降算法

梯度的反方向是函数减少最快的方向。学习率 η 控制每次更新的步长：
- 学习率太小：训练太慢
- 学习率太大：可能跳过最优解

##### 3.2.2 反向传播（BP 算法）

利用反向传播对网络中所有权重计算损失函数的梯度，利用梯度值更新权值以最小化损失函数。

- **前向传播**：数据逐层向前传输到输出层
- **反向传播**：损失函数从后往前，依次求各参数的梯度

**常见问题：**
- **梯度爆炸**：梯度变得特别大，参数更新直接飞掉，损失变为 NaN
- **梯度消失**：梯度趋近于 0，参数几乎不更新，学不动

##### 3.2.3 梯度下降优化方法

| 优化器 | 特点 |
|--------|------|
| SGD | 随机梯度下降，PyTorch 最基础的优化器 |
| Momentum | 引入动量，加速收敛 |
| AdaGrad | 自适应学习率，累积历史梯度平方 |
| RMSprop | 解决 AdaGrad 学习率单调下降问题 |
| Adam | 结合 Momentum 和 RMSprop，使用移动加权平均的梯度和学习率 |

> 💡 **Adam 优化器**是最常用的优化器，通过指数加权平均法累计历史梯度值，越近的梯度值对当前参数更新的重要性越大。

#### 3.3 评估方法

分类任务常用评估指标：

| 指标 | 说明 | 公式 |
|------|------|------|
| 准确率（Accuracy） | 预测正确的样本数/总样本数 | 适用于类别分布平衡的情况 |
| 精确率（Precision） | 预测为正类中实际为正类的比例 | 关注预测的准确性 |
| 召回率（Recall） | 实际正类中被正确预测的比例 | 关注不要漏掉正类 |
| F1 值 | 精确率和召回率的调和平均 | 综合评价 |

#### 3.4 PyTorch 训练流程

```python
from torch.utils.data import Dataset, DataLoader
from torch import nn, optim
import torch

# 1. 数据处理
dataset = MyDataset()  # 自定义数据集
train_loader = DataLoader(dataset, batch_size=32, shuffle=True)

# 2. 模型构建
class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc = nn.Linear(10, 2)
    
    def forward(self, x):
        return self.fc(x)

model = MyModel()

# 3. 损失函数和优化器
loss_fn = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 4. 训练循环
num_epochs = 10
for epoch in range(num_epochs):
    for batch_idx, (data, target) in enumerate(train_loader):
        # 前向传播
        output = model(data)
        
        # 计算损失
        loss = loss_fn(output, target)
        
        # 梯度清零
        optimizer.zero_grad()
        
        # 反向传播
        loss.backward()
        
        # 更新参数
        optimizer.step()
    
    # 模型验证
    model.eval()
    with torch.no_grad():
        # 计算验证集上的损失和准确率
        pass
    
    model.train()

# 5. 保存模型
torch.save(model.state_dict(), 'model.pth')
```

**训练步骤总结：**

| 步骤 | 代码 | 说明 |
|------|------|------|
| 前向传播 | `output = model(input)` | 得到预测结果 |
| 计算损失 | `loss = loss_fn(output, target)` | 比较预测与真实标签 |
| 梯度清零 | `optimizer.zero_grad()` | 清除上一轮梯度，避免累积 |
| 反向传播 | `loss.backward()` | 自动计算梯度 |
| 更新参数 | `optimizer.step()` | 根据梯度更新权重 |
| 模型验证 | `with torch.no_grad():` | 不计算梯度，评估性能 |
| 保存模型 | `torch.save(model.state_dict(), path)` | 保存参数供后续使用 |

### 4. 模型拟合

| 状态 | 训练集表现 | 验证集表现 | 原因 | 解决方法 |
|------|-----------|-----------|------|----------|
| 欠拟合 | 差（高误差） | 差（高误差） | 模型太简单 | 增加模型复杂度，延长训练时间 |
| 正好拟合 | 良好（低误差） | 良好（低误差） | - | - |
| 过拟合 | 极好（极低误差） | 差（高误差） | 模型学习过度 | Dropout、正则化、增加数据量 |

#### 4.1 Dropout 正则化

在训练过程中，让神经元以概率 p 停止工作（激活置为 0），未被置为 0 的进行放大（放大比例 `1/(1-p)`）。

```python
class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(100, 50)
        self.dropout = nn.Dropout(p=0.5)  # 50% 概率失活
        self.fc2 = nn.Linear(50, 10)
    
    def forward(self, x):
        x = self.fc1(x)
        x = self.dropout(x)
        x = self.fc2(x)
        return x
```

#### 4.2 规范化（BatchNorm）

对每个 batch 的数据进行标准化，使数据分布稳定，加速模型收敛。

```python
self.bn = nn.BatchNorm1d(50)  # 一维 BatchNorm
```

### 5. 模型预测

使用训练好的模型对新数据进行预测，核心流程：

1. **数据预处理**：清洗和标准化原始数据
2. **Tokenization 与词嵌入**（NLP）：将文本转换为模型可理解的数值特征
3. **模型推理**：使用训练好的模型进行预测
4. **后处理**：将模型输出转换为可读结果

```python
# 加载模型
model = MyModel()
model.load_state_dict(torch.load('model.pth'))
model.eval()

# 预测
with torch.no_grad():
    output = model(new_data)
    predicted = torch.argmax(output, dim=1)
```

### 6. 总结

| 阶段 | 核心内容 |
|------|----------|
| 数据准备 | 特征/标签/样本、训练/验证/测试集划分、张量表示、文本预处理 |
| 模型选择 | 神经网络、激活函数（Sigmoid/Tanh/ReLU/GELU/SoftMax）、Transformer |
| 模型训练 | 损失函数（交叉熵）、优化器（SGD/Adam）、BP 算法、训练循环 |
| 模型拟合 | 欠拟合/过拟合、Dropout、BatchNorm |
| 模型预测 | 数据预处理→模型推理→后处理 |

---

## 第8章 案例：手机价格区间预测

### 1. 案例介绍

Jones 创办了一家二手手机公司，他收集了多家公司的手机销售数据，根据各项性能指标预测手机的价格区间（共 4 个价格区间）。

**主要特征：**

| 特征 | 说明 |
|------|------|
| battery_power | 电池一次可储存的总能量（毫安时） |
| blue | 是否有蓝牙 |
| clock_speed | 微处理器执行指令的速度 |
| dual_sim | 是否支持双 SIM 卡 |
| fc | 前置摄像头像素 |
| int_memory | 内部存储容量 |
| m_dep | 手机厚度 |
| mobile_wt | 手机重量 |
| n_cores | 处理器核心数 |
| pc | 主摄像头像素 |
| px_height / px_width | 屏幕分辨率 |
| ram | 运行内存 |
| sc_h / sc_w | 屏幕高度/宽度 |
| talk_time | 通话时间 |

**目标值：** `price_range`（0/1/2/3，共 4 个价格区间）

### 2. 构建数据集

数据共 2000 条，其中 1600 条作为训练集，400 条作为测试集。

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
import torch
from torch.utils.data import TensorDataset, DataLoader

def create_dataset():
    # 使用 pandas 读取数据
    data = pd.read_csv('mobile_price.csv')
    
    # 提取特征和标签
    x = data.iloc[:, :-1].values  # 特征
    y = data.iloc[:, -1].values   # 标签
    
    # 划分训练集和测试集
    x_train, x_test, y_train, y_test = train_test_split(
        x, y, test_size=0.2, random_state=42
    )
    
    # 转换为 PyTorch 张量
    train_features = torch.from_numpy(x_train).float()
    train_labels = torch.from_numpy(y_train).long()
    test_features = torch.from_numpy(x_test).float()
    test_labels = torch.from_numpy(y_test).long()
    
    # 构建 TensorDataset
    train_dataset = TensorDataset(train_features, train_labels)
    test_dataset = TensorDataset(test_features, test_labels)
    
    # 构建 DataLoader
    train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
    test_loader = DataLoader(test_dataset, batch_size=32, shuffle=False)
    
    return train_loader, test_loader
```

> **关键函数说明：**
> - `train_test_split`：sklearn 数据集划分工具，拆分训练集和测试集
> - `TensorDataset`：PyTorch 将多个张量打包成数据集对象
> - `torch.from_numpy()`：将 NumPy 数组转换为 PyTorch Tensor
> - `np.unique(y)`：获取标签中所有不重复的类别

### 3. 构建网络模型

构建全连接神经网络，由三个线性层组成，使用 ReLU 激活函数。

```python
import torch
import torch.nn as nn

class PhonePriceModel(nn.Module):
    def __init__(self, input_dim, output_dim):
        super(PhonePriceModel, self).__init__()
        self.linear1 = nn.Linear(input_dim, 128)   # 第一层
        self.relu1 = nn.ReLU()
        self.linear2 = nn.Linear(128, 64)          # 第二层
        self.relu2 = nn.ReLU()
        self.linear3 = nn.Linear(64, output_dim)  # 输出层
        self.softmax = nn.Softmax(dim=1)           # 多分类输出
    
    def forward(self, x):
        out = self.linear1(x)
        out = self.relu1(out)
        out = self.linear2(out)
        out = self.relu2(out)
        out = self.linear3(out)
        return out
```

### 4. 模型训练

```python
import torch.optim as optim

def train(train_loader, input_dim, class_num):
    # 固定随机种子
    torch.manual_seed(0)
    
    # 初始化模型
    model = PhonePriceModel(input_dim, class_num)
    
    # 损失函数：多分类交叉熵
    criterion = nn.CrossEntropyLoss()
    
    # 优化器：SGD
    optimizer = optim.SGD(model.parameters(), lr=0.001, momentum=0.9)
    
    # 训练
    num_epochs = 100
    for epoch in range(num_epochs):
        model.train()
        total_loss = 0
        correct = 0
        total = 0
        
        for batch_idx, (data, target) in enumerate(train_loader):
            # 前向传播
            output = model(data)
            
            # 计算损失
            loss = criterion(output, target)
            
            # 梯度清零
            optimizer.zero_grad()
            
            # 反向传播
            loss.backward()
            
            # 更新参数
            optimizer.step()
            
            # 统计
            total_loss += loss.item()
            pred = torch.argmax(output, dim=1)
            correct += (pred == target).sum().item()
            total += len(target)
        
        # 每 10 轮打印一次
        if (epoch + 1) % 10 == 0:
            print(f'Epoch [{epoch+1}/{num_epochs}], '
                  f'Loss: {total_loss/len(train_loader):.4f}, '
                  f'Accuracy: {correct/total:.4f}')
    
    # 保存模型
    torch.save(model.state_dict(), 'phone_price_model.pth')
    print('模型保存成功')
```

### 5. 模型验证

```python
def valid(valid_loader, input_dim, class_num):
    # 加载模型和训练好的网络参数
    model = PhonePriceModel(input_dim, class_num)
    model.load_state_dict(torch.load('phone_price_model.pth'))
    model.eval()
    
    correct = 0
    total = 0
    
    with torch.no_grad():
        for data, target in valid_loader:
            output = model(data)
            pred = torch.argmax(output, dim=1)
            correct += (pred == target).sum().item()
            total += len(target)
    
    print(f'验证集准确率: {correct/total:.4f}')
```

### 6. 模型预测

```python
def test(test_dataset, input_dim, class_num):
    # 加载模型和训练好的网络参数
    model = PhonePriceModel(input_dim, class_num)
    model.load_state_dict(torch.load('phone_price_model.pth'))
    model.eval()
    
    with torch.no_grad():
        for data, target in test_dataset:
            output = model(data)
            predicted = torch.argmax(output, dim=1)
            print(f'预测结果: {predicted}')
```

### 7. 完整流程

```python
if __name__ == '__main__':
    # 1. 构建数据集
    train_loader, test_loader = create_dataset()
    
    # 获取特征维度和类别数
    input_dim = 20  # 特征数量
    class_num = 4   # 价格区间数
    
    # 2. 训练模型
    train(train_loader, input_dim, class_num)
    
    # 3. 验证模型
    valid(test_loader, input_dim, class_num)
    
    # 4. 预测新数据
    # test(test_dataset, input_dim, class_num)
```

### 8. 总结

本案例完整实践了模型训练的全流程：

| 步骤 | 技术栈 | 说明 |
|------|--------|------|
| 数据准备 | Pandas + sklearn | 读取 CSV，2000 条样本，划分 80/20 训练验证集 |
| 数据加载 | PyTorch TensorDataset + DataLoader | 构建批量数据加载器 |
| 模型构建 | PyTorch nn.Module | 三层全连接网络 + ReLU 激活函数 |
| 模型训练 | CrossEntropyLoss + SGD | 多分类交叉熵损失 + 随机梯度下降 |
| 模型验证 | torch.no_grad() | 在验证集上评估准确率 |
| 模型预测 | torch.argmax() | 对新数据进行价格区间预测 |

> 💡 本案例对应的简历技能描述：
> - 编程语言与框架：Python、PyTorch、scikit-learn、Pandas、NumPy
> - 模型开发：自定义神经网络构建、训练与评估，熟练处理分类/回归任务
> - 优化与调参：反向传播、Adam/SGD 优化、学习率调度、Dropout 及 Batch Normalization 防过拟合
> - 实战项目：手机价格预测（自定义 PyTorch 模型，已封装为预测工具）

---

## 第9章 LLM Agent 开发实战

> 当今 AI 工程师（Agent 岗位）的核心技能已从模型微调延伸到基于大模型的应用开发。Agent 是以 LLM 为大脑，结合工具调用、记忆和规划能力，自主完成复杂任务的智能体。

### 1. LLM 应用开发概览

#### 1.1 技术栈全景

```
┌─────────────────────────────────────────────┐
│              应用层 (Application)             │
│   Chat UI · Plugin · Copilot · Workflow     │
├─────────────────────────────────────────────┤
│            Agent 框架层 (Framework)           │
│   LangChain · LangGraph · LlamaIndex        │
│   AutoGen · CrewAI · Dify · Coze            │
├─────────────────────────────────────────────┤
│            能力层 (Capabilities)              │
│   RAG · Function Calling · Memory · Plan    │
├─────────────────────────────────────────────┤
│            模型层 (Model)                     │
│   GPT-4 · Claude · Llama · Qwen · DeepSeek  │
├─────────────────────────────────────────────┤
│            基础设施层 (Infra)                   │
│   GPU · vLLM · TensorRT-LLM · Ollama        │
└─────────────────────────────────────────────┘
```

#### 1.2 核心概念

| 概念 | 说明 |
|------|------|
| **LLM（大语言模型）** | Agent 的大脑，负责理解、推理和生成 |
| **Prompt Engineering** | 设计提示词引导 LLM 输出 |
| **RAG（检索增强生成）** | 外挂知识库，让模型获取最新/私有信息 |
| **Function Calling** | 让 LLM 调用外部 API/函数 |
| **Agent** | LLM + 工具 + 记忆 + 规划的自主智能体 |
| **Multi-Agent** | 多个 Agent 协作完成复杂任务 |

### 2. LangChain 框架

> LangChain 是构建 LLM 应用最流行的开源框架，提供模型抽象、提示模板、链式调用、记忆、工具等完整能力。

#### 2.1 核心组件

| 组件 | 作用 |
|------|------|
| **Models** | 统一接口对接各类 LLM（OpenAI, Claude, 本地模型） |
| **Prompts** | 提示词模板管理 |
| **Memory** | 对话记忆管理 |
| **Chains** | 将多个步骤串联成流水线 |
| **Tools / Agents** | 工具调用和智能体 |
| **Retrievers** | 文档检索（RAG 核心） |

#### 2.2 基础使用

```python
# 安装
# pip install langchain langchain-openai

from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 1. 初始化模型
llm = ChatOpenAI(model="gpt-4", temperature=0)

# 2. 创建提示模板
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个Python编程助手，请用中文回答。"),
    ("human", "{question}")
])

# 3. 创建输出解析器
parser = StrOutputParser()

# 4. 用 LCEL 组合链
chain = prompt | llm | parser

# 5. 调用
response = chain.invoke({"question": "什么是装饰器？"})
print(response)
```

#### 2.3 对话记忆

```python
from langchain_openai import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain

llm = ChatOpenAI(model="gpt-4", temperature=0)
memory = ConversationBufferMemory()

conversation = ConversationChain(llm=llm, memory=memory, verbose=True)

conversation.predict(input="我叫小明")
conversation.predict(input="我叫什么名字？")
# 模型能记住上文，回答"你叫小明"
```

#### 2.4 RAG 检索增强生成

> RAG 是让 LLM 获取私有知识/最新信息的关键技术，分两步：**检索相关文档 → 喂给 LLM 生成回答**。

```python
# pip install langchain langchain-openai langchain-community
# pip install chromadb  # 向量数据库

from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 1. 加载文档
loader = TextLoader("company_policy.txt")
docs = loader.load()

# 2. 文档分割
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(docs)

# 3. 向量化并存入向量数据库
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(chunks, embeddings)

# 4. 构建检索器
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# 5. 构建 RAG 链
llm = ChatOpenAI(model="gpt-4", temperature=0)

prompt = ChatPromptTemplate.from_template(
    "基于以下上下文回答用户问题。如果上下文中没有相关信息，请说不知道。\n\n"
    "上下文：{context}\n\n问题：{question}"
)

def format_docs(docs):
    return "\n\n".join(d.page_content for d in docs)

rag_chain = (
    {"context": retriever | format_docs, "question": lambda x: x}
    | prompt | llm | StrOutputParser()
)

# 6. 提问
answer = rag_chain.invoke("公司的团建预算标准是多少？")
print(answer)
```

**RAG 流程图：**

```
用户提问 → 向量检索 → 取出 Top-K 相关文档 → 拼入 Prompt → LLM 生成回答
```

#### 2.5 工具调用（Function Calling）

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

# 定义工具
@tool
def get_weather(city: str) -> str:
    """获取指定城市的天气信息"""
    weather_map = {"北京": "晴 25度", "上海": "多云 28度"}
    return weather_map.get(city, "暂无天气数据")

@tool
def calculate(expression: str) -> str:
    """计算数学表达式"""
    try:
        return str(eval(expression))
    except:
        return "计算失败"

# 创建带工具的 Agent
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI(model="gpt-4", temperature=0)
tools = [get_weather, calculate]

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个助手，可以使用工具帮助用户。"),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

agent = create_tool_calling_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# 测试
result = agent_executor.invoke({"input": "北京天气怎么样？25+30等于多少？"})
print(result["output"])
```

#### 2.6 RAG 进阶（工业级 RAG 的关键优化）

> ℹ️ 基础 RAG（切块→向量检索→拼 Prompt）在真实场景命中率往往不够。工业级 RAG 会在"检索质量"和"生成质量"上做多层优化。

```mermaid
flowchart LR
    Q["用户查询"] --> RW["查询改写<br/>Query Rewriting"]
    RW --> V["向量检索（语义）"]
    RW --> B["BM25 关键词检索"]
    V --> M["合并候选集"]
    B --> M
    M --> RR["Rerank 重排序<br/>Cross-Encoder 精排"]
    RR --> TK["Top-K 高质量片段"]
    TK --> P["拼入 Prompt"]
    P --> LLM["LLM 生成回答"]
```

**① 文档分块（Chunking）策略**

| 策略 | 说明 | 适用 |
|------|------|------|
| 固定长度 + 重叠 | 按 token 数切，块间保留 overlap | 通用兜底 |
| 递归切分 | 按分隔符层级（段落→句子）切 | 长文本（`RecursiveCharacterTextSplitter`） |
| 按文档结构切 | 按标题/章节/表格切 | 结构化文档、手册 |
| 语义切分 | 按语义相似度断点切 | 高质量要求场景 |

> 💡 **关键经验**：`chunk_size` 太小丢上下文，太大稀释语义；`chunk_overlap`（如 50）保证跨块句子不被截断。典型值：`chunk_size=500, overlap=50`。

**② 检索优化：混合检索 + Rerank**

```python
# 向量检索擅长"语义相近"，关键词检索(BM25)擅长"精确匹配专有名词"
# 混合检索 = 两路召回合并，再用 Rerank 精排

# 示例：Rerank 使用 Cross-Encoder 对候选做精细打分
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CrossEncoderReranker
from langchain_community.cross_encoders import HuggingFaceCrossEncoder

model = HuggingFaceCrossEncoder(model_name='BAAI/bge-reranker-base')
compressor = CrossEncoderReranker(model=model, top_n=3)

retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=vectorstore.as_retriever(search_kwargs={'k': 10})
)
```

| 优化手段 | 解决的问题 |
|----------|-----------|
| 查询改写 / Multi-Query | 用户口语化、表述不清导致召回差 |
| HyDE | 用"假想答案"去检索，提升召回 |
| 混合检索 | 专有名词、编号类精确匹配 |
| Rerank | 向量粗排不准，需精排重排 |
| 元数据过滤 | 按时间/部门/权限缩小范围 |

**③ RAG 效果评估**

| 指标 | 含义 |
|------|------|
| Faithfulness | 回答是否忠于检索到的上下文（防幻觉） |
| Answer Relevancy | 回答与问题的相关度 |
| Context Precision / Recall | 检索到的片段是否精准/齐全 |

#### 2.7 Agent 记忆机制

> ℹ️ 没有记忆的 Agent 每次都"失忆"。记忆让 Agent 能记住对话历史、用户偏好和长期知识。

```mermaid
flowchart TD
    U["用户消息"] --> STM["短期记忆<br/>当前会话的消息列表"]
    U --> LTM["长期记忆<br/>向量库检索相关历史"]
    STM --> C["组装进 Prompt"]
    LTM --> C
    C --> LLM["LLM 生成回答"]
    LLM --> W["写入记忆<br/>摘要压缩 / 向量化持久化"]
    W --> LTM
```

| 记忆类型 | 存储形式 | 特点 | 实现 |
|----------|----------|------|------|
| **短期记忆** | 消息列表（内存） | 保留当前对话上下文，受 token 限制 | `ConversationBufferMemory` |
| **窗口记忆** | 最近 K 轮 | 固定长度，防止超长 | `ConversationBufferWindowMemory(k=5)` |
| **摘要记忆** | 历史摘要 | 用 LLM 把长历史压缩成摘要 | `ConversationSummaryMemory` |
| **长期记忆** | 向量数据库 | 跨会话持久化，语义检索召回 | 向量库 + Embedding |

```python
# 长期记忆：把历史对话写入向量库，需要时检索召回
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

memory_store = Chroma(embedding_function=OpenAIEmbeddings())

def remember(text: str):
    """写入长期记忆"""
    memory_store.add_texts([text])

def recall(query: str, k: int = 3) -> str:
    """按语义召回相关记忆"""
    docs = memory_store.similarity_search(query, k=k)
    return '\n'.join(d.page_content for d in docs)

remember('用户是张三，偏好中文回答，关注 Python 和 AI 方向')
context = recall('这个用户是谁？')
print(context)   # 用户是张三，偏好中文回答...
```

```python
# LangGraph 中用 checkpointer 实现持久化记忆（跨会话保存状态）
from langgraph.checkpoint.memory import MemorySaver

app = graph.compile(checkpointer=MemorySaver())
config = {'configurable': {'thread_id': 'user-123'}}   # 同一 thread_id 恢复历史
app.invoke({'messages': [('user', '我叫小明')]}, config)
app.invoke({'messages': [('user', '我叫什么？')]}, config)   # 能记住"小明"
```

> 💡 **生产建议**：短期记忆用窗口 + 摘要控制 token 成本；长期记忆用向量库做语义检索，并设置"记忆重要度/时效"过滤，避免污染上下文。

### 3. LangGraph 状态图

> LangGraph 是 LangChain 团队推出的 Agent 编排框架，支持循环、条件分支、状态管理，适合构建复杂多步骤 Agent。

#### 3.1 核心概念

| 概念 | 说明 |
|------|------|
| **State（状态）** | 在图中流转的数据结构（TypedDict） |
| **Node（节点）** | 执行具体逻辑的函数 |
| **Edge（边）** | 节点间的连接，可以是固定或条件跳转 |
| **Conditional Edge** | 根据状态决定下一步走哪个节点 |

#### 3.2 基础示例

```python
# pip install langgraph
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langchain_openai import ChatOpenAI

# 1. 定义状态
class AgentState(TypedDict):
    messages: Annotated[list, add_messages]

# 2. 定义节点
llm = ChatOpenAI(model="gpt-4", temperature=0)

def chatbot(state: AgentState):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

# 3. 构建图
graph = StateGraph(AgentState)
graph.add_node("chatbot", chatbot)
graph.set_entry_point("chatbot")
graph.set_finish_point("chatbot")

# 4. 编译并运行
app = graph.compile()
result = app.invoke({"messages": [("user", "你好")]})
```

#### 3.3 带工具的 Agent 图

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

# 定义状态
class State(TypedDict):
    messages: Annotated[list, add_messages]

# 定义工具
@tool
def search_web(query: str) -> str:
    """搜索网络获取信息"""
    return f"搜索结果：关于'{query}'的信息..."

# 绑定工具
llm = ChatOpenAI(model="gpt-4", temperature=0)
llm_with_tools = llm.bind_tools([search_web])

def assistant_node(state: State):
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

def tool_node(state: State):
    """执行工具调用"""
    last_msg = state["messages"][-1]
    results = []
    for tool_call in last_msg.tool_calls:
        if tool_call["name"] == "search_web":
            result = search_web.invoke(tool_call["args"])
            results.append({
                "role": "tool",
                "content": result,
                "tool_call_id": tool_call["id"]
            })
    return {"messages": results}

def should_use_tools(state: State) -> str:
    """条件边：判断是否需要调用工具"""
    last_msg = state["messages"][-1]
    if hasattr(last_msg, "tool_calls") and last_msg.tool_calls:
        return "tools"
    return END

# 构建图
graph = StateGraph(State)
graph.add_node("assistant", assistant_node)
graph.add_node("tools", tool_node)

graph.set_entry_point("assistant")
graph.add_conditional_edges("assistant", should_use_tools, {
    "tools": "tools",
    END: END
})
graph.add_edge("tools", "assistant")  # 工具执行完回到 assistant

app = graph.compile()

# 运行
result = app.invoke({
    "messages": [("user", "帮我搜索最新的Python版本信息")]
})
```

**Agent 工作流程：**

```
用户输入 → Assistant 判断 → 需要工具？ ──是──→ 调用工具
                ↑                                    │
                └──────────── 工具结果返回 ←─────────┘
                │
               否
                ↓
              生成回答 → 结束
```

### 4. Multi-Agent 多智能体协作

#### 4.1 常见框架对比

| 框架 | 特点 | 适用场景 |
|------|------|----------|
| **LangGraph** | 状态图驱动，精确控制流程 | 复杂工作流、生产级应用 |
| **CrewAI** | 角色分工，简洁易用 | 快速搭建多角色协作 |
| **AutoGen** | 微软出品，对话式协作 | 研究探索、代码生成 |
| **MetaGPT** | 模拟软件公司流程 | 软件开发自动化 |

#### 4.2 CrewAI 示例

```python
# pip install crewai
from crewai import Agent, Task, Crew, Process

# 定义 Agent
researcher = Agent(
    role="研究员",
    goal="收集和分析Python最新技术趋势",
    backstory="你是一位资深的AI技术研究员",
    llm="gpt-4",
    verbose=True
)

writer = Agent(
    role="技术作者",
    goal="将研究成果整理成易读的技术文章",
    backstory="你是一位擅长技术写作的作家",
    llm="gpt-4",
    verbose=True
)

# 定义任务
research_task = Task(
    description="研究2026年Python生态系统的最新发展",
    agent=researcher,
    expected_output="一份包含5个关键趋势的研究报告"
)

write_task = Task(
    description="基于研究报告写一篇2000字的技术文章",
    agent=writer,
    expected_output="一篇完整的技术文章",
    context=[research_task]  # 依赖研究任务的结果
)

# 组建团队并执行
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential
)

result = crew.kickoff()
print(result)
```

### 5. LLM 应用的关键技术

#### 5.1 提示工程进阶

| 技巧 | 说明 | 示例 |
|------|------|------|
| **Few-Shot** | 在 prompt 中给出示例 | "输入→输出\n输入→输出\n输入→?" |
| **Chain-of-Thought** | 引导模型逐步推理 | "让我们一步一步思考..." |
| **ReAct** | Reason + Act 交替 | Thought→Action→Observation→Thought |
| **Self-Consistency** | 多次采样取多数 | 生成多个回答投票 |
| **Structured Output** | 强制 JSON 格式输出 | 使用 Pydantic / JSON Mode |

#### 5.2 结构化输出

```python
from pydantic import BaseModel
from langchain_openai import ChatOpenAI

class ProductInfo(BaseModel):
    brand: str
    model: str
    price: float
    color: str

llm = ChatOpenAI(model="gpt-4", temperature=0)
structured_llm = llm.with_structured_output(ProductInfo)

result = structured_llm.invoke("Apple iPhone 15 Pro Max 国行原装 1TB 蓝色，售价9999元")
print(result)
# ProductInfo(brand='Apple', model='iPhone 15 Pro Max', price=9999.0, color='蓝色')
```

#### 5.3 向量数据库对比

| 数据库 | 特点 | 适用场景 |
|--------|------|----------|
| **Chroma** | 轻量易用，纯Python | 原型开发、小规模数据 |
| **FAISS** | Meta 开源，高性能 | 大规模向量检索 |
| **Milvus** | 分布式，企业级 | 生产环境、亿级向量 |
| **Qdrant** | Rust 实现，高性能 | 高并发检索 |
| **Pinecone** | 云托管，免运维 | 快速上线、不想管基础设施 |
| **Weaviate** | 支持混合检索 | 需要关键词+向量混合搜索 |

#### 5.4 模型部署与推理优化

| 技术 | 说明 |
|------|------|
| **vLLM** | 高吞吐推理引擎，PagedAttention |
| **TensorRT-LLM** | NVIDIA 官方优化，极致性能 |
| **Ollama** | 本地一键运行大模型 |
| **量化** | INT8/INT4 量化，降低显存和延迟 |
| **模型路由** | 简单任务用小模型，复杂任务用大模型 |

#### 5.5 MCP（Model Context Protocol）

> ℹ️ MCP 是 Anthropic 于 2024 年底推出的开放协议，用于**标准化 LLM 应用与外部工具/数据源的连接**，被称为"AI 应用的 USB-C 接口"。它让同一套工具能被不同 AI 客户端复用，无需为每个应用重写集成。

```mermaid
flowchart LR
    subgraph Host["Host 宿主应用（Claude Desktop / IDE / 自研客户端）"]
        LLM["LLM + Agent 逻辑"]
        C["MCP Client"]
        LLM -.调用.-> C
    end
    C <-->|"标准化协议<br/>JSON-RPC"| S1["MCP Server A<br/>数据库工具"]
    C <-->|"标准化协议"| S2["MCP Server B<br/>文件系统资源"]
    C <-->|"标准化协议"| S3["MCP Server C<br/>第三方 API"]
```

**MCP Server 能提供的三类能力：**

| 原语 | 说明 | 类比 |
|------|------|------|
| **Tools** | 可被模型调用的函数（有副作用） | 让 AI"做事"（查库、发消息） |
| **Resources** | 只读的数据/内容（文件、记录） | 让 AI"读取"上下文 |
| **Prompts** | 预置的提示模板 | 让用户快速调起标准流程 |

**与 Function Calling 的区别：**

| 维度 | Function Calling | MCP |
|------|------------------|-----|
| 本质 | 模型能力（输出结构化调用） | 连接标准（工具与应用的接口协议） |
| 复用性 | 每个应用各自实现 | 一次开发，多个客户端可用 |
| 生态 | 绑定具体模型厂商 | 开放、跨厂商 |

**用 Python 编写一个 MCP Server（FastMCP）：**

```python
# pip install mcp
from mcp.server.fastmcp import FastMCP

mcp = FastMCP('demo-server')

@mcp.tool()
def get_weather(city: str) -> str:
    """获取指定城市的天气"""
    weather = {'北京': '晴 25度', '上海': '多云 28度'}
    return weather.get(city, '暂无数据')

@mcp.resource('file://docs/readme')
def read_readme() -> str:
    """暴露一份只读文档资源"""
    return '这是项目的说明文档内容……'

if __name__ == '__main__':
    mcp.run()   # 默认 stdio 传输；也可用 SSE / Streamable HTTP
```

> 💡 **面试加分点**：MCP 解决的是"工具接入碎片化"问题——以前每个 AI 应用都要自己对接 Slack、GitHub、数据库；有了 MCP，工具方只需实现一次 Server，所有支持 MCP 的客户端都能即插即用。传输层常用 **stdio（本地）** 与 **SSE / Streamable HTTP（远程）**。

### 6. Agent 开发实战模式

#### 6.1 ReAct 模式

> ReAct = Reasoning + Acting，让 Agent 边思考边行动。

```
Thought: 我需要查询北京天气
Action: get_weather("北京")
Observation: 晴 25度
Thought: 现在我可以回答用户了
Answer: 北京今天天气晴朗，气温25度
```

```python
from langchain.agents import create_react_agent, AgentExecutor
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langchain import hub

@tool
def get_weather(city: str) -> str:
    """获取城市天气"""
    return f"{city}: 晴 25度"

@tool
def get_news(topic: str) -> str:
    """获取新闻"""
    return f"关于{topic}的最新新闻..."

llm = ChatOpenAI(model="gpt-4", temperature=0)
tools = [get_weather, get_news]

# 拉取标准 ReAct 提示词
prompt = hub.pull("hwchase17/react")

agent = create_react_agent(llm, tools, prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

result = executor.invoke({"input": "北京天气怎么样？再查一下AI新闻"})
```

#### 6.2 Plan-and-Execute 模式

> 先规划再执行，适合复杂多步骤任务。

```
用户请求 → Planner 分解任务 → 步骤1执行 → 步骤2执行 → ... → 汇总
```

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4", temperature=0)

class PlanState(TypedDict):
    input: str
    plan: list
    results: list
    step: int

def planner(state: PlanState):
    """将任务分解为步骤"""
    prompt = f"请将以下任务分解为具体步骤：\n任务：{state['input']}\n返回步骤列表。"
    response = llm.invoke(prompt)
    steps = response.content.split('\n')
    return {"plan": steps, "step": 0}

def executor(state: PlanState):
    """执行当前步骤"""
    step_idx = state["step"]
    step = state["plan"][step_idx]
    response = llm.invoke(f"执行步骤：{step}")
    results = state["results"] + [response.content]
    return {"results": results, "step": step_idx + 1}

def should_continue(state: PlanState):
    if state["step"] < len(state["plan"]):
        return "executor"
    return END

graph = StateGraph(PlanState)
graph.add_node("planner", planner)
graph.add_node("executor", executor)
graph.set_entry_point("planner")
graph.add_edge("planner", "executor")
graph.add_conditional_edges("executor", should_continue)
app = graph.compile()
```

### 7. 端到端实战：智能客服 Agent（RAG + 工具 + 记忆）

> 🎯 综合运用本章全部技术，构建一个可运行的智能客服 Agent：能检索企业知识库（RAG）、调用业务系统（工具）、记住用户历史（记忆），并通过 FastAPI + SSE 流式输出。

#### 7.1 整体架构

```mermaid
flowchart LR
    U["用户（前端/APP）"] -->|"HTTP SSE"| API["FastAPI 服务层<br/>/chat 流式接口"]
    API --> AG["Agent 编排层<br/>LangGraph（工具循环）"]
    AG --> LLM["LLM（大脑）"]
    AG --> RAG["RAG 检索器<br/>企业知识库向量库"]
    AG --> TOOLS["业务工具<br/>订单/物流/工单"]
    AG --> MEM["记忆<br/>checkpointer + 向量长期记忆"]
```

#### 7.2 项目结构

```
customer_service_agent/
├── app/
│   ├── main.py         # FastAPI 入口 + SSE 流式接口
│   ├── agent.py        # LangGraph Agent 编排
│   ├── rag.py          # 知识库加载与检索
│   ├── tools.py        # 业务工具定义
│   └── memory.py       # 长期记忆（向量库）
├── data/
│   └── knowledge.txt   # 企业知识库（FAQ、政策）
├── requirements.txt
└── .env                # OPENAI_API_KEY 等
```

#### 7.3 知识库检索（rag.py）

```python
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

def build_retriever():
    docs = TextLoader('data/knowledge.txt', encoding='utf-8').load()
    splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = splitter.split_documents(docs)
    vectorstore = Chroma.from_documents(chunks, OpenAIEmbeddings())
    return vectorstore.as_retriever(search_kwargs={'k': 3})
```

#### 7.4 业务工具（tools.py）

```python
from langchain_core.tools import tool

@tool
def query_order(order_id: str) -> str:
    """根据订单号查询订单状态"""
    mock_orders = {'A1001': '已发货，预计明天送达', 'A1002': '待付款'}
    return mock_orders.get(order_id, '未找到该订单')

@tool
def create_ticket(issue: str) -> str:
    """为用户创建一个售后工单"""
    return f'工单已创建，问题描述：{issue}，客服将在 24 小时内处理'

@tool
def search_knowledge(query: str) -> str:
    """从企业知识库检索相关内容（退换货政策、常见问题等）"""
    from app.rag import build_retriever
    docs = build_retriever().invoke(query)
    return '\n'.join(d.page_content for d in docs)
```

#### 7.5 Agent 编排（agent.py）

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode
from langgraph.checkpoint.memory import MemorySaver
from langchain_openai import ChatOpenAI
from app.tools import query_order, create_ticket, search_knowledge

class State(TypedDict):
    messages: Annotated[list, add_messages]

tools = [query_order, create_ticket, search_knowledge]
llm = ChatOpenAI(model='gpt-4', temperature=0).bind_tools(tools)

SYSTEM_PROMPT = (
    '你是专业、礼貌的电商客服。优先用知识库(search_knowledge)回答政策类问题；'
    '涉及具体订单时调用 query_order；无法解决时用 create_ticket 建工单。'
)

def assistant(state: State):
    messages = [('system', SYSTEM_PROMPT)] + state['messages']
    return {'messages': [llm.invoke(messages)]}

def route(state: State):
    last = state['messages'][-1]
    return 'tools' if getattr(last, 'tool_calls', None) else END

builder = StateGraph(State)
builder.add_node('assistant', assistant)
builder.add_node('tools', ToolNode(tools))
builder.set_entry_point('assistant')
builder.add_conditional_edges('assistant', route, {'tools': 'tools', END: END})
builder.add_edge('tools', 'assistant')      # 工具执行后回到助手，形成循环

agent = builder.compile(checkpointer=MemorySaver())   # 带记忆
```

#### 7.6 流式接口（main.py）

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from app.agent import agent

app = FastAPI()

async def stream_reply(message: str, thread_id: str):
    config = {'configurable': {'thread_id': thread_id}}
    async for event in agent.astream(
        {'messages': [('user', message)]}, config, stream_mode='messages'
    ):
        chunk, _ = event
        if chunk.content:
            yield f'data: {chunk.content}\n\n'    # SSE 逐段推送

@app.get('/chat')
async def chat(message: str, thread_id: str = 'default'):
    return StreamingResponse(stream_reply(message, thread_id),
                             media_type='text/event-stream')
```

```bash
# 运行
pip install fastapi uvicorn langchain langchain-openai langgraph chromadb
uvicorn app.main:app --reload
# 浏览器访问：http://127.0.0.1:8000/chat?message=我的订单A1001到哪了
```

#### 7.7 关键设计要点

| 环节 | 技术选择 | 原因 |
|------|----------|------|
| 政策类问答 | RAG（search_knowledge） | 知识可更新，避免幻觉 |
| 订单/物流查询 | Function Calling 工具 | 需要实时数据与业务副作用 |
| 多轮上下文 | checkpointer（thread_id） | 低成本保留会话记忆 |
| 用户长期画像 | 向量长期记忆 | 跨会话个性化 |
| 用户体验 | FastAPI + SSE | 首字快、逐字渲染 |

> 💡 **本项目简历描述模板**：
> - 基于 LangGraph 构建智能客服 Agent，融合 RAG 检索、Function Calling 工具调用与多轮记忆，实现"政策问答 + 订单查询 + 自动建单"闭环
> - 通过 FastAPI + SSE 实现流式输出，首字响应显著提升
> - 引入混合检索与 Rerank 优化召回，用 Faithfulness 指标评估并抑制幻觉

### 8. Agent 岗位核心技能矩阵

#### 8.1 技能树

```
AI Agent 工程师
├── 基础能力
│   ├── Python 编程
│   ├── 深度学习基础（PyTorch）
│   └── Transformer / LLM 原理
├── 模型层
│   ├── 微调技术（LoRA, QLoRA, SFT, DPO）
│   ├── 模型评估与选择
│   └── 推理优化（vLLM, 量化）
├── 应用层
│   ├── Prompt Engineering
│   ├── RAG 系统（向量数据库 + 检索）
│   ├── Function Calling / Tool Use
│   └── 结构化输出
├── Agent 框架
│   ├── LangChain / LangGraph
│   ├── CrewAI / AutoGen
│   └── Dify / Coze（低代码平台）
├── 工程能力
│   ├── API 设计（FastAPI）
│   ├── 数据库（SQL + 向量库）
│   ├── 流式输出（SSE / WebSocket）
│   └── 监控与评估
└── 进阶方向
    ├── Multi-Agent 系统
    ├── Agent 评估框架
    └── AGI 探索
```

#### 8.2 推荐学习路线

| 阶段 | 内容 | 时间 |
|------|------|------|
| 入门 | Python + 深度学习基础 + Transformer | 已掌握 |
| 进阶 | LLM 原理 + 微调技术 + Prompt Engineering | 2-4周 |
| 实战 | LangChain + RAG + Function Calling | 2-3周 |
| 高阶 | LangGraph + Multi-Agent + 生产部署 | 2-3周 |
| 精通 | Agent 评估 + 性能优化 + 复杂系统设计 | 持续 |

### 9. LLM 应用常用工具速查

```bash
# === 基础环境 ===
pip install torch torchvision          # PyTorch
pip install transformers              # Hugging Face Transformers
pip install peft                      # PEFT（LoRA/QLoRA）
pip install bitsandbytes              # 量化
pip install accelerate                # 分布式训练

# === Agent 框架 ===
pip install langchain langchain-openai  # LangChain
pip install langgraph                    # LangGraph
pip install crewai                       # CrewAI
pip install autogen                      # AutoGen

# === RAG 相关 ===
pip install chromadb                  # 向量数据库
pip install faiss-cpu                 # FAISS
pip install pypdf unstructured         # 文档解析

# === 推理优化 ===
pip install vllm                      # vLLM 推理引擎
pip install ollama                    # 本地模型运行

# === 应用层 ===
pip install fastapi uvicorn           # Web 框架
pip install openai                    # OpenAI SDK
pip install anthropic                # Claude SDK
```

### 10. 总结

| 知识领域 | 核心技术 | 在 Agent 中的作用 |
|----------|----------|-------------------|
| 模型微调 | LoRA, QLoRA, SFT, DPO | 定制领域模型，解决第4章中的痛点 |
| Prompt Engineering | CoT, ReAct, Few-Shot | 引导 LLM 正确思考和行动 |
| RAG | 向量库 + 检索 + 生成 | 让 Agent 获取私有知识和实时信息 |
| Function Calling | 工具定义与调用 | 让 Agent 与外部系统交互 |
| LangChain | 组件化 LLM 应用 | 快速搭建 LLM 应用 |
| LangGraph | 状态图编排 | 构建复杂多步骤 Agent 工作流 |
| Multi-Agent | 多智能体协作 | 完成需要多个角色协作的复杂任务 |
| 推理优化 | vLLM, 量化, 模型路由 | 降低部署成本，提升响应速度 |

> 💡 **Agent 工程师的核心竞争力**：不只是会用框架，更要理解 LLM 的能力边界，知道何时用微调、何时用 RAG、何时用 Prompt、何时用 Agent，在效果和成本之间找到最优解。

---

> 🐍 **Python 完整学习手册** | 从环境搭建到 AI 模型训练，系统掌握 Python 编程与深度学习
>
> 基于思维导图内容整理生成
