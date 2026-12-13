# 模块

在 Python 中，模块是一种组织和重用代码的方式。一个模块基本上就是一个包含 Python 代码的 .py 文件。这些文件可以包含可执行的代码、函数、类或变量。模块不仅仅是提供代码重用的方式，它们还可以帮助我们更好地组织和管理复杂的代码。

## 模块的导入

Python 自带了很多模块，当我们需要使用到这些模块提供的功能时，首先需要使用 import 语句导入模块。import 语句通常是在一个程序的最开头。比如，我们需要计算一个数据的平方根，这个平方根计算函数 sqrt() 在 Python 内置的 math 模块中。使用方法如下：

```python
import math  # 导入 math 模块

print(math.sqrt(16)) # 输出 4.0
```

在使用 sqrt() 函数时，前面要加上 `math.` 前缀表示这是 math 模块中的 sqrt() 函数。程序中可能在其它地方也定义一个叫做 sqrt 的函数，或者其它模块中也可能会有叫做 sqrt 的函数，所以要前缀区分清楚。

如果我们确定程序中仅使用这一个 sqrt() 函数，且不会与其他函数重名，那么我们可以使用 `from import` 语句导入 sqrt 函数，这样，在之后的使用中，就不需要再给它添加前缀了：

```python
from math import sqrt

print(sqrt(16)) # 输出 4.0
```

如果程序中会使用到多个 math 库中的函数，可以在 `from import` 语句导入多个函数，比如：

```python
from math import sqrt, sin

print(sqrt(16))  # 输出 4.0
print(sin(0.5))  # 输出 0.479425538604203
```

如果需要用到 math 库中的很多函数和变量，可以使用星号 `from import *` 导入库中的所有函数、变量等：

```python
from math import *

print(sqrt(16))                 # 输出 4.0

# 计算圆面积
circle_radius = 5
print(pi * circle_radius ** 2)  # 输出 78.53981633974483

# 计算 45 度角正弦值
print(sin(pi / 4))              # 输出 0.7071067811865475
```

上面的示例程序中，sqrt() 函数、sin() 函数、常量 pi 都是在 math 库中被定义的。

不过，`from math import *` 这种星号导入在正式代码中一般不推荐：它把模块里的名字一股脑倒进当前命名空间，既容易和自己定义的名字冲突，读代码时也看不出某个函数到底来自哪个模块。自己编写模块时，可以用 `__all__` 列表声明星号导入时到底导出哪些名字：

```python
# mymodule.py
__all__ = ["hello"]   # from mymodule import * 只会导入 hello

def hello(name):
    print(f"Hello, {name}!")

def _helper():        # 以下划线开头的名字默认也不会被星号导入
    pass
```

如果模块没有定义 `__all__`，星号导入会导入所有不以下划线开头的名字。

对于一些特别常用的库，我们会希望重命名导入的模块或函数，以便在当前上下文中更容易使用。我们可以使用 as 关键字重命名库或函数：

