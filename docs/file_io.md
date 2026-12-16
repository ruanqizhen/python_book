# 文件读写

程序中的数据在程序运行结束就会消失。那些需要在多次运行程序之间保持记录的数据（比如配置状态，用户信息等），或者是在程序结束后，依然可以使用的数据（比如计算结果等），都需要保存成文件。文件读写通常要先打开一个文件，进行读写操作，然后关闭文件。

## 打开关闭

### 打开文件

Python 使用 open() 函数来打开文件。该函数接收两个主要参数：文件路径和打开模式：

```python
file = open("filename.txt", "r")
```

上面示例程序中的打开模式 "r" 表示文件是以只读（只可以读取，不能改变）模式打开的。常见的文件打开模式有：

* "r": 只读模式。这是默认模式。
* "w": 写入模式，如果文件已经存在，则清空内容后写入数据；否则创建一个新文件。
* "a": 追加模式，如果文件存在，数据将被追加到文件末尾；否则创建新文件。
* "b": 二进制模式，表示文件中的数据是二进制字节数据。它需要与其他模式结合使用，如 "rb" 或 "wb"。
* "t": 文本模式，这是默认模式，通常省略不写，写出来只是为了强调，如 "rt"。
* "+": 读写模式，与其它模式组合使用，如 "r+" 表示可读可写（文件须存在），"w+" 表示可读可写并先清空文件。
* "x": 排他模式，表示文件不能预先存在。只有当文件不存在时，才会创建新文件并打开。

文本模式下还有两个常用参数：`encoding` 指定编码（见下文），`errors` 指定遇到无法解码的字节时怎么办。默认 `errors="strict"` 会直接报错；处理来源不可靠的文本时可以写 `errors="replace"`，把坏字节替换成 `�`，或 `errors="ignore"` 直接跳过。例如 `open("data.txt", encoding="utf-8", errors="replace")`。

### 关闭文件

打开的文件可以使用 close() 方法关闭：

```python
file.close()
```

