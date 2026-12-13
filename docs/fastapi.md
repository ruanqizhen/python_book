# Web 开发和 FastAPI

在 Pythora 星球上，除了在云台之上论道代码禅意，居民们歇脚、交流最频繁的去处，莫过于遍布星球的“客栈”（Inns）。客栈不仅提供恢复内力（算力）的补给，更是收集、分发江湖情报的核心枢纽。

在计算机网络的世界中，这样的“客栈”便是 Web 服务器。当客户端（犹如一位游历的侠客）向服务器发出请求（获取情报、预订客房）时，服务器的后端程序便会处理这些请求并给出响应。

在 Python 的 Web 开发领域，早有 Django（大而全的重型框架）与 Flask（轻巧灵活的微框架）两座大山。然而近年来，FastAPI 凭借其卓越的性能、优雅的语法，以及对类型提示（Type Hints）和异步编程（async/await）的深度原生支持，迅速跻身主流。

本章我们将一起使用 FastAPI 搭建一个“侠客客栈”情报管理系统，亲身体验现代 Web 开发的机制与魅力。


## 为什么选择 FastAPI？

FastAPI 之所以备受青睐，主要归功于以下几个核心特性：

* **性能足够快**：基于 Starlette 和 Pydantic 构建，在 Python Web 框架里属于快的那一档。实事求是地说，它快不过 Go 这类编译型语言的框架，裸跑 Starlette 也比它略快一点；但绝大多数 Web 服务的瓶颈在数据库和网络 I/O，不在框架本身，FastAPI 的速度完全够用，不必为性能焦虑。
* **原生支持类型提示**：我们在[数据与变量](./variable)一节中介绍过的类型提示，在 FastAPI 中被发扬光大。它不仅能为开发者提供代码自动补全，还能在程序运行时实现严格的数据自动校验。
* **自动生成文档**：只需编写基本的路由代码，FastAPI 就会在后台自动生成符合 OpenAPI 标准的交互式接口文档（Swagger UI）。
* **原生支持异步**：全面支持使用 `async def` 定义路由，能够完美配合[异步编程](./asyncio)机制，轻松应对高并发场景。



## 安装与“客栈开张”

在开始编写代码前，我们需要在本地环境中安装 FastAPI。官方现行推荐的装法是带上 standard 附加组件，它会一并装好 ASGI 服务器 uvicorn、命令行工具等常用配件：

```bash
pip install "fastapi[standard]"

```

安装完成后，在工作目录下创建一个名为 `main.py` 的文件，编写客栈的基础程序：

```python
from fastapi import FastAPI

# 创建一个 FastAPI 客栈实例
app = FastAPI(title="Pythora 侠客客栈情报系统")

# 定义一个路由：当客户端访问根路径 '/' 时，执行该函数
@app.get("/")
def read_root():
    return {"message": "欢迎来到 Pythora 侠客客栈！酒已温好，客官里面请。"}

```

### 启动服务器

在命令行终端中运行以下命令以启动服务器：

```bash
fastapi dev main.py

```

这是 FastAPI 自带的开发命令：它会在后台启动 uvicorn 服务器并开启热重载，修改并保存代码后服务器自动重新加载，无需手动重启。老教程里常见的 `uvicorn main:app --reload` 写法依然有效（`main:app` 表示运行 `main.py` 文件中的 `app` 实例），两种方式选一种即可；正式部署时则用 `fastapi run` 或直接用 uvicorn 并关掉热重载。

运行后，终端会输出类似下面的状态信息：

```text
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)

```

此时打开浏览器，访问 `http://127.0.0.1:8000`，即可看到服务器返回的 JSON 格式问候语：

```json
{"message": "欢迎来到 Pythora 侠客客栈！酒已温好，客官里面请。"}

```



## 自动生成 API 文档

在传统的 Web 开发流程中，编写和维护 API 接口文档是一项繁琐的工作。而在 FastAPI 中，这一过程是完全自动化的。