```python
import numpy as np

# 创建一个一维数组
arr1 = np.array([1, 2, 3, 4, 5])
print("数组：", arr1)

# 计算数组点积
dot_product = np.dot(arr1, np.array([1, 0, 1, 0, 1]))
print("点积：", dot_product)

# 输出：
# 数组： [1 2 3 4 5]
# 点积： 9
```
上面程序中用到的 numpy（Numerical Python 的简称） 是一个开源的 Python 库，它提供了大量的函数来进行线性代数、逻辑、统计学等的运算。这个库在导入时，通常都会被命名为 np。Python 中许多常用库都有约定俗成的简称。例如，以下是最常用的几个缩写名称：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import tkinter as tk
```


### 延迟导入（lazy import，Python 3.15+）

按惯例 `import` 写在文件开头，但有些重型库（如 pandas）导入很慢，会拖慢程序启动。Python 3.15 新增了 `lazy` 软关键字：声明仍写在文件顶部、保持整洁，真正的导入推迟到第一次使用时才自动完成。

```python
lazy import pandas
```

也可以通过 `-X lazy_imports` 命令行选项或 `PYTHON_LAZY_IMPORTS` 环境变量全局开启。注意它只能用在模块作用域，不能写在函数或 try 语句块里。另外 `lazy` 是软关键字，以前把 `lazy` 当作变量名的代码不受影响。

### Python 标准库

Python 有一个丰富的标准库，提供了许多内置模块，帮助用户执行各种常见任务。极大地丰富了 Python 的应用场景，这也是 Python 能够获得成功的重要原因之一。 下面列出了一些最常用的 Python 标准库模块及其简要描述：

* math: 提供数学运算函数和常量。
* datetime: 提供日期和时间处理的类。
* os: 提供与操作系统交互的功能，如文件和目录操作。参考：[路径处理](file_io#路径处理)
* sys: 提供 Python 解释器和它的环境交互的功能。
* re: 提供正则表达式相关功能。
* json: 提供 JSON 格式数据的编码和解码功能。
* urllib: 提供 URL 处理模块，用于读取Web数据。
* random: 提供随机数生成器和随机操作函数。
* collections: 提供额外的数据结构，如命名元组、双端队列等。
* sqlite3: 提供 SQLite 数据库的接口。
* subprocess: 提供启动和与子进程交互的功能。
* threading: 提供基于线程的并行处理。
* multiprocessing: 提供基于进程的并行处理。
* socket: 提供底层网络通信功能。
* email: 提供电子邮件相关的功能，如发送和解析邮件。
* csv: 提供CSV 文件的读写功能。
* xml: 提供 XML 处理功能。
* argparse: 提供命令行参数解析功能。
* gzip, tarfile, zipfile: 提供文件压缩和解压缩功能。
* logging: 提供日志记录功能。参考：[日志记录](debug#日志记录)
* itertools: 提供了一系列的迭代器，可以进行复杂的迭代操作，比如组合数据等。参考：[迭代器](iterator#itertools-库)

在后续的章节中，我们会陆续介绍到标准库中一些最常用的函数。以上列出的也只是标准库中模块的一部分。Python的标准库非常庞大，涵盖了许多领域和功能，使Python成为一种真正的通用编程语言。要查看完整的标准库列表，可以查看 Python 官方文档： [https://docs.python.org/3/library/](https://docs.python.org/3/library/)


## 用户自定义模块

### 创建模块

模块是一个包含 Python 代码的 .py 文件，我们自己也可以通过保存一个这样的 .py 文件来创建一个模块，在模块中定义一些函数、变量，然后在其它 Python 程序中导入并使用模块中定义的功能。创建用户自定义模块的步骤很简单：

首先，创建一个新的 .py 文件，比如我们创建一个叫做 mymodule.py 的新文件。

接下来，在 mymodule.py 中添加一些函数：

```python
# mymodule.py

def hello(name):
    print(f"Hello, {name}!")

def add(a, b):
    return a + b
```

我们创建了两个函数： hello() 和 add() 。保存新创建的文件，然后就可以在另一个 Python 程序中导入并使用这个模块了：

```python
import mymodule

mymodule.hello("小明")
result = mymodule.add(5, 3)
print(result)
```

在导入模块时，模块名是不含 .py 文件扩展名的。另外，在导入自定义的模块时，还要确定这些模块被放在 Python 的搜索路径中，否则，Python 可能找不到它们。

### 包

不同人创建的模块有可能也会重名，这样导入的时候就会有冲突。Python 中可以按照目录来组织模块，把多个模块组织成一个包（Package）。再导入模块的时候，需要把目录名也加入到导入的模块名字里面，这样就避免了同名。

假如，我们的项目文件结构如下：

```
my_project/
│
├── modules/
│   ├── __init__.py
│   └── mymodule.py
│   
├── demo/
│   ├── __init__.py
│   └── demo.py
│
├── __init__.py
└── main.py
```

在这个项目的文件夹下，都有一个 `__init__.py` 文件，这个文件可以是空的。含有 `__init__.py` 的文件夹是一个**普通包**（regular package），导入这个包时，`__init__.py` 里的代码会被执行，常用来做包的初始化、或把子模块的名字集中导出。

从 Python 3.3 起，没有 `__init__.py` 的文件夹也可以被导入，称为**命名空间包**（namespace package）：它允许同一个包的组成部分分散在搜索路径的多个目录下，主要用于大型项目拆分和插件式扩展。初学者写自己的项目时，仍建议每个包目录都放上 `__init__.py`：一是明确表示“这是一个包”，避免和普通文件夹混淆；二是需要初始化代码或控制导出名字时有地方可写；三是很多工具对普通包的支持更可预期。只有确实需要把一个包拆到多处时，才考虑命名空间包。

在 main.py 中导入 mymodule.py，可以使用相对导入（以 `.` 开头，表示“当前包内”）：

```python
# my_project/main.py
from .modules import mymodule
```

在导入的时候，每一层级文件夹或文件名之间用 `.` 号分隔。也可以使用绝对导入，把完整的包名写出来：`import my_project.modules.mymodule`，两种写法效果相同，项目内部通常用相对导入或绝对导入保持一致即可。

如果在 demo.py 中也需要导入 mymodule.py 中的内容，相对导入要多写一个点：

```python
# my_project/demo/demo.py
from ..modules import mymodule

