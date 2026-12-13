# 多继承

## 基本方法

Python 允许类的多继承，只要在定义子类的时候，按顺序指定多个父类即可，比如：

```python
class A(B, C):
    pass
```

上面的代码表示类 A 继承了 B 和 C 两个类，所有的属性和方法。看一个复杂一些示例：

假设有一家家具店，店里只卖两种家具，桌子和椅子。我们编写一个程序来模拟一下家具店里这些家具的属性和方法。那么，我们可以大致如此设计程序：

先编写一个“家具类”，它里面包含了所有家具都共同拥有的属性和方法，比如家具的编号、成本价、税率、主要材料、组装家具方法等等。接下来，可以分别设计“桌子类”，和“椅子类”。这两个类可以继承自“家具类”，这样它们就自动拥有了“家具类”的所有的属性和方法。之后，我们可能还要为它们编写一些专属于它们的属性和方法，比如“桌子类”可以有个“铺桌布”方法；而“椅子类”可以有一个“放置靠枕”方法。这个程序中的类的关系基本就设置好了，根据需要，也许还可以创建一些更加具体的类，比如从“桌子类”还可以派生出“餐桌类”、“办公桌类”等。家具店里的每一个家具实体，都可以是这些类的对象。

这时候，我们突然发现，家具店中还有一类家具，它们既是桌子也是椅子，外观如图所示：

![images/007.png](images/007.png "合体桌椅")

我们可以叫它合体桌椅，这种合体桌椅即有桌子的属性和方法，也有椅子的属性和方法，最符合直觉的就是它应该同时拥有两个父类：“桌子” 类和 “椅子” 类。它应该把两个父类的属性和方法都继承过来：

```python
# 基类
class Furniture:
    def __init__(self, material, furniture_id, cost):
        self.material = material
        self.id = furniture_id
        self.cost = cost

    def description(self):
        return f"家具编号：{self.id}，主要材料：{self.material}，成本价： ${self.cost}。"

    def assemble(self):
        print(f"家具 {self.id} 已被组装好。")

# 子类
class Chair(Furniture):
    def __init__(self, material, furniture_id, cost):
        super().__init__(material, furniture_id, cost)

    def set_number_of_legs(self, number_of_legs):
        self.number_of_legs = number_of_legs
        
    def description(self):
        return super().description() + f"共有 {self.number_of_legs} 条腿。"

    def add_pillow(self):
        print(f"靠枕已被安装在椅子 {self.id} 上。")

# 另一个子类
class Table(Furniture):
    def __init__(self, material, furniture_id, cost):
        super().__init__(material, furniture_id, cost)

    def set_shape(self, shape):
        self.shape = shape
        
    def description(self):
        return super().description() + f"桌子形状： {self.shape}。"

    def lay_tablecloth(self):
        print(f"已经为桌子 {self.id} 铺设了桌布。")

# 多重继承，同时继承了 Chair 和 Table
class ChairWithTableAttached(Chair, Table):
    def __init__(self, material, furniture_id, cost):
        super().__init__(material, furniture_id, cost) 

    # 重写 description 方法
    def description(self):
        # 使用 Furniture 的基础描述作为公共部分，避免 super() 在多继承中的交叉调用导致重复
        base_desc = Furniture.description(self)
        chair_desc = base_desc + f"共有 {self.number_of_legs} 条腿。"
        table_desc = base_desc + f"桌子形状： {self.shape}。"
        return f"椅子部分：{chair_desc}  桌子部分：{table_desc}"

# 示例
item = ChairWithTableAttached("实木", 101, 150.00)
item.set_number_of_legs(4)
item.set_shape("圆形")

print(item.description())
item.assemble()
item.add_pillow()
item.lay_tablecloth()
```

这里请读者考虑个问题：在上面示例中，ChairWithTableAttached 的构造函数中的 super() 函数返回的是哪一个类？Chair 还是 Table？这个可能不好回答。

那么 Chair 的构造函数中的 super() 函数返回的是哪一个类？答案不是应该很明确吗：“Chair 就只有一个父类 Furniture，所以 super() 返回的一定是 Furniture”。 还真不一定，在这一节的最后，我们会再来讨论这个问题。

## 多继承的问题