打开的文件必须被关闭，这是非常重要的一个步骤。特别是在写入文件时，关闭文件可以确保所有缓冲的数据被正确写入磁盘。不关闭文件可能导致数据写入不完全或损坏。即便是在只读的情况下，访问文件后也必须关闭，否则：一是可能会影响程序其它部分，或其它程序使用该文件，因为文件被打开时可能会被锁住，不允许其它[线程或进程](multithread#进程和线程)访问，以防止数据错误；二是，每个进程能打开的文件数量是有限的，如果打开的文件都不关闭，程序可能就无法再打开新的文件了。

### with 语句

with 语句是 Python 用来简化资源管理的，例如文件读写、网络连接、数据库连接等。

使用 with 语句的基本结构如下：

```python
with expression as variable:
    # do something with the variable
```

with 语句最常见的用途是打开文件，确保在操作完成后文件被正确关闭，而不必显式调用 close() 方法。with 代码块中的代码无论是否发生了异常，使用 with 语句打开的资源都会被正确清理和关闭。

使用 with 语句进行文件操作如下：

```python
with open('myfile.txt', 'w') as file:
    file.write('Hello, world!')
# 文件自动关闭，无需显式调用 file.close()
```

在上面的示例中，无论 file.write() 方法是否引发异常，文件都会在 with 块结束时自动关闭。

## 读取文件

### 文本文件

最基本的文件读取，只需要打开文件，然后使用文件对象的 read() 方法来读取文件内容：

```python
with open('sample.txt', 'r') as file:
    content = file.read()
print(content)
```

这里，'sample.txt' 是要读取的文件的名称。如果只有文件名，要确保该文件与 Python 程序在同一文件夹下，否则可以使用全路径。'r' 表示只读模式的文本文件，在这种模式下，read() 方法读取并返回文件的全部内容，返回的数据是一个字符串。

### 逐行读取文件

如果只想从文本文件中读取一行，可以使用 readline 方法，比如：

```python
# 打开文件
with open('example.txt', 'r') as file:
    # 读取第一行
    first_line = file.readline()

# 输出读取的内容
print(first_line)
```

对于多数的文本文件，我们一般会希望一行一行的读取文件中所有的内容。最常用的方式是使用 for 循环，当迭代一个文件对象时，Python 会默认地逐行读取文件：

```python
with open('filename.txt', 'r') as file:
    for line in file:
        print(line)
```

文本文件的每行的末尾通常都会有一个换行符。Linux 格式的文本文件用 `\n` 作为换行符，Windows 格式的文本文件用 `\r\n` 换行。如果不希望输出时有额外的空行，可以使用字符串的 strip() 方法移除它：

```python
print(line.strip())
```


### 二进制文件

读取二进制文件与读取文本文件非常类似，只是在打开文件时需要使用 'rb' （读取二进制）模式。读取二进制文件时， read() 函数返回的数据类型是[字节序列](string#字节序列)，而不是字符串。

二进制文件不存在行的概念，对于大文件，我们通常会一块一块的读取。比如，可每次读取文件的 1024 个字节，处理完之后，在读入接下来的 1024 个字节，直到文件结束。这只需给 read() 函数传递一个表示字节数量的参数即可，程序如下：

```python
chunk_size = 1024  # 每次读取 1024 字节

with open('filename.bin', 'rb') as file:
    chunk = file.read(chunk_size)
    while chunk:
        # 处理每一次读取的 chunk ......
        print(chunk)
        
        chunk = file.read(chunk_size)   # 读取下一块
```

当需要处理大型文件或者希望控制内存使用量时，这种方法特别有用，因为这种方法只需要每次加载文件的一小部分到内存中。

### 移动文件指针

读者可能已经发现了，在上面的示例中，每次调用 file.read(chunk_size)，它都会自动返回文件后续的数据。这是因为在，在打开一个文件并开始读取或写入时，文件对象维护了一个“指针”或叫做“文件位置”的数据表示当前在读写文件的哪个位置。通常，刚打开文件时这个指针在文件的开头，但我们可以通过移动它来访问文件的不同部分。这对于大文件操作、随机访问文件或者访问特定格式的文件时，是非常有用的。

我们可以使用 tell() 方法返回文件的当前位置，然后使用 seek() 方法用于移动文件指针。seek() 方法接受两个参数：

- offset： 表示要移动的字节数。可以是正数（向文件尾方向移动）或负数（向文件头方向移动）
- whence（可选）： 设定基准点，表示从哪里开始移动。它可以是以下三种值之一： os.SEEK_SET 或 0 表示从文件开头开始（默认值）； os.SEEK_CUR 或 1 表示从当前位置开始；os.SEEK_END 或 2 表示从文件末尾开始。

示例：

```python
with open('sample.txt', 'r') as file:
    position = file.tell()
    print(f"当前文件位置： {position}")
    
with open('sample.txt', 'rb') as file:
    # 从当前位置向后移动5个字节
    file.seek(5, 1)
    
    # 从文件末尾向前移动5个字节
    file.seek(-5, 2)
    
    # 移动到文件的第10个字节位置
    file.seek(10)
    
    # 因为文件指针被指向了文件的第10个字节位置，
    # 下面的 read 方法会读取文件第10个字节的数据
    file.read(1)
```

注意： seek() 方法主要用于二进制模式（'rb', 'wb' 等）。 在文本模式（'r', 'w'）下，由于字符编码长度不固定的原因，seek() 操作受到严格限制。通常只允许：
- seek(0)：回到文件开头。
- seek(offset)：跳转到由 tell() 方法返回的某个特定位置。

试图在文本模式下使用相对偏移（如 `file.seek(5, 1)`）通常会引发异常。因此，如果需要自由移动文件指针，请务必使用二进制模式打开文件。

## 写入文件

写入文件与读取文件的方式非常类似，通常使用文件对象的 write() 方法写入数据：

```python
with open('sample.txt', 'w') as file:
    chars_written = file.write("Hello, World!")
    print(f"Wrote {chars_written} characters to the file.")
```

同样可以使用循环写入多行文件，但是需要确保每一行一定是以 `\n` 结尾：

```python
lines = ["Line 1", "Line 2", "Line 3"]

with open('sample.txt', 'w') as file:
    for line in lines:
        file.write(line)
        file.write('\n')
```

写入二进制数据的方法也类似，使用 'wb' 模式：

```python
# 二进制数据  
data = b'\x00\x01\x02\x03\x04\x05'  
  
# 打开一个文件用于写入二进制数据  
with open('binary_file.bin', 'wb') as f:  
    f.write(data)
```

文本文字有不同的编码方式，参考[字符串和字节之间的转换](string#字符串和字节之间的转换)。有时候，读写文本文件需要考虑编码格式：

**Python 3.15 变化**：从 3.15 起，`open()` 不写 `encoding` 参数时，在所有平台默认使用 UTF-8，不再跟随系统 locale（以前在中文 Windows 上默认是 GBK，省略参数容易产生乱码）。“尽量显式指定编码”依然是好习惯，但理由变了：现在是为了表达意图；如果确实想要以前那种跟随系统的行为，可以写 `encoding="locale"`。

```python
# 要写入的内容
text = "你好，世界"

# 以 GBK 编码写入文件
with open('example_gbk.txt', 'w', encoding='gbk') as file:
    file.write(text)
    
# 打开一个以 GBK 编码的文本文件
with open('example_gbk.txt', 'r', encoding='gbk') as file:
    content = file.read()
    print(content)    
```

## 数据转换成字节序列

之前，我们介绍了字符串和字节之间的转换。但是在使用二进制文件时，最主要的目的不是保存字符串，而是其它类型的数据，比如整数，列表等等。二进制文件读入时，一般都是以字节序列类型返回的，这就需要我们能够清楚知道，如何在字节序列与其它类型的数据之间进行转换。

### 整数与字节序列

整数可以通过使用 int.to_bytes(length, byteorder) 方法转换为字节序列，而字节序列可以通过使用 int.from_bytes(bytes, byteorder) 方法转换回整数。

```python
# 整数转换为字节序列
num = 0x01020304
byte_seq = num.to_bytes(4, 'big')  # 使用大端字节序
print(byte_seq)                    # 输出: b'\x01\x02\x03\x04'

# 字节序列转换回整数
num_from_bytes = int.from_bytes(byte_seq, 'big')
print(num_from_bytes)              # 输出: 16909060
```

转换负数时要加上 `signed=True` 参数，`to_bytes` 和 `from_bytes` 两边都要加：`(-1).to_bytes(2, 'little', signed=True)` 得到 `b'\xff\xff'`，再用 `int.from_bytes(b'\xff\xff', 'little', signed=True)` 转回 -1。不加 `signed=True` 时，负数无法转换会报错，正数则会被当作无符号数解读。

转换过程中的字节序，大端（Big Endian）和小端（Little Endian），对于数字类型非常重要，转换和逆转换时要使用相同的字节序。大端和小端这两个名字来自小说《格列佛游记》。小说中的一个国家分成两派，一派认为扒鸡蛋壳，应该先敲碎鸡蛋的大头，被称为“大端派”；另一派认为，应该敲小头，被称为“小端派”。在计算机科学中，大端和小端用于描述字节序，也就是数据在内存中如何存储：

* 在大端模式中，字节的存储是从最高有效字节（MSB）到最低有效字节（LSB）的顺序。也就是低地址位存高位数据。例如，数字 `0x12345678` 在内存中的存储顺序为 `12 34 56 78`。
* 在小端模式中，字节的存储是从最低有效字节（LSB）到最高有效字节（MSB）的顺序，也就是高地址位存高位数据。同样的数字 `0x12345678` 在内存中的存储顺序为 `78 56 34 12`。

目前，主流 CPU 在处理数据的时候，都是按照“小端”顺序处理数据的，也就是高位数据保存在内存的高地址中；但是网络传输协议却大多是采用的“大端”，也就是高位数据保存在内存的低地址中。这两种设置没有明显的优劣之分，只要保证读写时采用一致的设置即可。


### 浮点数与字节序列

更复杂的数字，比如浮点数和字节序列之间，可以通过使用 struct 模块中的 pack() 和 unpack() 函数进行转换。

```python
import struct

# 浮点数转换为字节序列
num = 3.14159
byte_seq = struct.pack('f', num)
print(byte_seq)        # 输出类似于 b'\xd0\x0fI@'

# 字节序列转换回浮点数
num_from_bytes = struct.unpack('f', byte_seq)[0]
print(num_from_bytes)  # 输出: 3.141590118408203（单精度浮点数无法精确表示 3.14159）
```
pack() 和 unpack() 函数在使用时需要一个格式字符串，这个格式字符串指定了如何解读和构造字节序列。常用格式包括：

* i: 32 位整数
* I: 32 位无符号整数
* h: 16 位整数
* H: 16 位无符号整数
* f: 单精度浮点数
* d: 双精度浮点数
* c: 字符
* s: 字符串（后跟长度）

pack() 和 unpack() 函数可以一次转换多个数据，比如：

```python
import struct

packed_data = struct.pack('I d', 12345, 3.141592654)

unpacked_data = struct.unpack('I d', packed_data)

print(unpacked_data)  # 输出： (12345, 3.141592654)
```

但这里藏着一个坑：格式字符串不写前缀时，struct 使用本机的字节序和**对齐**规则。上面的 `'I d'` 中，I 占 4 字节，d 占 8 字节并要求 8 字节对齐，于是中间被塞进 4 字节填充，总共占 16 字节，而不是直觉上的 12 字节。换一台机器，对齐规则还可能不同。只要数据要写入文件或通过网络传输，就必须在格式字符串前加字节序前缀，明确约定布局：`<` 表示小端、标准大小、无对齐填充，`>` 表示大端、标准大小、无对齐填充，`=` 表示本机字节序但标准大小，`@` 是默认的本机对齐方式。

```python
import struct

print(struct.calcsize('I d'))    # 输出： 16，本机对齐，中间有 4 字节填充
print(struct.calcsize('<Id'))    # 输出： 12，小端、无填充，4 + 8

packed_data = struct.pack('<Id', 12345, 3.141592654)
print(struct.unpack('<Id', packed_data))  # 输出： (12345, 3.141592654)
```

记住：凡是跨机器、跨程序交换的二进制数据，格式字符串一律带 `<` 或 `>` 前缀。

### 复杂数据类型与字节序列

更复杂的类型，比如列表、元组、字典等通常包含多个数据项。要将它们转换为字节序列，需要序列化这些数据。数据序列化也被称为数据平化，是指把原本结构化的，有多个层次的数据，转换为单一层次的一段连续的数据。这主要是为了便于在内存或硬盘设备中 存储数据，以及通过网络传输数据。序列化可以以多种方式实现，常见的被把数据转换成 JSON、XML等格式。 在 Web 开发中，JSON 是一种非常流行的轻量级数据交换格式，用于序列化和传输数据。

数据也可序列化为二进制格式，在 Python 中，可以使用内置的 pickle 模块来序列化和反序列化数据：

```python
import pickle

# 列表转换为字节序列
my_list = [1, 2, 3, 'Hello', True]
byte_seq = pickle.dumps(my_list)
print(byte_seq)         # 输出: 一串代表序列化列表的字节

# 字节序列转换回列表
list_from_bytes = pickle.loads(byte_seq)
print(list_from_bytes)  # 输出: [1, 2, 3, 'Hello', True]
```

安全警告： pickle 模块并不安全。千万不要对来自不可信来源（如网络下载、用户上传）的数据进行 pickle.loads() 操作。攻击者可以构造恶意的 pickle 数据，在反序列化时执行任意系统命令。对于需要跨语言或跨网络传输的数据，推荐使用 JSON 格式，它是安全且通用的。

例如：

```python
import json

data = {"name": "小明", "age": 25, "is_student": True}

# 序列化：将字典转换为 JSON 字符串并写入文件
with open('data.json', 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False)

# 反序列化：从文件中读取 JSON
with open('data.json', 'r', encoding='utf-8') as f:
    read_data = json.load(f)
```

上面 `json.dump` 的 `ensure_ascii=False` 表示中文按原样写入；不写这个参数时（默认 True），中文会被转义成 `\u5c0f\u660e` 这样的形式，文件虽然合法，但人没法直接读。再加上 `indent=2`，输出会带缩进分行排版，适合人看的配置文件；不加 indent 则输出成紧凑的一行，适合机器传输：

```python
text = json.dumps(data, ensure_ascii=False, indent=2)
print(text)
# 输出:
# {
#   "name": "小明",
#   "age": 25,
#   "is_student": true
# }
```

`json.dumps`/`json.loads` 处理字符串，`json.dump`/`json.load` 处理文件对象，两对函数的参数基本相同。

### CSV 文件

表格数据常用 CSV 格式保存（Excel、数据库导出等）。不要自己用逗号拼接或拆分字符串，因为字段内容里可能就含有逗号、引号和换行。用标准库的 csv 模块读写，它会正确处理这些转义：

```python
import csv

# 写入：注意 newline='' 不能省
with open('scores.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(['姓名', '成绩'])
    writer.writerow(['张三', 90])
    writer.writerow(['李四', 85])

# 读取
with open('scores.csv', newline='', encoding='utf-8') as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)   # 每行是一个字符串列表，如 ['张三', '90']
```

打开 CSV 文件时必须写 `newline=''`，这是 csv 模块文档明确要求的一点：把换行处理完全交给 csv 模块，否则在 Windows 上写出的文件会出现多余的空行，读到含换行的字段时也会出错。另外注意，读回来的每个字段都是字符串，数字需要自己用 `int()`、`float()` 转换。如果文件带表头，还可以用 `csv.DictReader`/`csv.DictWriter` 按列名读写，更不容易写错列。

### TOML 配置文件

现代 Python 项目的配置文件常用 TOML 格式（比如前面[模块](module)一章提到的 `pyproject.toml`）。从 Python 3.11 起，标准库自带 `tomllib` 可以读取 TOML，注意它只读不写，且必须以**二进制模式**打开文件：

```python
import tomllib

with open('pyproject.toml', 'rb') as f:   # 必须是 'rb'，不能是 'r'
    config = tomllib.load(f)

print(config['project']['name'])
```

解析结果就是普通的字典和列表，用法与 JSON 读出来的数据一样。

## 处理文件异常

文件读写过程中是非常容易出现各种错误的，比如文件可能不存在、文件没有访问权限、磁盘空间不足、文件格式错误等等。这些错误可能会直接影响到程序的运行效果，甚至会导致程序的崩溃。因此，在文件读写的过程中，异常处理机制是非常重要的。

```python
try:
    with open('sample.txt', 'r') as file:
        content = file.read()
        print(content)
except FileNotFoundError:
    print("文件不存在！")
except PermissionError:
    print("没有文件访问权限！")
except OSError:
    print("输入输出错误！")
finally:
    print("无论是否发生错误都会运行这里。")
```

在上面的示例中，我们尝试打开一个名为 "sample.txt" 的文件，并读取其中的内容。如果在这个过程中出现了任何错误，我们就会执行相应的异常处理代码。

注意最后一行写的是 `OSError`，这是现代写法。老代码里常见的 `IOError` 是它的别名，两者指的是同一个异常类，新代码统一写 `OSError`。FileNotFoundError、PermissionError 都是 OSError 的子类，所以 except 的顺序要把具体的写在前面、OSError 兜底写在最后。


## 内存文件

相比内存，硬盘读写速度慢很多。我们会需要在内存中创建一个文件对象，这个文件对象的访问方式与硬盘上的文件完全一样，唯一不同是它处于内存而不是硬盘，这样读写速度就会非常快。Python 通过 io 模块中的 BytesIO 和 StringIO 类来创建和操作内存中的文件对象。StringIO 用于在内存中存储字符串数据的文件对象；BytesIO 用于在内存中存储字节数据的文件对象。

比如，下面使用 StringIO 创建了一个内存文本文件：

```python
import io

# 创建一个内存中的字符串文件对象
output = io.StringIO()

# 写入数据
output.write("你好，")
output.write("这是一个内存中的文件！\n")
output.write("又写了一行。")

# 将文件指针移动到文件开始位置
output.seek(0)

# 读取数据
content = output.read()
print(content)

# 关闭内存文件
output.close()

# 输出：
# 你好，这是一个内存中的文件！
# 又写了一行。
```

下面使用 BytesIO 创建一个内存二进制文件：

```python
import io

# 创建一个内存中的字节文件对象
output = io.BytesIO()

# 写入数据 (需要提供字节数据)
output.write(b"Hello, ")
output.write(b"Here is data in memory.\n")
output.write(b"Another line.")

# 将文件指针移动到文件开始位置
output.seek(0)

# 读取数据
byte_content = output.read()
print(byte_content.decode('utf-8'))

# 关闭内存文件
output.close()
```

这些内存文件对象与常规文件对象在使用上几乎是相同的，但它们只存在于内存中，不会写入到磁盘。这使得它们在需要快速、短暂的文件操作时非常有用，例如解析数据、暂存数据等场景。



## 路径处理

读写文件，必然需要先找到文件，那就离不开处理文件的路径。在 Python 中，处理文件和目录路径的最常用的库是 os.path 和 pathlib。在现代 Python 代码中（Python 3.4+），强烈推荐使用 pathlib，因为它提供了更直观、面向对象的方式来处理路径，且代码可读性更高。os.path 属于较老式的写法，目前主要用于维护旧项目。

以下是常用的路径处理函数和相应的示例：

### 使用 pathlib:

```python
from pathlib import Path

# 创建一个 Path 对象
p = Path('folder/subfolder/file.txt')

# 连接路径
new_path = p.parent / 'another_file.txt'

# 获取路径的绝对路径
abs_path = p.resolve()

# 获取路径的基名（文件名或最后的目录名）
base_name = p.name  # 返回 'file.txt'

# 获取路径的目录名
dir_name = p.parent  # 返回 a Path object: 'folder/subfolder'

# 检查路径是否存在
exists = p.exists()

# 检查路径是否是目录
is_dir = p.is_dir()

# 检查路径是否是文件
is_file = p.is_file()

# 分割路径的目录名和文件名
dir_part, file_part = p.parent, p.name  # 返回 (Path('folder/subfolder'), 'file.txt')

# 文件名各部分
stem = p.stem      # 返回 'file'，不带扩展名的文件名
suffix = p.suffix  # 返回 '.txt'，扩展名（含点）
```

pathlib 还能直接读写整个文件、创建目录、删除文件，一行搞定，不必再自己 open/close：

```python
from pathlib import Path

p = Path('folder/subfolder/file.txt')

p.parent.mkdir(parents=True, exist_ok=True)  # 连同父目录一起创建，已存在也不报错
p.write_text('你好，世界', encoding='utf-8')  # 写入整个文件（覆盖）
content = p.read_text(encoding='utf-8')       # 读出整个文件
print(content)                                # 输出： 你好，世界

p.unlink(missing_ok=True)  # 删除文件；missing_ok=True 表示文件不存在也不报错
```

使用 pathlib 的优势对比：
```python
import os
from pathlib import Path

folder = 'folder'
subfolder = 'subfolder'
# os.path 写法 (旧)
path = os.path.join(folder, subfolder, 'file.txt')
# pathlib 写法 (新) - 支持使用 / 运算符拼接
path = Path(folder) / subfolder / 'file.txt'
```

### 临时文件

在学习或者做实验的时候，常常会需要把数据保存到文件中，但是因为不需要长期保存文件，我们可能会懒得给文件起名，这时候可以让系统把数据保存到系统临时文件夹的临时文件中。这样过后，系统自动清理这些不再需要的文件。Python 使用 tempfile 模块来创建临时文件。以下是一个示例，我们写入一些数据到一个临时文件，并返回其路径：

```python
import tempfile

def write_to_temp_file(data: str) -> str:
    # 创建一个临时文件，该文件在关闭后不会自动删除
    with tempfile.NamedTemporaryFile(delete=False) as temp_file:
        temp_file.write(data.encode('utf-8'))
        return temp_file.name

data = "Hello, Temp World!"
temp_file_path = write_to_temp_file(data)
print(f"Data has been written to: {temp_file_path}")
```

在这个例子中：

使用 tempfile.NamedTemporaryFile 创建了一个临时文件。默认情况下，当临时文件关闭时，它就会被自动删除。如果想保留这个文件，可以设置参数 delete=False。函数返回了临时文件的路径，以后可以使用这个路径来访问或处理该文件。

Python 3.12 起还有一个更细的参数 `delete_on_close`：配合 `delete=True` 使用时，可以让文件在关闭时不立刻删除、而是等到退出 with 块（或垃圾回收）时才删除。典型场景是 Windows 上需要把临时文件的路径传给另一个程序打开——文件还开着的时候别的程序打不开，关掉又被删了，`delete_on_close=False` 正好解决这个两难。

### 查找特定类型的文件

我们有时候会希望得到一个文件夹下，所有符合某个特征的所有文件，比如找出所有的 `*.txt` 文件。pathlib 的 `glob()` 方法用通配符（`*`、`?`、`[]` 等，注意不是正则表达式）匹配文件名，`rglob()` 则递归搜索所有子文件夹：

```python
from pathlib import Path

folder = Path('/path/to/folder')

# 只找当前文件夹下的 .txt 文件
for filepath in folder.glob('*.txt'):
    print(filepath)

# 递归找 folder 及其所有子文件夹中的 .txt 文件
for filepath in folder.rglob('*.txt'):
    print(filepath)

# 找所有以字母 f 开头的文件（递归）
for filepath in folder.rglob('f*'):
    print(filepath)
```

返回的每个结果都是 Path 对象，可以直接接着用 `.read_text()`、`.suffix` 等前面介绍的方法，风格统一。老代码里还会见到用 `os.walk()` 手动遍历目录、或用 `glob` 模块的 `glob.glob()` 查找文件的写法，功能相同，但新代码优先用 pathlib。


### 删除文件

除了创建、读写文件，我们也会需要在适当时候删除一个文件。pathlib 的 `unlink()` 方法就是干这个的：

```python
from pathlib import Path

file_path = Path('/path/to/your/file.txt')

# missing_ok=True：文件不存在也不报错，省去先判断再删除的两步
file_path.unlink(missing_ok=True)
```

老代码里常见的 `os.remove()` 功能相同，但要先用 `os.path.exists()` 判断文件是否存在，否则会报错；新代码优先用 pathlib 的写法。删除空目录用 `rmdir()`，递归删除整个目录树用标准库 `shutil.rmtree()`，删除前务必确认路径无误。