mymodule.hello("小明")
```

开头的点表示相对层级：一个点 `.` 是当前包，两个点 `..` 是上一级包，如果需要从更上层的包导入，可以继续添加点，每增加一层就增加一个点。例如，要从上两级包导入，可以使用 `from ... import some_module`。但点的数量不能超过顶层包，否则会报 `attempted relative import beyond top-level package`（相对导入超出了顶层包）。

注意运行方式：包含相对导入的模块不能直接用 `python my_project/demo/demo.py` 运行，因为直接运行脚本时它不属于任何包，相对导入无从谈起。必须在 `my_project` 的**父目录**下，用 `-m` 按模块名运行，让 Python 知道它在包中的位置：

```bash
# 在 my_project 的父目录下执行
python -m my_project.demo.demo   # 运行 demo/demo.py
python -m my_project.main        # 运行 main.py
```

如果一个包里放了 `__main__.py` 文件，还可以直接用 `python -m 包名` 运行整个包，此时执行的正是 `__main__.py` 里的代码。很多命令行工具就是这样组织的。

另一种绕开包结构的做法是手动修改 `sys.path`，把项目根目录加进搜索路径，再按普通模块导入。下面的写法补全了导入语句，可以直接作为脚本运行：

```python
# my_project/demo/demo.py（sys.path 方案）
import sys
import os
# 将 my_project 目录加入搜索路径，以便能找到 modules 包
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..')))
from modules import mymodule

