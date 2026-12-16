# 全都是对象

几乎所有在 Python 代码中使用的东西都是对象，无论是数据，如数字、字符串、列表等，还是函数、类、模块等。这意味着它们都具有对象的特性和行为，比如都具有属性和方法，并且可以被赋值给变量、作为参数传递给函数，或者作为函数的返回值。

## 对象的类型

type() 函数是 Python 中的一个内置函数，它主要有两种用途，一是用于获取对象的类型；另一个更复杂的功能，我们将在下文的“元类”中介绍。

把一个对象作为参数传递给 type() 函数，它就可以返回这个对象的类型，比如：

```python
# Python 内置的对象
x = 7
print(type(x))        # 输出: <class 'int'>

y = "Hello"
print(type(y))        # 输出: <class 'str'>

z = [1, 2, 3]
print(type(z))        # 输出: <class 'list'>

print(type(print))    # 输出: <class 'builtin_function_or_method'>

my_func = lambda x: x*x
print(type(my_func))  # 输出: <class 'function'>

import sys
print(type(sys))      # 输出: <class 'module'>

class MyClass:
    pass

obj = MyClass()
print(type(obj))      # 输出: <class '__main__.MyClass'>

print(type(object))   # 输出: <class 'type'>

print(type(MyClass))  # 输出: <class 'type'>

print(type(type))     # 输出: <class 'type'>
```

从上面的示例中可以看出，数据、函数、对象或类本身都是对象，它们分别是一些不同类型的对象。比如： 7 是 int 类的对象；print 函数是 builtin_function_or_method 类的对象；自定义函数是 function 类的对象；而自定义的类则是 type 类的对象。最终全都指向了 type 这个终极类。

## 函数对象

从上文已经知道了，函数也是一种对象，那么它和其它对象有什么区别呢？

简单来说，如果一个对象的**类**定义了 `__call__` 方法，那么这个对象就可以被当做是函数来调用。`__call__` 方法是 Python 预定义的一个特殊方法，就好比 `__init__` 也是一个预定义的特殊方法一样。

这里有个容易讲反的细节：当程序试图去调用一个对象的时候，Python 并不是去这个对象自己的属性里找 `__call__`，而是去它的**类型**上找。特殊方法一律如此——隐式调用时只在类型上查找，实例属性里塞的同名东西不算数。比如给某个普通对象临时挂上 `c.__call__ = lambda: ...`，`c()` 依然会报错，`callable(c)` 也依然是 False；只有在类定义里写了 `__call__`，实例才真的可调用。记住这条规则，后文讲 `dog.eat` 时还会再遇到它。这是一个比较有趣的方法，它可以让对象行为看起来像函数，这使得对象更加灵活和多变。

例如：假设我们想创建一个类，它的对象可以被调用来计算多项式的值。例如，为输入的 x，计算 $3x^2 + 4x + 10$ 的值。


```python
class Polynomial:
    def __init__(self, coefficients):
        """coefficients 是一个按降幂排列的列表，第一个元素是最高次项的系数"""
        self.coefficients = coefficients

    def __call__(self, x):
        """计算多项式的值给定 x"""
        return sum([coef * (x ** (len(self.coefficients) - i - 1)) for i, coef in enumerate(self.coefficients)])

    def __repr__(self):
        return " + ".join([f"{coef}x^{(len(self.coefficients) - i - 1)}" for i, coef in enumerate(self.coefficients) if coef])

# 创建一个多项式对象：3x^2 + 4x + 10
p = Polynomial([3, 4, 10])

# 调用这个对象来计算 x=2 的值
print(p(2))  # 输出: 30

# 输出多项式本身
print(p)  # 输出: 3x^2 + 4x^1 + 10x^0
```

在上面的示例中，`__call__` 方法使得 Polynomial 类的实例可以被调用。我们只需使用一个数字作为参数（在上述例子中是2），就可以计算多项式在该输入时的值。

Python 自带的 callable() 函数可以检查一个对象是否“可调用”。如果一个对象的类定义了 `__call__` 方法，对它调用 callable() 函数会返回真；反过来，只在实例属性里放一个 `__call__`，callable() 返回的还是 False。这也就意味着这个对象是一个函数，我们可以使用函数的方式来调用这个对象。