如果已经熟悉了类的继承，上面的程序还是比较直观的。多继承看起来并不复杂，但是如果深入考虑一下，会发现这里面还有很多问题。 这个“合体桌椅” 类，同时继承桌子和椅子。桌子和椅子类中可能会有一些同名的属性与方法，那么合体桌椅类到底继承的是谁的呢？我们的期望也可能是不同的：

* 有时候可能需要同时保留两个父类里同名的方法，比如桌子和椅子都有 “material” （原材料）属性。“合体桌椅” 类的桌子部分和椅子部分很可能是使用不同材料制造的，所以需要同时保留来自两个父类的 “material” 属性；
* 有时候可能应该在两个父类的同名方法中只保留一份，比如桌子和椅子都有 “cost” （成本价格）方法，合体桌椅毕竟是一个东西，只需要一个价格。
* 更麻烦的情况是，有一个程序用于处理所有的家具，它的输入数据类型是 “家具类”，当有一把合体桌椅被当做 “家具” 类的实例传递给程序后，程序读取了实例的 “material” 方法，这时候读者觉得程序会拿到合体桌椅从桌子类那里继承来的属性，还是从椅子类那里继承来的属性呢？或者还是最早他们共同从 “家具类” 里继承来的属性？

不同编程语言对上述问题有不同的处理规则，且这些规则通常与子类是否重写了属性或方法相关。C++ 是较早的允许多继承的编程语言，但是由于上面这些很容易令人迷惑的问题，多继承带来的问题比它可以解决的问题更麻烦。其实，编程语言肯定会把上面这些情况该怎么处理都定义的明明白白，问题是规则太复杂，程序员就搞不清楚了。程序员会写出能产生各种莫名其妙结果的代码。学习 C++ 编程经常看到的一个建议就是尽量不要使用多继承。在 C++ 之后才出现的主流编程语言，有些吸取了 C++ 的教训，直接就禁用了类的多继承功能。

在那些禁止多继承的编程语言中，一般会采用“接口”来实现一个具有多种不同功能的类。类与接口最核心的区别在于类的继承是为了借用父类已经具有的功能；接口的实现是为了保证类可以提供某些功能。比如，如果我们编写一个“合体桌椅类”，它继承了“桌子类”，这就表示合体桌椅是一种特殊的桌子，合体桌椅会直接借用桌子类已经实现好了的各种功能；另一种情况，如果我们编写了一个“合体桌椅类”它实现了“桌子接口”，那么并不表明餐桌是一种特殊的桌子，它只表示合体桌椅将会提供所有桌子所具有的功能。

接口允许一个特殊的类具有多种不同的功能，而又不必既隶属于这个父类，又隶属于那个父类。避免了那种网状继承关系带来的混乱不堪的数据关系。当然，接口也有缺点，比如，不便于重复利用代码。接口只规定了一个类需要实现的功能，至于实现代码，还是要每个类分别来实现。

## 抽象类

Python 没有 Java、C# 那种 `interface` 关键字，但“接口”这个概念在 Python 里有两种落法：一种是本节讲的抽象类（ABC），另一种是 Python 3.8 引入的 `typing.Protocol`，它就是 Python 版的结构化接口。两者如何取舍，本节末尾会专门对照，先看抽象类。

首先介绍一个概念，抽象方法：抽象方法是指，在父类中声明了一个方法，但是没有具体的实现。子类继承了抽象方法所在的父类之后，必须在子类中，实现该方法。只要一个类还有没被实现的抽象方法，它就不能被实例化，因为它还不完整，不能被具体对象使用。这种类，就是抽象类。更准确地说，能否实例化取决于类属性 `__abstractmethods__` 是否为空：它记录了这个类尚未实现的抽象方法集合。子类把所有抽象方法都实现之后，这个集合变空，子类就可以实例化；反过来，一个继承了 ABC、却没有声明任何抽象方法的类，`__abstractmethods__` 本来就是空的，同样可以直接实例化——“抽象”与否看的是有没有未实现的方法，而不是有没有继承 ABC。