保持服务器处于运行状态，在浏览器中访问 `http://127.0.0.1:8000/docs`。

你会看到一个由 Swagger UI 驱动的交互式网页。在这里，不仅可以清晰地查阅系统提供的所有接口及其参数说明，还可以直接点击 “Try it out” 并执行（Execute）来实时测试这些接口。



## 路由参数与类型校验

为了处理具体的业务逻辑，我们需要定义能够接收参数的路由。例如，定义一个查询特定侠客情报的接口。

FastAPI 允许将 Python 的类型提示直接应用于路由函数的参数中，框架会自动处理数据提取与类型转换：

```python
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Pythora 侠客客栈情报系统")

# 模拟的江湖情报数据库
KNIGHTS_DB = {
    "西门吹雪": {"power": 100, "skill": "一剑西来", "state": "生龙活虎"},
    "叶孤城": {"power": 95, "skill": "天外飞仙", "state": "重伤倒地"},
}

# 路径参数 {name} 会自动映射到函数签名中的 name 参数
@app.get("/knights/{name}")
def get_knight_info(name: str):
    if name not in KNIGHTS_DB:
        # 如果数据库中无此记录，抛出 HTTP 404 异常
        raise HTTPException(status_code=404, detail="江湖上未曾听闻此人名号")
    
    # 字典数据会被 FastAPI 自动转换为 JSON 格式返回
    return {"name": name, "info": KNIGHTS_DB[name]}

```

如果定义的参数具有特定的数据类型，FastAPI 会在接收请求时自动进行严格校验。例如，获取特定排名的查询接口：

```python
@app.get("/knights/rank/{rank}")
def get_knight_by_rank(rank: int):
    return {"message": f"正在查询江湖风云榜第 {rank} 名的侠客..."}

```

* 当访问 `http://127.0.0.1:8000/knights/rank/3` 时，程序正常执行，`rank` 参数被自动转换为整数 `3`。
* 如果访问 `http://127.0.0.1:8000/knights/rank/abc`（试图传入非整数值），FastAPI 会在进入函数逻辑前直接拦截该请求，并返回 HTTP 422（Unprocessable Entity）错误，清楚地告知客户端类型解析失败的原因：

```json
{
  "detail": [
    {
      "type": "int_parsing",
      "loc": ["path", "rank"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "abc"
    }
  ]
}

```


## 请求体与 Pydantic 数据模型

当客户端需要向服务器提交复杂的结构化数据（通常使用 HTTP POST 请求）时，例如上报一条最新的江湖情报，我们需要定义请求体的数据结构。

FastAPI 深度集成了 **Pydantic** 库，用于定义数据模型。Pydantic 模型与之前介绍过的 [数据类（@dataclass）](./class) 类似，均依赖类型提示声明字段，但 Pydantic 提供了更为强大的数据运行时校验机制。

```python
from typing import Annotated

from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="Pythora 侠客客栈情报系统")

# 定义情报数据模型。现代写法把约束放进 Annotated 里，
# 类型本身一目了然，Field 只负责补充校验规则和文档说明
class IntelligenceReport(BaseModel):
    reporter: Annotated[str, Field(title="上报者", description="提交情报的侠客名号")]
    target: Annotated[str, Field(title="目标人物", description="被调查的人物名号")]
    secret_level: Annotated[int, Field(ge=1, le=5, description="机密等级 (1-5)")] = 1
    content: Annotated[str, Field(description="具体的江湖机密内容")]

@app.post("/reports/")
def create_report(report: IntelligenceReport):
    # FastAPI 会自动将传入的 JSON 数据转换为 IntelligenceReport 实例
    # 并在转换过程中完成所有约束条件的验证
    
    print(f"收到来自【{report.reporter}】的情报！")
    print(f"目标人物：{report.target}，机密等级：{report.secret_level}")
    
    # 此处省略保存至数据库的具体逻辑
    return {"status": "情报已秘密存档", "received_data": report}

```