当我们现在再来审视“[函数是一等公民](first_class_func)”这句话的时候，我们会意识到，原来在 Python 中，函数并没有什么特殊：在 Python 中，人人平等，大家都是对象。

## 反射

反射（Reflection）是指程序在运行时能够访问、检测和修改自身状态或行为的能力。

### 静态访问属性和方法

我们之前所有的示例中，访问对象的属性或方法，使用的都是静态方法。比如：

```python
class Animal:
    def __init__(self, species):
        self.species = species

    def speak(self):
        print(f"{self.species}发出了声音")

# 创建对象
dog = Animal("狗")
dog.speak() 
```

在上面的示例程序中，我们生成了一个 Animal 的对象 dog，并且静态调用了它的方法 speak()。注意，这里并不是说 speak 是“静态方法”，它是一个对象方法，我们是“静态调用”了这个方法。所谓静态调用，就是在程序代码中已经写好了这个方法的名字。程序在运行时不能改变了。除了这种静态访问属性和调用方法的方式，Python 中，我们还可以在程序中动态的去查看一个对象有哪些属性和方法，然后访问和调用这些属性和方法。

### 列出所有属性和方法

dir() 函数可以列出一个对象的所有属性和方法。dir() 函数返回一个字符串列表，其中包含了对象的所有属性和方法名称，包括从其类的基类继承的属性和方法。比如：

```python
class Animal:
    def __init__(self, species):
        self.species = species

    def speak(self):
        print(f"{self.species}发出了声音")

# 创建对象
dog = Animal("狗")

# 列出 dog 的所有属性和方法
print(dir(dog))
```

运行上面的程序，它会打印出 dog 对象所有的属性和方法，包括继承来的那些。下面是节选（不同 Python 版本打印出的清单略有出入，比如 3.13 前后类的一些属性就有变化，不必逐字对照）：`['__class__', '__dict__', '__eq__', '__hash__', '__init__', '__new__', '__repr__', '__str__', ..., 'speak', 'species']`


为什么没有区分属性和方法呢？哪些是属性，哪些是方法？我们下面来仔细分析：

### 动态访问属性

使用 getattr, setattr, 和 hasattr 等函数动态地访问和设置对象的属性和方法，也就是实现了反射功能。

* hasattr(object, name) 函数用于检查对象是否具有给定的属性或方法。它返回一个布尔值，指示对象是否具有指定的属性。
* getattr(object, name[, default])  函数用于获取对象的属性或方法。如果属性或方法不存在，它会返回指定的默认值，若没有指定默认值则会抛出 AttributeError。
* setattr(object, name, value) 函数用于设置对象的属性或方法。如果属性或方法已存在，它的值会被更新；如果属性或方法不存在，将创建一个新的属性或方法。

上面这三个函数中都有类似的参数，其中 object 参数表示被访问或设置的对象； name 表示属性或方法的名字，这是一个字符串表示的名字。换句话说，我们可以把一个字符串变量表示的属性名传递给上面几个函数，然后用这些名字去访问属性。这些字符串表示的属性名并不是写死在代码中的，它们在程序运行时可变，甚至可以是程序启动后才临时生成的，这样，就真正实现了对于属性和方法的动态访问。比如：

```python
class Animal:
    def __init__(self, species):
        self.species = species

    def speak(self):
        print(f"{self.species}发出了声音")

# 创建对象
animal = Animal("狗")

# 使用反射获取属性值
print(getattr(animal, 'species'))  # 输出 狗

# 检查对象是否有某个方法
print(hasattr(animal, 'speak'))  # 输出 True

# 设置属性值
setattr(animal, 'species', '猫')
print(animal.species)  # 输出 猫

# 动态调用方法
method = getattr(animal, 'speak')
method()  # 输出 猫发出了声音
```

在上面的程序中，我们使用字符串表示的属性名 "species" 和 "speak" 访问了这两个属性。

### 属性和方法

