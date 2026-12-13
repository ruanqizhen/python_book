# 代码风格和规范

## PEP 8 规范

Python 的编码风格广泛遵循一种名为 PEP 8 的风格指南。PEP 8，即 [Python Enhancement Proposal 8](https://peps.python.org/pep-0008/)，是一个官方文档，描述了 Python 代码的编写约定，目的是提高 Python 代码的可读性和一致性。

这个规范非常详尽，条目繁多，这里提取一些最主要的指导原则：

- 缩进： 使用 4 个空格进行缩进，不建议使用制表符（Tab）。每级缩进应为 4 个空格。
- 行宽： PEP 8 建议每行不超过 79 个字符，这样有利于在小屏幕上查看，也便于并排放置多个文件；不过今天主流格式化工具（Black、Ruff）的默认行宽是 88。79 还是 88，下文会专门讲。无论选哪个，长表达式都应适当换行，并保持逻辑上的连贯。
- 空行： 顶层定义之间空两行，如类定义。方法定义之间空一行。在函数中也应该添加必要的空行来区分逻辑段落。
- 导入： 导入语句应该分行书写。导入顺序：标准库导入、相关第三方导入、本地应用/库特定导入，每一组之间用空行分隔。建议每行只导入一个模块。但对于从模块中导入具体对象（如 from subprocess import Popen, PIPE），可以在一行中导入多个名称。对于启动慢、依赖重型库的程序，还可以用 Python 3.15 的延迟导入（`lazy import`，详见[模块](module)一节）把真正的加载推迟到第一次使用。
- 空格： 赋值（`=`）、比较（`==`, `!=` 等）、算术运算符（`+`, `-` 等）的两侧通常应各添加一个空格。例外情况： 在函数的参数列表中，用于指定默认值或关键字参数的 `=` 号两侧不应有空格（例如：`def func(key=value):`）。函数参数列表、索引或切片的括号内侧也不应有空格。
- 注释： 注释应当与其描述的代码相同缩进。注释应该是完整的句子。如果注释是短语或句子，其首字母应大写，除非是以代码内的标识符（即代码内变量等）开始。函数、类或模块的第一行通常使用三引号（`"""..."""`）格式的字符串作为文档字符串（Docstring），用于说明其功能。代码逻辑的解释性注释则使用 `#` 号格式。
- 命名： 类名通常使用首字母大写、无下划线的 CamelCase 风格。函数名和变量名通常使用小写、用下划线分割单词的 snake_case 风格。常量通常使用全大写字母 UPPER_CASE 风格。
- 语句：每一行只写一条语句，不要使用分号。

## 自动格式化代码

靠人肉对齐风格是靠不住的：今天你多敲一个空格，明天他少空一行，代码库很快就花了。现代做法是把风格交给工具，并且分清两类工具各管什么：

* **检查工具（linter）**：读代码、挑毛病——未使用的导入、未定义的变量、不符合规范的写法等等。它主要负责「报告」，其中一部分问题能自动修复。比如大名鼎鼎的 Flake8 就是 linter，它**不是**格式化工具，不会替你重排代码版式。
* **格式化工具（formatter）**：不挑毛病，只管版式——缩进、空格、换行、引号，一键把代码重排成统一模样。Black 是这一类的代表。

过去一个项目往往要同时装 Flake8（检查）、isort（排导入顺序）、pyupgrade（把旧语法升级成新写法）、Black（格式化）一串工具，配置散落各处。现在的事实标准是把这些收拢到一个工具里：**Ruff**。

### Ruff：一个工具顶一串

Ruff 用 Rust 写成，快得离谱（比传统工具快几十倍，整个项目扫一遍也就是眨眼的功夫）。它有两条主命令，正好对应上面两类工具：

```sh
pip install ruff        # 用 uv 管理项目的话：uv add --dev ruff

ruff check .            # 检查：相当于 Flake8 + isort + pyupgrade 等一串 linter
ruff check --fix .      # 检查并自动修复能修的问题（排好导入、升级旧语法……）
ruff format .           # 格式化：风格与 Black 兼容
ruff format --check .   # 只验证是否已格式化、不改文件，CI 里用这个
```

配置统一写在项目根目录的 `pyproject.toml` 里，跟着代码一起进版本库，谁克隆下来都是同一套标准：

```toml
[tool.ruff]
line-length = 88            # 行宽，见下文 79 与 88 的取舍
target-version = "py312"    # 项目支持的最低 Python 版本

[tool.ruff.lint]
# E/F 是 pycodestyle 与 pyflakes 类问题，I 管导入排序（isort），
# UP 把旧语法升级为新写法（pyupgrade），B 是 bugbear 的常见坑
select = ["E", "F", "I", "UP", "B"]

[tool.ruff.format]
quote-style = "double"      # 字符串统一用双引号
```

注意 Ruff 默认只开启最基础的几类检查，导入排序（`I`）、语法升级（`UP`）这类规则要像上面这样显式打开，它才真正顶替掉 isort 和 pyupgrade。规则集也不必贪多：先开上面这几组，团队用顺手了再往里加。

Black 怎么办？已经在用 Black 的项目完全可以继续用，`ruff format` 的风格本来就与它兼容，将来想迁移成本也很低；新项目则直接 Ruff 一把梭，少维护几个工具。至于 autopep8、YAPF 这些老牌格式化工具，今天新项目基本没人选了，知道名字即可。

### 行宽：79 还是 88

前面埋了个伏笔：PEP 8 写的是 79，Black 和 Ruff 默认却是 88，这不矛盾吗？

79 是上世纪终端宽度时代的产物，PEP 8 自己也留了口子，允许团队在达成一致的前提下放宽。Black 当年选 88（大约比 79 宽一成），理由很实际：今天的屏幕宽得多，88 仍然能并排打开两个文件，同时少了许多因为差一两个字符就被迫折行的难看断行。Ruff 沿用了这个默认值，所以 88 已经是社区的事实标准。

本书的建议：**新项目就用默认的 88**，省心且与大多数开源项目一致；只有当项目明确要求严格遵循 PEP 8（比如给某些老牌库贡献代码）时，才在配置里把 `line-length` 改成 79，格式化工具会自动按 79 折行。真正重要的是全项目只用一个数字、写进配置文件，而不是每人心里一个标准。顺带一提，行宽对格式化工具是「尽量不超过」的目标而非铁律：超长的字符串、URL 之类它不会硬拆，这类行要不要报警，由检查规则 `E501` 单独决定。

### 编辑器里：保存时自动跑

工具装好了，还要让它在写代码时就发挥作用，而不是等提交前才想起来。现代流程是装官方扩展、打开「保存时格式化」，剩下的交给编辑器：

* **VS Code**：安装 Astral 发布的官方 Ruff 扩展（再加上微软的 Python 扩展），然后在 `settings.json` 里指定用 Ruff 做格式化并在保存时自动修复：

```json
"[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.ruff": "explicit",
        "source.organizeImports.ruff": "explicit"
    }
}
```

* **PyCharm**：新版已经内置 Ruff 集成（旧版可从插件市场安装 Ruff 插件），在 Settings 里启用后，勾选保存时运行检查与格式化即可；它自带的 Reformat Code（Ctrl+Alt+L，macOS 上是 Option+Command+L）也能用，但团队项目最好统一到 Ruff 这套写在 `pyproject.toml` 里的标准上，免得每个人的 IDE 各排各的。

（注：很老的 PyCharm 版本没有 Ruff 集成时，人们会在 Tools -> External Tools 里手工把格式化工具挂上去调用。如今官方集成已经齐备，这套手工流程只在维护古董环境时才用得上，不必再学。）

最后把同样的命令搬进流水线：本地用 pre-commit 钩子在提交前自动跑 `ruff check --fix` 和 `ruff format`，CI 里跑 `ruff check` 加 `ruff format --check` 兜底。这样「在我机器上明明是整齐的」这类争论就不会发生了——标准只有一份，写在仓库里，机器执行，不靠自觉。

## The Zen of Python

运行如下代码：

```python
import this
```

就会看到它的输出是一首诗：

```
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

这段文字是《Python 禅意》，由 Tim Peters 所著。《Python 禅意》包含了许多对 Python 编程风格和哲学的深刻见解，强调了简洁、可读性和明确性的重要性。其中文翻译大致如下：

```
美胜丑陋明胜晦，简胜繁复逸胜乱。扁平优于层层叠，疏散胜于密密缠。
可读性高当第一，特殊不足破常规。错误岂可默然过，除非真需如此为。
面对疑惑不妄猜，做事有法一二三。虽道隐显难察觉，须知心中自有涯。
为人行事贵在做，但勿鲁莽任意行。若成难解或不妥，易解之理或为佳。
命名空间大智慧，善用自然效率高。大道至简行其本，清风朗月任逍遥。
```

下面是 Pythora 星球居民对这首诗的理解：

### 美观

Python 代码的美观性不仅提高了代码的可读性，也反映了一种编程艺术性。清晰、整洁且一致的代码更易于理解和维护。

代码可读性是编程中的一个重要方面，尤其在团队合作和长期维护的项目中尤为重要。可读性好的代码类似于良好的故事叙述，它清晰地表达了程序的意图和逻辑。下面这段代码的可读性就不是太好：

```python
def calc(x,y):return x/2*y
result=calc(5,7)
print(result)
```

上面这段代码主要的问题在于采用了过于简略的函数名变量名等，如果改用有意义的更清晰的名称，不但可以让程序更容易理解，而且直观视觉也会更顺眼：

```python
# 方案一：计算矩形面积（与 length/width 对应）
def calculate_rectangle_area(length, width):
    return length * width

# 方案二：计算三角形面积（与公式对应）
def calculate_triangle_area(base, height):
    return base * height / 2
```

改进的程序，不仅仅是使用了有意义的函数变量名，在命名风格也有改进。使用一致的编码风格有助于团队成员更好地理解和维护代码。遵守统一的编码标准可以提高代码质量。另一个改进是添加了一些额外的空格和空行。因为过于密集的代码会降低可读性。合理使用空格和空行可以让代码更加清晰。Python 允许在一行写多个语句，但是这样代码就会显得太过密集，比如：

```python
if condition:do_action1();do_action2()
```

如上的代码应该始终拆为多行：

```python
if condition:
    do_action1()
    do_action2()
```

代码也可以是一种艺术表达。编写优雅的代码不仅体现了技术能力，也反映了个人风格和创造力。Python 中有一些冗余复杂的编程方法，但它们可能会比最初级的编程方法要美观的多。比如，很多时候列表推导式会比循环结构更优雅：

```python
# 使用列表推导式
squares = [x * x for x in range(10)]

# 传统循环方式
squares = []
for x in range(10):
    squares.append(x * x)
```

美观的代码不仅仅是为了视觉上的整洁，更是为了提高代码的可读性和维护性。一个优秀的 Python 程序员应该追求编写清晰、一致且具有表达力的代码。通过不断练习和学习，提高自己的编码技巧，使代码成为编程艺术的典范。


### 简洁

简洁是一项重要的原则，我们倡导使用简单直观的方法来实现功能，尽量避免不必要的复杂度和过深的嵌套。

一个过于复杂的函数、过深的嵌套循环、条件判断或函数调用等都会使代码难以理解和维护。我们可以通过拆分函数、使用生成器等方式来减少嵌套。

比如下面是一段嵌套过深的代码：
        
```python
def process_data(data):
    if data:
        if data.is_valid():
            for item in data.items:
                if item.is_active():
                    # 处理每个激活的项目
                    pass
                else:
                    # 处理非激活的项目
                    pass
        else:
            print("数据无效")
    else:
        print("无数据提供")
```

我们可以通过提早返回来减少了嵌套层数，使逻辑更清晰，提高代码可读性：

```python
def process_data(data):
    if not data:
        print("无数据提供")
        return
    if not data.is_valid():
        print("数据无效")
        return

    for item in data.items:
        if item.is_active():
            # 处理每个激活的项目
            pass
        else:
            # 处理非激活的项目
            pass
```

### 明确

代码应该清晰地表达其意图，同时避免依赖隐含的行为或内部机制。明确的代码不仅使得开发者之间的沟通更有效，也使得代码对于新手更加友好，降低了学习和使用Python的门槛。遵循这些原则能够提高编程效率，减少错误和误解。

- **明确的代码**使得程序的行为和目的易于理解，减少了歧义和误解的可能性。
   - 变量和状态的明确性：应使用清晰、描述性的变量名，明确变量的作用和状态。例如，使用 total_price 而非简单的 tp。
   - 函数和方法的明确性：函数和方法应明确传递所需参数，其名称和行为应清晰表达其功能。
- **透明的行为**，代码不应隐藏其复杂性或副作用。任何对全局状态的修改或潜在影响都应明确和透明。
   - 避免隐式副作用：函数或方法应避免在不明显的地方产生副作用，如不经意间修改全局变量。
   - 清晰的错误处理：错误处理应明确，不应依赖隐式的错误处理或忽视潜在的错误条件。
- **明确的代码设计**，在设计和实现功能时，应优先考虑明确和直接的路径。
   - 明确地处理错误和边界情况：面对异常或边界情况时，应有明确的处理逻辑，而非依赖于隐晦或不确定的行为。
   - 明确地表达意图：代码应使用清晰的命名和逻辑，避免可能引起混淆的复杂表达式或构造。
   
在下面的示例程序中，用户输入了一个数据，那么在程序中就应该有明确的错误处理机制，以确保在输入不是有效数字时给出清晰的反馈，而不是让程序在不确定的状态下继续运行：

```python
user_input = input("请输入一个数据：")

# 明确的错误处理
try:
    number = int(user_input)
except ValueError:
    print("输入错误！输入不是一个有效的数值。")
    # 可以添加更多的错误处理逻辑，如请求重新输入
else:
    print(f"你输入的数是：{number}")
```