在上述代码中，`Field(ge=1, le=5)` 强制规定了 `secret_level` 字段的有效范围必须在 1 到 5 之间（老教程里的 `Field(...)` 是 Pydantic v1 时代的写法，FastAPI 现在只支持 Pydantic v2，新代码请用上面的 Annotated 形式）。此时若刷新 `/docs` 文档，可以直观地看到 FastAPI 已经为该 POST 接口生成了对应的输入表单，并将数据模型的字段属性、约束条件等完整地呈现出来。

请求体有模型，响应体也应该有：给路由加上返回类型注解（或 `response_model=` 参数），FastAPI 就会按模型过滤和校验返回的数据，多余的字段不会被泄露出去，文档里也会写清响应长什么样。这是现代 FastAPI 的核心卖点之一，不要只给请求建模、让响应裸奔。


## 现代 FastAPI 的另外三件套：依赖注入、lifespan 与测试

只会写路由，还算不上会用 FastAPI。下面三样东西是实际项目里天天用的核心机制。

**依赖注入（Depends）** 把“每个接口都要做的事”抽出来复用，比如校验令牌、拿数据库连接、解析分页参数。依赖就是一个普通函数，路由把它声明为参数，FastAPI 负责在请求进来时先调用它、把结果喂进来：

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()

def verify_token(x_token: Annotated[str, Header()]) -> str:
    if x_token != "secret-token":
        raise HTTPException(status_code=401, detail="令牌不对，客栈不接待")
    return x_token

@app.get("/secret-intelligence")
def secret_intelligence(token: Annotated[str, Depends(verify_token)]):
    return {"message": "令牌通过，情报在此。"}
```

**lifespan** 管理应用的启动与关闭：连接数据库、加载模型这类“开张时做一次、打烊时收尾”的事，写在一个异步上下文管理器里。老教程里的 `@app.on_event("startup")` 已经弃用，不要再用：

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # 开张：建立连接、预热缓存
    print("客栈开张，酒已温好。")
    yield
    # 打烊：释放连接
    print("客栈打烊，明日再会。")

app = FastAPI(lifespan=lifespan)
```

**TestClient** 让你不用真的启动服务器，就能像发 HTTP 请求一样测试接口，写单元测试时极其方便：

```python
from fastapi.testclient import TestClient

client = TestClient(app)

def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert "欢迎" in response.json()["message"]
```

## 异步路由与高并发处理

如同我们在[多线程](./multithread)和[异步编程](./asyncio)章节中所讨论的，在默认的带 GIL 构建下，Python 处理 I/O 密集型高并发任务时，异步编程往往是更优的选择（free-threaded 构建普及之后这笔账会有所变化，但 async 对 I/O 密集场景的优势依然成立）。反过来，CPU 密集的计算塞进 async 路由只会堵住事件循环，那种活儿应该交给多进程或任务队列。

FastAPI 原生支持异步路由。如果业务逻辑中涉及耗时的外部网络通信或数据库查询，可以直接使用 `async def` 定义路由，释放底层事件循环，从而极大提升系统的并发处理能力：

```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

# 模拟一个耗时的外部查询任务
async def fetch_remote_intelligence(target: str):
    # 使用 asyncio.sleep 模拟非阻塞的 I/O 等待
    await asyncio.sleep(2)  
    return f"【{target}】目前正在大理城内饮酒..."

@app.get("/intelligence/async/{target}")
async def get_async_intelligence(target: str):
    # 异步等待查询结果
    result = await fetch_remote_intelligence(target)
    return {"target": target, "intelligence": result}

```

在这种异步架构下，即便面临大量的并发请求，服务器也不会因为单次耗时任务（如模拟的 `sleep(2)`）而阻塞其他请求的处理。


## 总结

利用 FastAPI，我们可以用极其精简的代码构建出具备自动参数校验、自动生成文档、复杂数据模型验证以及异步并发能力的现代 Web 后端服务。它不仅降低了 API 开发的门槛，同时也完全具备支撑复杂系统架构的能力。