可能在看过上面的介绍与示例后，很多读者已经意识到了，属性与方法在存储形式上很像：它们都是名字到对象的绑定，如果某个属性指向的对象恰好可调用，调用起来就很像方法。但这句话不能说过头——真正的方法还有一层绑定机制（自动传入 self，见下文），而特殊方法更是只认类上的定义（见前文 `__call__` 的提醒），把可调用的东西随手挂到实例上，并不等于给它添了一个真正的方法。

比如在下面的程序中，我们使用设置属性的代码，为 dog 对象添加了一个名为 eat 的方法：

```python
class Animal:
    def __init__(self, species):
        self.species = species

dog = Animal("狗")
# 添加一个方法
dog.eat = lambda: print("吃饱了")

dog.eat()   # 输出： "吃饱了"
```

属性取到的值终究都是对象，其中可调用的那些用起来像方法。我们可以使用 callable() 函数来检查一个属性的值是不是可调用的——但请注意，callable() 只能说明“能不能加括号调用”，并不能证明它就是一个绑定好的方法：

```python
class Animal:
    def __init__(self, species):
        self.species = species

    def speak(self):
        print(f"{self.species}发出了声音")

# 创建对象
dog = Animal("狗")
dog.eat = lambda: print("吃饱了")

print(callable(dog.species))  # 输出: False
print(callable(dog.eat))      # 输出: True
print(callable(dog.speak))    # 输出: True
```

需要注意的是，通过 dog.eat = lambda... 这种方式添加的仅仅是一个可调用的函数属性，它不是真正的方法。真正的对象方法在调用时，Python 会自动将对象实例（self）作为第一个参数传进去。

如果我们希望动态添加的方法能像正常方法一样自动获取 self，需要使用 types 模块

```python
import types

class Animal:
    def __init__(self, species):
        self.species = species

dog = Animal("狗")

# 定义一个需要 self 的函数
def dynamic_eat(self):
    print(f"{self.species} 吃饱了")

# 使用 MethodType 将其绑定到 dog 实例上
dog.eat = types.MethodType(dynamic_eat, dog)

dog.eat()   # 输出： 狗 吃饱了 （成功访问了 self.species）
```

## 描述符协议

前面几次出现的现象——方法为什么能自动拿到 self、`property` 为什么能把方法伪装成属性、特殊方法为什么只认类上的定义——背后是同一套机制：描述符协议。

描述符就是一个定义了 `__get__`、`__set__`、`__delete__` 中至少一个方法的类。把描述符的实例放在另一个类的类属性位置上，访问实例的同名属性时，Python 不会直接把这个描述符对象交出来，而是调用它的 `__get__`（读）或 `__set__`（写），由描述符决定真正返回或存下什么。类定义完成时，Python 还会调用描述符的 `__set_name__`，把“你被赋给了哪个类的哪个名字”告诉它，省得我们手工传名字。

下面是一个带校验的最小例子：价格必须为正数，否则拒绝赋值。

```python
class Positive:
    """只接受正数的描述符"""

    def __set_name__(self, owner, name):
        self.name = name          # 属性名，如 "price"
        self.storage = "_" + name  # 真正存数据用的名字，如 "_price"

    def __get__(self, obj, objtype=None):
        if obj is None:           # 通过类访问时，返回描述符本身
            return self
        return getattr(obj, self.storage)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError(f"{self.name} 必须为正数，收到 {value}")
        setattr(obj, self.storage, value)


class Product:
    price = Positive()   # 描述符必须放在类属性的位置上

    def __init__(self, price):
        self.price = price   # 走 Positive.__set__，会校验


p = Product(9.9)
print(p.price)        # 输出: 9.9，走 Positive.__get__
# p.price = -1        # 抛出 ValueError: price 必须为正数，收到 -1
```

注意描述符必须定义在类上、放在类属性的位置；把它塞进某个实例的属性里是不会触发协议的——这和特殊方法只在类型上查找是同一条规矩：这类“魔法”都是类层面的，实例属性里同名的东西一律不算数。

其实我们早就天天在用描述符了，只是没点破：