mymodule.hello("小明")
```

这种方法简单粗暴，但把路径计算写死在代码里，项目结构一变就容易失效，只适合临时脚本；正式项目请使用包加相对导入（或绝对导入），并用 `-m` 运行。

最后提醒一个常见坑：**循环导入**。如果模块 A 导入模块 B，模块 B 又反过来导入模块 A，Python 执行到一半就会拿到一个尚未定义完整的模块，轻则报 `ImportError`，重则拿到莫名其妙的半成品。遇到时通常要把共享的部分抽到第三个模块里，或把导入推迟到真正用到的函数内部。

### Python 的搜索路径

默认情况下，搜索路径 `sys.path` 大致由这几部分组成，Python 按顺序逐个查找：

* **脚本所在目录**：直接运行 `python 路径/脚本.py` 时，脚本所在的目录会被放在路径最前面；用 `python -m 包.模块` 运行时，放入的是当前工作目录；进入交互式解释器时，放入的也是当前工作目录（以空字符串 `''` 表示）。所以“当前目录”并不总在搜索路径中——从别的目录运行一个脚本时，当前目录里的模块是找不到的，能找到的是脚本同目录下的模块。
* **PYTHONPATH 环境变量**中列出的目录（见下文）。
* **标准库目录**：Python 自带模块所在的位置。
* **site-packages 目录**：第三方包的安装位置（见下文）。

如果要导入的模块不在这些位置，那么需要将其所在目录添加到搜索路径中，或者将其放在一个已经在搜索路径中的目录，Python 才能找到这个模块。

#### 临时搜索路径

使用 sys 模块中的 path 属性可以查看当前的 Python 搜索路径。例如：

```python
import sys
print(sys.path)
```

在程序中修改 sys.path 可以临时添加新的路径。例如：

```python
import sys
sys.path.append('/path/to/directory')
```

这种方法的修改的搜索路径只在当前的 Python 环境中有效，重启 Python 解释器或编程环境后，新添加的路径将失效。

#### 环境变量

如果想永久地添加某文件夹到 Python 的搜索路径，可以修改 PYTHONPATH 环境变量，将其指向想添加到搜索路径的目录。Python 每次启动时会自动读取这个环境变量并把它添加到搜索路径中。

在 Windows 上设置 PYTHONPATH 的步骤如下：
1. 打开“控制面板” > “系统” > “高级系统设置” > “环境变量”。
2. 在“系统变量”区域，点击“新建”来创建一个新的环境变量。
3. 在“变量名”字段中输入 PYTHONPATH。
4. 在“变量值”字段中输入想要添加的目录路径。如果有多个路径，用分号 (;) 分隔它们。
5. 点击“确定”保存更改。

在 macOS 或 Linux 上设置 PYTHONPATH 需要在 shell 配置文件中设置环境变量，步骤如下：
1. 打开你的 shell 配置文件，不同 shell 的配置文件会有不同，例如：`~/.bashrc`、 `~/.bash_profile` 或者 `~/.zshrc`
2. 在文件中添加一行： `export PYTHONPATH="$PYTHONPATH:/path/to/directory"` （替换 `/path/to/directory` 为真正想要添加的目录路径。）
3. 保存文件并重新加载配置(运行 source ~/.bashrc 命令或者重启终端)

#### site-packages

Python 的 site-packages 目录是一个特殊的目录，用于存储第三方包。我们可以在此目录下创建一个 .pth 文件来永久添加自定义路径到 Python 搜索路径。方法是：
1. 找到 Python 的 site-packages 目录。这个目录通常位于 Python 安装目录下。
2. 在 site-packages 目录下创建一个新的 .pth 文件，例如 mymodules.pth。
3. 在 .pth 文件中，添加的目录路径，每行一个路径。比如： `/path/to/directory`
4. 保存 .pth 文件。Python 将在下一次启动时自动读取这些路径。

（Python 3.15 补充：新增了 `.start` 文件，旧 `.pth` 文件里写 `import ...` 行的做法已被静默弃用。本书只用 `.pth` 文件添加路径，不受影响。）

## 从 ZIP 文件中导入模块

为了方便打包和部署模块，我们可以把一个或多个文件打包成 ZIP 格式的压缩文档。利用 Python 的模块搜索路径机制，我们可以导入存储在 ZIP 文件中的模块和包。在使用时，首先把包含需要导入模块的 ZIP 文件的路径添加到 `sys.path` 列表中。然后，就可以像导入普通模块一样导入ZIP文件中的模块了。

假设我们有一个 ZIP 文件 `my_package.zip`，里面包含一个名为 `my_module.py` 的模块，我们可以按照以下方式导入它：

```python
import sys

# 将ZIP文件的路径添加到 sys.path
sys.path.insert(0, '/path/to/my_package.zip')

# 现在可以导入ZIP文件中的模块了
import my_module

# 使用模块中的功能
my_module.some_function()
```

从 ZIP 文件中导入模块可能会影响启动时间，因为 Python 需要额外处理 ZIP 归档。不过，对于已经加载到内存中的模块，性能影响可以忽略不计。ZIP 归档文件本身通常被视为只读的。这意味着你的程序无法在运行时修改 ZIP 包内的源代码，也无法在 ZIP 包内部创建新的文件（但模块代码完全可以向计算机磁盘的其他位置写入文件）。

需要注意的是，ZIP 里可以放 .py 源文件，也可以只放编译好的 .pyc 字节码文件，两者都能导入。但有些模块是使用其它语言开发的，它们的模块中包含了编译出来的动态链接库文件（如 .so、.dll），这类扩展模块无法从 ZIP 中加载，这样的模块是无法使用 ZIP 打包导入的。

## 导入时运行

当我们使用 import 导入一个模块的时候，Python 立刻就会运行这个模块内的代码。这与 C、Java 等编译型语言不太一样，在那些语言中，include, import 仅仅是表示程序可以调用模块里定义的内容了，导入的过程本身并不会执行模块里的代码。但 Python 是解释型语言，它需要运行被导入的库中的代码，才能定义库中函数、变量以备之后使用。我们可以利用 Python 的这一行为，在导入模块的同时去做一些事情。比如，我们可以对模块进行一些初始化工作：配置日志文件，检查环境变量的设置是否正确，连接到所需的资源，注册或显示提示信息等等。

比如，我们编写了如下的一个库：

```python title="mylibrary.py"
print("正在初始化 mylibrary...")