以上文的家具店为例，它是不应该允许出现一个既不是椅子，也不是桌子，也不是合体桌椅的家具对象的。因为程序中，家具店只有这三类家具，如果出现了一个对象，不属程序中定义的任何一个类，那么很可能是程序员无意间犯的错误。因此，“家具类”很适合作为一个抽象类，它不应该生成任何实例。

桌子和椅子既代表了某种功能，也代表了某种家具类型。所以在设计的时候，可以将抽象方法与具体实现方法分离：用 AbstractTable 抽象类来定义桌子必须具备的方法，而是用 Table 普通类来定义一种家具类型。

Python 不像其它一些语言，可以只定义而不实现一个函数。Python 中，无论函数还是类，定义和实现都是在一起的。所以，把函数设置为抽象函数，要利用装饰器（@abstractmethod）来实现的。而抽象类，则是通过继承一个内置的类 ABC（Abstract Base Class 的缩写） 来实现的。

比如，上文的家具店，使用抽象类改写后的程序如下：

```python
from abc import ABC, abstractmethod

# 抽象类 Furniture，定义所有家具都必须具备的属性和方法
class Furniture(ABC):
    
    @abstractmethod
    def set_material(self, material):
        pass
    
    @abstractmethod
    def assemble(self):
        pass

# 抽象类 AbstractTable，定义桌子必须具备的属性和方法
class AbstractTable(Furniture):
    
    @abstractmethod
    def place_tablecloth(self):
        pass

# 抽象类 AbstractChair，定义椅子必须具备的属性和方法
class AbstractChair(Furniture):
    
    @abstractmethod
    def place_pillow(self):
        pass
    
# 具体类 Table，实现 AbstractTable 定义的属性和方法
class Table(AbstractTable):
    
    def set_material(self, material):
        self.material = material
        print(f"设置桌子的材料：{self.material}。")

    def assemble(self):
        print("桌子被组装完成！")

    def place_tablecloth(self):
        print("已经为桌子铺设了桌布。")

# 具体类 Chair，实现 AbstractChair 定义的属性和方法
class Chair(AbstractChair):

    def set_material(self, material):
        self.material = material
        print(f"设置椅子的材料：{self.material}。")

    def assemble(self):
        print("椅子被组装完成！")

    def place_pillow(self):
        print("已经为椅子安放了靠枕。")
    
# 具体类 ChairWithTableAttached 类，实现所有桌子或椅子具有的属性和方法
class ChairWithTableAttached(AbstractTable, AbstractChair):

    def set_material(self, material):
        self.material = material
        print(f"设置合体桌椅的材料：{self.material}。")

    def assemble(self):
        print("合体桌椅被组装完成！")

    def place_tablecloth(self):
        print("已经为合体桌椅铺设了桌布。")

    def place_pillow(self):
        print("已经为合体桌椅安放了靠枕。")

# 使用例子
table = Table()
table.set_material("玻璃")
table.assemble()
table.place_tablecloth()

chair = Chair()
chair.set_material("木头")
chair.assemble()
chair.place_pillow()

combo = ChairWithTableAttached()
combo.set_material("塑料")
combo.assemble()
combo.place_tablecloth()
combo.place_pillow()
```

## ABC 与 Protocol 对照

抽象类解决的是“接口”问题的一半。另一半由 `typing.Protocol`（Python 3.8 引入）解决，它是 Python 的结构化接口。两者的根本区别在于“一个类凭什么算实现了接口”：

- **ABC 是名义子类型**：一个类必须明确声明继承抽象类（或者被 `register()` 注册为虚拟子类），才被认为是它的子类型。好处是运行时有强制力——抽象方法没实现完，实例化时立刻报错；抽象类里还可以写好具体方法，让所有子类共享同一份实现。代价是耦合：实现类必须知道并依赖这个抽象类，哪怕它来自第三方库、或者根本改不了。
- **Protocol 是结构子类型**：一个类只要长得像——具备协议里声明的方法和属性——就算实现了协议，不需要继承任何东西，也不需要对方知道协议的存在。这正是鸭子类型在类型系统里的正式化：以前我们靠“它有 speak 方法就行”的默契，现在可以把这个默契写成一个 Protocol，让静态类型检查器（如 mypy）来验证。代价是运行时没有强制力：协议主要供静态检查，写错了要等检查器或测试来发现。