* 普通函数本身就是描述符。函数定义了 `__get__`，所以 `dog.speak` 取到的不是裸函数，而是把 dog 绑好 self 的方法对象——这正是前文说“真正的方法会自动传入 self”的来历；而 `dog.eat = lambda...` 挂在实例上，不经过描述符协议，所以没有绑定。
* `property` 是描述符：它用 `__get__`/`__set__` 把对属性的读写转交给我们写的 getter/setter 函数。
* `classmethod` 和 `staticmethod` 也是描述符：前者的 `__get__` 把类绑进去，后者的 `__get__` 则原样交出函数、什么都不绑。
* `__slots__`（下一章会讲）为每个槽位在类上生成一个成员描述符，读写槽位属性走的就是它。

理解了描述符，很多看似零散的语法糖就串成了一条线：它们不过是同一套协议的不同用法。

## 类装饰器

类装饰器与函数装饰器类似，都是利用 Python 的高阶函数特性来修改或增强类的功能。类装饰器接收一个类，并返回一个新的类或修改原始类。因为类本身也是对象（尽管我们还可以再生成这个类的对象），所以它们也可以被作为参数传递给函数。

### 基本用法

我们可以先看一个简单的类装饰器示例，这个装饰器为类添加了一个新的属性：

```python
def add_attribute(cls):
    cls.new_attribute = "我是一个新属性"
    return cls

@add_attribute
class MyClass:
    pass

obj = MyClass()
print(obj.new_attribute)  # 输出: 我是一个新属性
```

在这个示例中，我们定义了一个名为 add_attribute 的装饰器，它能够为传入的类添加了一个新的属性。然后，我们使用 @add_attribute 装饰 MyClass。当 MyClass 被定义后，它会立即被传递给 add_attribute 函数，然后转换成被装饰过的类。

### 使用类作为装饰器

我们还可以定义一个类作为装饰器。这个类需要实现 `__call__` 方法，这样，它就能够像函数一样被使用了。下面的示例展示了如何使用类装饰器来记录对象的创建次数：

```python
class CountInstances:
    # 定义一个计数器属性
    counter = 0
    
    def __call__(self, cls):
        # 创建并返回一个被装饰类的子类
        class NewClass(cls):
            def __init__(self, *args, **kwargs):
                # 子类的构造函数先更新计数器，再调用父类的构造函数
                CountInstances.counter += 1
                super().__init__(*args, **kwargs)
        return NewClass

@CountInstances()
class MyClass:
    pass

obj1 = MyClass()
obj2 = MyClass()

print(CountInstances.counter)  # 输出: 2
```

在上面的示例中，`__call__` 方法定义了用 CountInstances 去修饰一个类时的行为，它创建了一个被装饰类的子类来替代被装饰的类。子类中的行为与被装饰类完全一致，只是增加了一个计数器。这样，被装饰之后的类，每生成一个新的对象，计数器就会加一。

### 修改类的行为

类装饰器不仅可以增加属性或方法，还可以修改现有的行为。它通过上文介绍的反射机制来修改类的属性和方法。

例如，下面的装饰器可以让类的所有方法都不可用：

```python
def disable_methods(cls):
    for name, method in list(cls.__dict__.items()):
        if callable(method):
            # 在这里，把类中所有方法都设置为一个函数，它什么都不做值返回字符串："方法不可使用"
            setattr(cls, name, lambda *args, **kwargs: "方法不可使用")
    return cls

@disable_methods
class MyClass:
    def greet(self):
        return "你好！"

obj = MyClass()
print(obj.greet())  # 输出: 方法不可使用
```

类装饰器可以访问和修改类的属性和方法。甚至如上面的 CountInstances 那样，它可以干脆返回一个子类来顶替原类——这样一来，装饰后的类在继承关系上已经悄悄多了一层。替换不是没有代价的：`isinstance(obj, 原类)` 虽然仍然成立（子类实例也是父类实例），但对象的类名变成了 NewClass、`__module__` 也变了，凡是按类名、模块名做文章的代码（日志、序列化、按名字查类）都可能被绊一下；如果原类被别处保存了引用，两边看到的还不是同一个类。所以能原地修改原类、返回原类时，就不要轻易换成子类；确实要换，也请把副作用写进文档。如果多个装饰器应用于一个类，它们会按照从内到外的顺序应用。装饰器的功能过于强大，使用类装饰器时需要谨慎，确保不会无意中破坏现有的类的行为。还应该适当地使用文档来描述装饰器的行为和目的。