# 示例：初始化配置
default_config = {
    "precision": 2,
    "method": "standard"
}

# 示例：初始化日志
def _initialize_logging():
    print("mylibrary 的日志文件已配置好。")

_initialize_logging()

def set_precision(precision):
    global default_config
    default_config["precision"] = precision
    print(f"精度设置为： {precision}")

def calculate_square_root(number):
    precision = default_config["precision"]
    result = round(number ** 0.5, precision)
    print(f"{number} 的开方是： {result} (精度 {precision})")
    return result
```

上面这个库除了定义了一些函数外，还有一些其它可执行代码。当我们在另一个程序中导入它时

```python 
import mylibrary
mylibrary.set_precision(3)
mylibrary.calculate_square_root(9)
```

导入 mylibrary 模块会直接运行模块中的代码，于是它会打印 "正在初始化 mylibrary..."，和 "mylibrary 的日志文件已配置好。"

有些代码，我们是不希望在导入时运行的。最常见的情况是，某个文件中的程序，即可以直接运行，也可以作为模块被其他文件导入，这其中就会有一些代码，只希望在直接运行时才运行。为实现这个目的，我们需要在程序中添加一个条件语句： `if __name__ == "__main__"` 来控制代码的执行方式。在这个语句中，`__name__` 是一个特殊的变量，当 Python 文件被直接运行时，Python 解释器会把这个文件的 `__name__` 变量的值设为字符串 `"__main__"`；当 Python 文件作为模块被其他文件导入时，`__name__` 变量会被设定为该模块的名称。因此，只有当 Python 文件被直接运行时 `if __name__ == "__main__"` 的条件才会成立，它下面的代码块才会被运行。我们可以把那些只在直接运行时才运行代码放它下面。

假设有一个名为 example.py 的文件：

```python title="example.py"
def function_a():
    print("Function A")

def function_b():
    print("Function B")

if __name__ == "__main__":
    function_a()  # 这行只有在直接运行 example.py 时才会执行