看一个最小的例子。假设我们只关心“能组装”这一个能力：

```python
from typing import Protocol

class Assemblable(Protocol):
    def assemble(self) -> None: ...

class Chair:            # 没有继承 Assemblable
    def assemble(self) -> None:
        print("椅子组装完成")

class Table:            # 也没有继承
    def assemble(self) -> None:
        print("桌子组装完成")

def prepare(item: Assemblable) -> None:
    item.assemble()

prepare(Chair())   # 静态检查通过：Chair 的结构符合 Assemblable
prepare(Table())   # 同样通过
```

`Chair` 和 `Table` 从未听说过 `Assemblable`，但因为它们都有签名匹配的 `assemble` 方法，类型检查器就认可它们是 `Assemblable`。如果换成 ABC，`Chair` 和 `Table` 就必须显式继承它才行。

两个使用上的注意点。其一，Protocol 本身不能实例化，它只是描述形状的类型。其二，如果确实需要在运行时用 `isinstance` 检查协议，可以给协议加上 `@runtime_checkable` 装饰器，但运行时检查只能确认“有没有这个方法”，确认不了参数和返回值的签名，所以它只能当粗筛，不能代替静态检查。

那么该选哪个？经验法则是：需要共享实现、需要在运行时强制子类补齐方法、或者类本来就在同一个继承体系里，用 ABC；只是想描述“我需要一个具备这些方法的对象”、希望实现方与接口互不依赖（尤其是对方是第三方库或已有代码），用 Protocol。在面向接口的设计原则里，Protocol 往往更契合 Python 的鸭子类型风格，[设计方法和原则](oop_design)一章还会再提到。

## MixIn

抽象类与接口很相似，它们有共同的优缺点。需要注意，ABC 是可以提供具体方法、让子类共享实现的；上面例子中 set_material 在每个类中都要被实现一次，是因为我们把它声明成了抽象方法——如果各子类的实现都一样，完全可以把实现写进抽象类里，只把真正不同的部分留作抽象方法。

实际上，Python 虽然允许类的多继承，但却可以比较有效的避免这种混乱继承关系带来的数据定义不清楚的问题。其根本原因还是在于前文提到过的 Python 所采用的“鸭子类型”策略。在 Python 程序中，重点关注的是对象的行为，而不是对象的类型。针对上面的例子来说，就是“合体桌椅类”类是不是继承自“桌子类”，并不重要，根本不影响它在程序中的使用；“合体桌椅类”中有没有实现桌子所需的功能才至关重要。这本身已经有点接近其它语言中“接口”的含义了。

因此，在 Python 中，设计类的继承关系的时候，应该重点考虑的不是类的隶属关系，比如桌子是不是一种特殊的家具，合体桌椅是不是一种特殊的桌子等。真正重要的是如何利用继承来获取一个类所需的功能。基于这一点，Python 中更广为使用的是 Mixin 设计方法。

简单来说，MixIn 是一种小型的、可重复使用的类，它为其他类提供了一套附加的方法，每个 MixIn 执行一个特定的任务。但 MixIn 本身不是一个完整的类，MixIn 通常不能独立工作，它们是被设计出来与其他类一起使用的。MixIn 通常不会有自己的对象，所以也不需要构造函数。

我们可以采用 MixIn 重新设计一下家具店程序。首先，我们可以抽象出一些特性或功能，将它们做成 MixIns。例如：

* MaterialMixin: 用于设置家具的材料。
* AssemblyMixin: 为家具定义组装方法。
* PillowPlacementMixin: 为椅子定义放置靠枕的方法。
* TableclothMixin: 为桌子定义铺桌布的方法。

然后，程序可以使用这些 MixIns 去构建原来的类：