## 元类

元类（Metaclass）是用来创建类的类，正如我们用类来创建对象。也可以说：类是对象的模板，而元类就是类的模板。

### type

《动物庄园》中有一句著名的话：“All animals are equal, but some animals are more equal than others.”；Pythora 星球也流传着一句类似的话：在 Python 中，所有对象一律平等，但有些对象比其它对象更平等。

对象是从类生成的，既然类也是对象，那么它又是从某个类生成的，一层一层向上追溯，总要有个尽头。宇宙的尽头是 - 铁岭 - type 类。

在 Python 中，标准的、内置的元类是 type。上文使用了 type() 函数查看一个对象的类型。type() 函数还有另一种用法，它可以接收三个参数，然后返回一个动态创建的类：

```python
# 注意：第二个参数 (object,) 是一个元组，必须加逗号，否则会被视为普通变量
Animal = type('Animal', (object,), {'species': '狗'})
```

上面的程序动态的创建了一个新的 Animal 类。之所以说是动态，因为这个新类的类型，继承关系，属性设置等，都是不是固定写在代码里的，是可以程序运行时临时产生的。它与下面的静态创建类的代码产生的结果是相同的：

```python
class Animal(object):
    species = '狗'
```

### `__new__` 方法

因为后面内容要用到，所以我们在这里介绍一下 Python 的一个预定义的特殊方法： `__new__`。先纠正一个常见误解：`__new__` 并不是类方法（classmethod）。它是一个隐式的 staticmethod——哪怕我们在类里没写 `@staticmethod`，Python 也会把它当静态方法对待；它的第一个参数习惯上叫 cls，指的是正在被实例化的那个类，但这只是约定，不是类方法那种自动绑定。在使用类创建对象的时候，Python 会首先调用类中的 `__new__` 方法，然后才去调用对象的构造函数 `__init__` 。大部分程序中，我们都是需要对新的对象进行初始化，所以会使用 `__init__` 方法。但在某些情况下，我们可能需要更多地控制对象的创建过程，这时 `__new__` 就派上了用场。`__new__` 方法负责创建（并返回）类的新实例。它必须返回一个实例；如果返回的不是这个类（或其子类）的实例，`__init__` 就不会被调用。

以下是 `__new__` 的一些典型用法：

#### 实现单例模式

单例模式（Singleton Pattern）意味着一个类只能创建一个实例。这时候，我们可以利用 `__new__` 检查是否已经存在一个实例。如果不存在，创建一个；如果存在，就直接返回已存在的实例：

```python
class Singleton:
    _instance = None   # 用于记录已创建的对象

    def __new__(cls):
        if not cls._instance:
            cls._instance = super().__new__(cls)
        return cls._instance

s1 = Singleton()
s2 = Singleton()       # s2 不是一个新对象，它指向了已有的对象

print(s1 == s2)        # 输出: True
```

在上面的程序中，它通过调用 `super().__new__(cls)` 来创建新对象，也就是调用了父类的 `__new__` 方法，并把 cls 传进去，造出来的才是一个 Singleton 实例。注意不能图省事直接返回一个裸的 `object()`：那样得到的对象根本不是 Singleton 的实例，没有 Singleton 的属性和方法，效果完全不同；而且因为返回的不是 Singleton 实例，`__init__` 也不会被调用。在有继承关系的复杂情况下，调用父类中相应的方法更是必须的，我们需要与父类的行为保持一致。所以最好是养成习惯，无论一个类是否有父类，在程序中，都一致使用 super() 函数去调用父类相应方法完成所需功能。

这个单例写法还有两个要提醒的坑。其一，每次调用 `Singleton()`，只要 `__new__` 返回的是 Singleton 实例，`__init__` 就会再跑一遍——如果 `__init__` 里有初始化逻辑，第二次调用可能会把已有状态重置掉，需要自己加防护（比如用一个标志位保证只初始化一次）。其二，它不是线程安全的：两个线程同时第一次调用时，可能都看到 `_instance` 为 None、各自造出一个实例；在 free-threaded（无 GIL）的 Python 里，这种竞态更容易真的发生。多线程场景下请加锁，或者干脆用模块级单例、类装饰器等更稳妥的办法。