```

当直接运行 example.py 时，`__name__` 会被设为 `"__main__"`，因此 function_a() 会被调用。如果从另一个文件中导入 example.py，`__name__` 将不会是 `"__main__"`，所以 function_a() 不会被调用。

## 第三方库

### 常用功能

除了 Python 自带的标准库，还拥有一个极其活跃的开源社区。这个社区为 Python 贡献了庞大而丰富的第三方库，覆盖了从网络编程到数据分析，再到图像处理和机器学习等各个领域。下面列举了几个最知名的第三方库，我们会在后续章节中介绍它们以及其它一些第三方库的使用方法：

* Web 开发
   * Flask: 一个轻量级的Web应用框架，易于学习，适合小到中型项目。
   * Django: 一个高级的Web框架，提供了完整的功能，适用于大型项目。
* 数据科学与分析
   * [NumPy](numpy): 提供强大的多维数组对象和大量的科学计算功能。
   * [Pandas](pandas): 提供数据结构和数据分析工具，特别适合处理表格数据。
   * Matplotlib: 用于数据可视化的绘图库，可以创建高质量的图表和图形。
* 机器学习与人工智能
   * Scikit-learn: 一个简单有效的机器学习库，提供了很多常用的机器学习算法。
   * TensorFlow: Google 开发的一个强大的机器学习框架，广泛用于深度学习。
   * PyTorch: 由 Facebook 开发，是一个灵活且强大的深度学习框架。
* 网络编程与爬虫
   * Requests: 用于发送 HTTP 请求的库，简单易用。
   * Scrapy: 一个强大的网页爬虫框架，适用于大规模的数据抓取。
* 图像处理
   * Pillow: Python Imaging Library (PIL) 的一个现代化的分支，提供了丰富的图像处理功能。
   * OpenCV: 用于计算机视觉以及图像处理的强大库，支持多种语言和平台。
* 数学与统计
   * SciPy: 基于 NumPy，提供了一系列用于数学、科学和工程的函数。
   * Statsmodels: 用于统计分析和计量经济学的库。
* 文件和数据格式处理
   * Beautiful Soup: 解析 HTML 和 XML 文件的库，适合网页数据抓取。
   * PyYAML: 用于读写 YAML 文件的库。
* GUI 开发
   * PyQt/PySide: 基于 Qt 的跨平台 GUI 工具包，功能强大，界面美观。
   * Kivy: 适合创建多点触控应用的开源 Python 库，支持跨平台运行。
   * Python 自带了一个名为 [Tkinter](tkinter) 的 GUI 库，它是标准库的一部分，无需安装即可使用，适合简单的 GUI 开发。

### 安装

与 Python 自带的标准库不同，第三方库在使用前需要先安装。大多数库都可以直接使用 Python 的包管理工具 pip 进行安装。比如，假设我们需要使用一个名为 qrcode 的库，它依赖于 pillow 库。在命令行终端，可以使用下面的命令进行安装：

```bash
python -m pip install qrcode[pil]
```

这里推荐写 `python -m pip` 而不是光秃秃的 `pip`：它保证 pip 是装给当前这个 `python` 解释器的。机器上装了多个 Python 版本时，`pip` 命令和 `python` 命令很容易不是一对，出现“明明装了却 import 不到”的怪事。

更进一步，每个项目都应该有自己的**虚拟环境**（virtual environment），把项目依赖的库和系统 Python、其它项目隔离开，避免版本互相打架：

```bash
python -m venv .venv          # 在项目目录下创建虚拟环境
source .venv/bin/activate     # 激活（Windows 上是 .venv\Scripts\activate）
python -m pip install qrcode[pil]
```

激活之后，`python` 和 `pip` 指的都是虚拟环境里的那一份，装的库也只进这个环境。现在很多系统（如新版 Debian/Ubuntu、Homebrew 安装的 Python）还会直接拒绝往系统 Python 里装包，报 `error: externally-managed-environment`（PEP 668 的保护机制）——这不是出错了，而是在提醒你改用虚拟环境，不要用 `--break-system-packages` 强行绕过。

现代项目还常用 **uv** 这类工具统一管理 Python 版本、虚拟环境和依赖：`uv init` 创建项目（生成 `pyproject.toml` 记录项目信息和依赖），`uv add qrcode` 添加依赖并自动建好虚拟环境，`uv run main.py` 在项目环境里运行程序。依赖写在 `pyproject.toml` 里、精确版本锁定在 `uv.lock` 里，换一台机器 `uv sync` 就能还原出同样的环境。这是目前新建项目的推荐方式；理解了上面的 venv + pip 原理，再看 uv 就只是把这几步自动化了。

有一些特别复杂的库，比如 pytorch，对于不同系统，不同硬件的电脑，在安装时会有一些不同配置。对于这样复杂的库，最好去它们的主页，按照说明文档的指导进行安装。

### 使用

安装好库之后，就可以在 Python 代码中导入并使用它了，方法与使用 Python 自己的标准库完全一样。依然以 qrcode 库为例，运行下面的代码，就可以为本书的网址产生一个二维码：

```python
import qrcode
from PIL import Image

# 创建一个 QRCode 对象
qr = qrcode.QRCode(
    version=1,  # 控制二维码的大小，1~40，1 是最小的
    error_correction=qrcode.constants.ERROR_CORRECT_L,  # 控制二维码的错误纠正功能
    box_size=10,  # 控制二维码中每个小格子包含的像素数
    border=4,  # 控制二维码四周留白包含的格子数
)

# 添加数据
qr.add_data('https://www.example.com')
qr.make(fit=True)

# 创建二维码图片
img = qr.make_image(fill_color='black', back_color='white')

# 显示图片
img.show()
```

运行结果如下：

![](images/014.png "本书网址")

## 练习

1. **计算圆面积**：使用 math 库中的函数和常量定义，计算圆面积。

2. **将角度转换为弧度**：使用 math 库中的函数和常量定义，计算输入角度的弧度值。

3. **最大公约数和最小公倍数**：使用 math 库中的函数和常量定义，计算两个输入正整数的最大公约数和最小公倍数。

4. **求解二元二次方程组**：使用 scipy 库中的函数和常量定义, 求解下面这个方程组：

$$
\begin{equation}
\left\{
\begin{array}{c}
    x^2 + 2y^2 + 3xy + 4x + 5y + 6 = 0 \\
   4x^2 + 5y^2 + 6xy + 7x + 8y + 9 = 0 \\
\end{array}
\right.
\end{equation}  
$$