```python
# 定义 MixIns
class MaterialMixin:
    material = "未知材料"
    
    def set_material(self, material):
        self.material = material
        print(f"材料设置为: {self.material}")


class AssemblyMixin:
    def assemble(self):
        print("家具已被组装完成！")


class PillowPlacementMixin:
    def place_pillow(self):
        print("已经为椅子安放了靠枕。")


class TableclothMixin:
    def place_tablecloth(self):
        print("已经为桌子铺设了桌布。")


# 使用 MixIns 重构原来的类
class Furniture(MaterialMixin, AssemblyMixin):
    def __init__(self, id, cost, **kwargs):
        # 传递 **kwargs 给下一个类，确保 MRO 链上的其他类（包括 object）能正常工作
        super().__init__(**kwargs) 
        self.id = id
        self.cost = cost


class Chair(PillowPlacementMixin, Furniture):
    def __init__(self, id, cost, number_of_legs=4):
        # 注意：这里需要配合协同继承（下文会提到）才能完美工作
        super().__init__(id, cost)
        self.number_of_legs = number_of_legs


class Table(TableclothMixin, Furniture):
    def __init__(self, id, cost, shape="圆形"):
        super().__init__(id, cost)
        self.shape = shape


class ChairWithTableAttached(PillowPlacementMixin, TableclothMixin, Furniture):
    def __init__(self, id, cost, number_of_legs=4, shape="圆形"):
        super().__init__(id, cost)
        self.number_of_legs = number_of_legs
        self.shape = shape


# 使用例子
combo = ChairWithTableAttached("101", 150.00, 4, "圆形")
combo.set_material("实木")
combo.assemble()
combo.place_pillow()
combo.place_tablecloth()
```

在 Python 社区的最佳实践中，Mixin 类通常应该放在继承列表的最前面。这是因为 Mixin 的作用通常是“增强”或“覆盖”基础类的行为。如果把它放在后面，会导致在 MRO 顺序中它排在基础类之后。如果基础类中定义了与 Mixin 同名的方法（例如 save() 或 update()），Mixin 的方法就会被基础类遮蔽，从而导致它永远不会被调用。虽然在本例中没有出现同名方法冲突，但我们在编写代码时应当养成遵循这一规范的好习惯。

### 查找顺序

Python 如果某个同名的属性或方法在父类和子类中都有实现，那么在调用的时候，总是会先找子类，再找父类。如果有多个父类，就按照 C3 线性化计算的 MRO 顺序来找，具体到上面的示例就是按照 ChairWithTableAttached -> PillowPlacementMixin -> TableclothMixin -> Furniture -> MaterialMixin -> AssemblyMixin -> object 的顺序来查找。可通过 `print(ChairWithTableAttached.mro())` 验证。

这一顺序被称为 MRO（Method Resolution Order）。如果某个同名的属性或方法在父类和子类中都有实现，Python 会按照 MRO（Method Resolution Order）列表进行查找。

Python 3 使用的是 C3 线性化算法。它的核心规则不仅是“先子类后父类”，还保证了“保持父类的定义顺序”和“单调性”（即如果类 A 在类 B 前面，那么在所有子类的 MRO 中 A 都在 B 前面）。

简单来说，你可以理解为它会尝试“从左到右，深度优先”，但如果遇到菱形继承（即多个子类继承自同一个父类），它会智能地把那个公共父类放到最后面去查，以避免逻辑错误。

我们可以通过 print(ClassName.mro()) 来查看确切的顺序：

```python
print(ChairWithTableAttached.mro())
```

上文曾经问了一个问题，ChairWithTableAttached，Chair 等类的构造函数中的 super() 函数返回的是哪一个类。我们把几个类简化一下，运行下面的程序，就可以看出来每个构造函数 super() 返回的类了：

```python
class Base:
    def method(self, child):
        print(f"{child} 的 super 是 Base")

class ChildA(Base):
    def method(self, child):
        super().method("ChildA")
        print(f"{child} 的 super 是 ChildA")

class ChildB(Base):
    def method(self, child):
        super().method("ChildB")
        print(f"{child} 的 super 是 ChildB")

class GrandChild(ChildA, ChildB):
    def method(self, child):
        super().method("GrandChild")
        print(f"GrandChild 被调用")

gc = GrandChild()
gc.method(None)  # 按照 MRO 调用方法
```

运行上面程序，得到的结果是：

```
ChildB 的 super 是 Base
ChildA 的 super 是 ChildB
GrandChild 的 super 是 ChildA
GrandChild 被调用
```

可以看到“ChildA 的 super 是 ChildB”，super() 函数并不直接返回父类，它返回的是一个代理对象，这个对象会将方法调用委托给 MRO 顺序中当前类的下一个类。