#### 创建不可变对象

例如，我们想创建一个扩展的元组（tuple）类型，可以通过 `__new__` 来定制对象的创建过程。

```python
class ExtendedTuple(tuple):  # 继承
    def __new__(cls, *args):
        new_args = (x*2 for x in args)
        return super().__new__(cls, new_args)

t = ExtendedTuple(1, 2, 3)
print(t)  # 输出: (2, 4, 6)
```

由于 tuple 是不可变类型，其内容必须在创建实例时就确定，不能再改，因此 `__new__` 方法是创建自定义不可变类型实例的地方。在上面的例子中，我们使用 `__new__` 为元组中的每个元素乘以 2，并传递新的参数给 tuple 的构造函数。

### 自定义元类

元类定义了类的行为，就像类定义了实例的行为一样。自定义元类主要用于类的自定义创建和修改。自定义元类通常用于高级用途，比如拦截类的创建、修改类的定义、自动化某些处理流程或实现特定的模式。例如，我们可以使用元类实现在一个项目中，创建类的时候，都自动添加某些方法或属性，或确保所有的类都遵循某种特定模式。

自定义元类通常继承 type 类，并通常需要重写它的 `__new__` 或 `__init__` 方法。

```python
# 定义元类
class MyMeta(type):
    def __new__(cls, name, bases, dct):
        # 注意：如果不加 staticmethod，它会变成普通的实例方法
        # 这里我们将元类中定义的函数，作为静态方法添加到新类中
        dct["new_class_method"] = staticmethod(cls.class_method) 
        return super().__new__(cls, name, bases, dct)

    @staticmethod
    def class_method():
        print("这是一个新的静态方法")

# 使用自定义元类
class MyClass(metaclass=MyMeta):
    pass

# 测试： 新的类中已经有了自动添加的方法
MyClass.new_class_method()  # 输出: 这是一个新的静态方法
```

上面是一个简单的自定义元类示例，该元类会在创建新类时自动添加一个新的类方法。在用户自定义类时，可以通过 metaclass 关键字指定使用的元类。

### 何时使用元类

先说劝退的话：绝大多数想用元类解决的问题，用更简单的工具就能解决，而且代码好懂得多。动手写元类之前，请先按这个顺序想一遍：

* 只是想给一个类添点属性、改点行为，或者包装它？用前面讲的类装饰器就够了。
* 想在每个子类被定义时做点事——比如校验子类有没有写全必需的属性、把子类自动注册进一张表？用 `__init_subclass__`：在父类里定义这个方法，每当有人继承这个父类，Python 就会自动调用它。注册、校验这类需求，十有八九它就够了。
* 只有当你需要控制“类本身是怎么被造出来的”——比如改变类对象的类型、拦截类命名空间的创建、让类本身表现出特殊行为（像 ORM 里 `Model.objects` 那种挂在类上的查询入口）——才轮到元类出场。

换句话说，元类是最后手段，不是第一选择。它常用于以下场景：

* 控制类的创建：可以在类创建过程中拦截类的定义，对其进行修改或验证。或者确保子类遵循某些约定或模式。（先看看 `__init_subclass__` 能不能做。）
* 注册类：在类创建时自动注册类，例如在某个注册表中添加类引用。（同样，先看看 `__init_subclass__`。）
* 代码自动生成，自动添加属性或方法：就像上面示例中那样，可以自动向类添加属性或方法。（先看看类装饰器。）
* 实现特定的编程模式：例如单例模式、工厂模式等。（单例用模块或装饰器往往更简单。）

元类的缺点也很明显：它增加了代码的复杂性，在大多数情况下可能并不必要，还会让继承它的人被迫传染上同一个元类，多个元类相遇时甚至会直接冲突。只有在需要深入控制类的行为、且上面的简单办法都够不着时才需要考虑使用元类。元类的使用可能会使代码更难理解，所以要确保提供充分的文档说明。
