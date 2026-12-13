# 调用 AI 大模型

在 Pythora 星球上，虽然居民们可以通过编写 Python 代码来驱使万物，但有时候，他们也会遇到一些需要极其庞大知识储备或复杂逻辑推理才能解决的难题。每当这时，他们便会向居住在云端的“超级心智”——大语言模型（Large Language Model, LLM）寻求帮助。

在现实世界中，Python 是与这些 AI 大模型沟通最天然、最便捷的语言。目前市面上最强大的 AI 大模型（如国外的 OpenAI ChatGPT，国内的 DeepSeek、通义千问等）都提供了 API（应用程序编程接口）。通过 API，我们可以让 Python 程序自动把问题发送给 AI，并接收 AI 的回答，从而将 AI 的大脑无缝接入到我们自己的应用程序中。

本章我们将以行业的标杆 **OpenAI** 和近期备受瞩目的国产开源之光 **DeepSeek** 为例，简要讲解如何使用 Python 调用 AI API。如果想要更深入学习 AI 编程，可以参考这本书[《重构程序员》](https://cocode.qizhen.xyz/)。

## 准备工作：通行令牌（API Key）

要与云端的 AI 通信，首先需要证明你的身份。各个 AI 提供商都会为你生成一串由字母和数字组成的乱码，这就是 **API Key**（密钥）。它就像是进入云端宝库的通行令牌。

获取通行令牌的方法很简单：

1. 前往 OpenAI 或 DeepSeek 的官方开发者平台注册账号。
2. 找到“API Keys”菜单，点击“创建新的 API Key”。
3. 复制这串字符并妥善保存。**注意：API Key 相当于你的银行卡密码，绝不能把它直接写在代码里并上传到公开的网络上（如 GitHub）！** 否则别人就可以盗用你的额度。

### 环境变量与 python-dotenv

为了安全地存放 API Key，Pythora 星球的法师们通常会把它写在一个隐藏的 `.env` 文件中，并通过 Python 的环境变量来读取。

首先，在你的终端中安装 `python-dotenv` 库：

```bash
pip install python-dotenv

```

然后，在你的 Python 脚本同级目录下，新建一个名为 `.env` 的文本文件，在里面写上你的密钥：

```text
# .env 文件内容
OPENAI_API_KEY="sk-你的OpenAI密钥..."
DEEPSEEK_API_KEY="sk-你的DeepSeek密钥..."
ANTHROPIC_API_KEY="sk-ant-你的Anthropic密钥..."

```

还有一步千万别忘：如果项目用 Git 管理，一定要把 `.env` 写进 `.gitignore` 文件（单独一行 `.env`），否则一次 `git add .` 就可能把密钥推上 GitHub，前面所有的谨慎就都白费了。

在 Python 程序中，你可以这样安全地读取它们：

```python
import os
from dotenv import load_dotenv

# 加载 .env 文件中的配置
load_dotenv()

# 获取密钥（如果找不到，会返回 None）
openai_key = os.getenv("OPENAI_API_KEY")
print("成功读取密钥！") 

```

## 召唤 OpenAI：行业标准的对话

OpenAI 官方提供了一个非常完善的 Python 库，大大简化了发送请求的繁琐过程。首先安装官方库：

```bash
pip install openai

```

### 第一个 AI 对话程序

下面的代码展示了如何向 OpenAI 发送一段话，并打印出它的回复：

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

# 1. 加载环境变量
load_dotenv()

# 2. 初始化客户端
# 它会自动去环境变量中寻找名为 OPENAI_API_KEY 的密钥
client = OpenAI()

# 3. 发送请求
response = client.chat.completions.create(
    model="gpt-6.2-sol",  # 指定使用的模型名称（模型名迭代很快，以官方 models 页为准）
    messages=[
        {"role": "system", "content": "你是一位精通 Python 的编程宗师，说话总是带着武侠风格。"},
        {"role": "user", "content": "请用一句话解释什么是 Python 中的列表？"}
    ],
    temperature=0.7  # 控制回答的随机性，0 最严谨，数值越大越发散
)

# 4. 提取并打印 AI 的回复内容
print(response.choices[0].message.content)

```

**代码解析：**

* **`model`**：指定你要召唤的具体模型。本书写作时，OpenAI 日常首选是 `gpt-6.2-sol`，便宜快速的低档型号是 `gpt-6-luna`。要提醒的是，模型名是这本书里最容易过期的东西：旧型号会不断退役关停，写代码时请以官方 models 页上的现行名称为准，不要把某个名字当成永恒的真理。
* **`messages`**：这是一个列表，记录了对话的上下文。其中包含不同的角色（`role`）：
* `"system"`（系统）：这是给 AI 设置“人设”或全局背景指令的地方。
* `"user"`（用户）：你发出的问题或指令。
* `"assistant"`（助手）：AI 之前的回复（如果在多轮对话中，你需要把 AI 之前说过的话也加进来，帮助它记住上下文）。


* **`temperature`**：温度参数，OpenAI 的取值范围是 0 到 2。如果你希望它写诗写小说，可以调高（如 0.8）；如果你希望它写严格的代码或做数学题，可以调低（如 0.0）。不过要注意，新一代带推理（思考）能力的模型可能根本不支持这个参数，传了会被忽略甚至报错，换模型时要留意。

### 两种接口：Responses 与 Chat Completions

上面用的是 **Chat Completions** 接口（`client.chat.completions.create`）。它胜在简单直观，而且是各家兼容的事实标准——下一节的 DeepSeek 用的正是这种格式，所以本书以它为主线。

不过也要知道，OpenAI 现在官方推荐的新入口是 **Responses API**（`client.responses.create`），新功能通常先在那里出现。它的写法更简洁，回复可以直接用 `response.output_text` 取出：

```python
response = client.responses.create(
    model="gpt-6.2-sol",
    instructions="你是一位精通 Python 的编程宗师，说话总是带着武侠风格。",
    input="请用一句话解释什么是 Python 中的列表？"
)
print(response.output_text)
```

怎么选？只调用 OpenAI、想用最新功能，就用 Responses；想在 OpenAI、DeepSeek 和其它兼容服务之间自由切换，就用 Chat Completions。两者的核心概念（模型、消息、流式、工具调用）是相通的，学会一种，另一种看一眼文档就能上手。

## 召唤 DeepSeek：无缝平替的魅力

DeepSeek（深度求索）是近来极受瞩目的国产 AI 模型，其代码能力和逻辑推理能力都达到了世界顶尖水平，而其 API 的调用价格却非常亲民。

对于 Python 开发者来说，DeepSeek 有一个极其令人愉悦的设定：**它的 API 格式完全兼容 OpenAI 的标准！** 这意味着你**不需要**学习任何新的库。你只需要修改刚才程序中的两个参数：**Base URL（服务器地址）** 和 **API Key**，就可以用召唤 OpenAI 的法术，直接召唤 DeepSeek！

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

# 初始化客户端，这次我们指定 DeepSeek 的基地地址和密钥
client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com"  # 将请求指向 DeepSeek 的服务器
)

# 发送请求的方式与 OpenAI 完全一模一样
response = client.chat.completions.create(
    model="deepseek-flash",  # 指定 DeepSeek 的模型名称（同样以官方文档为准）
    messages=[
        {"role": "system", "content": "你是一个有用的助手。"},
        {"role": "user", "content": "Pythora 星球是什么样子的？请发挥你的科幻想象力。"}
    ],
    stream=False,
    # 关闭思考模式（见下文说明）；不写这一行，模型会默认先思考再回答
    extra_body={"thinking": {"type": "disabled"}}
)

print(response.choices[0].message.content)

```

这里有个新变化要特别说明。DeepSeek 早期的两个模型名 `deepseek-chat`（普通对话）和 `deepseek-reasoner`（深度推理）已经退役，现在统一成一个模型（日常用 `deepseek-flash`，更强的推理与编程任务可以用 `deepseek-v4-pro`），普通还是推理，改由请求里的 **thinking（思考）开关**决定。麻烦之处在于：**思考模式默认是打开的**。如果你只是把旧代码的模型名换成新名字、什么都不改，模型每次都会先“深思熟虑”一番才开口，响应变慢，推理产生的 Token 也要计费。所以上面示例里加了 `extra_body={"thinking": {"type": "disabled"}}` 把它关掉，行为才和当年的 `deepseek-chat` 一致；反过来，遇到数学、编程这类难题时，把它打开（或干脆不写这一行）往往能换来明显更好的答案。思考时模型的心路历程会放在回复的 `reasoning_content` 字段里，与正式回答的 `content` 分开返回。

*注：目前国内外许多优秀的开源模型或 API 服务（如硅基流动、Groq 等）都支持了 OpenAI 的接口格式。只要掌握了 OpenAI SDK 的用法，你就可以在各种大模型之间自由切换，这就是统一标准的魅力。*

## 进阶技巧：流式输出（Streaming）

在实际使用 ChatGPT 时，你会发现文字是一个字一个字蹦出来的。这被称为**流式输出（Streaming）**。由于大模型生成长篇大论需要几十秒的时间，如果等它全部写完再显示，用户会觉得程序卡死了。

在 Python 中实现这种“打字机”效果非常简单，只需在调用时加上 `stream=True`：

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com"
)

# 注意这里添加了 stream=True
stream = client.chat.completions.create(
    model="deepseek-flash",
    messages=[{"role": "user", "content": "请写一首关于 Python 程序员的打油诗。"}],
    stream=True  
)

print("AI 正在作诗：\n")
# 此时返回的是一个可迭代对象，我们需要用 for 循环一点点提取它的字
for chunk in stream:
    # 每次提取生成的一个片段（可能是一个字或一个词）
    # 带用量统计的最后一个 chunk 可能没有 choices，先判空再取
    if chunk.choices and chunk.choices[0].delta.content is not None:
        # 使用 print 的 end="" 确保它不会每次都换行
        print(chunk.choices[0].delta.content, end="", flush=True)

```

## 异常处理：应对网络与云端风暴

向云端发送请求时，网络波动、API 余额不足、甚至云端服务器崩溃都是可能发生的事情。一个健壮的 Python 程序必须能够优雅地处理这些异常，而不是直接崩溃。

在使用大模型 API 时，强烈建议结合我们在[异常处理](./exception)一章中学到的知识：

```python
from openai import OpenAI, APIError, AuthenticationError, RateLimitError

client = OpenAI()

try:
    response = client.chat.completions.create(
        model="gpt-6.2-sol",
        messages=[{"role": "user", "content": "你好！"}]
    )
    print(response.choices[0].message.content)
    
except AuthenticationError:
    print("错误：身份验证失败，请检查你的 API Key 是否正确！")
except RateLimitError:
    print("错误：请求过于频繁，或余额已耗尽，请稍后再试！")
except APIError as e:
    print(f"云端服务器打了个盹，发生错误：{e}")
except Exception as e:
    print(f"发生了一个未知的本地错误：{e}")

```


## 多轮对话与历史拼接

在刚才的例子中，我们每次向云端发送请求，都是一次“一锤子买卖”。云端的大模型本身是无状态（Stateless）的，它没有任何记忆。如果你先问“我的名字叫奇桢”，它回答“记住了”；你紧接着发第二次请求问“我叫什么名字？”，它会一头雾水。

为了让 AI 拥有连贯的记忆，实现真正的“多轮对话”，我们必须在本地代码中维护一条“记忆长河”。**秘诀就在于：每次向 AI 发送请求时，不仅要发送最新的问题，还要把之前所有的对话历史一并打包发送过去。**

让我们用一个 `while` 循环来实现一个真正的本地 AI 聊天机器人：

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com"
)

print("🧙‍♂️ 云端智库已连接！(输入 '退出' 结束对话)\n")

# 1. 初始化“记忆长河”：创建一个列表来保存整个对话上下文
dialogue_history = [
    {"role": "system", "content": "你是一位耐心且幽默的编程导师。"}
]

while True:
    # 2. 获取用户输入
    user_input = input("你: ")
    if user_input.strip() == '退出':
        print("云端连接已断开，再见！")
        break
    
    # 3. 将用户的新问题打包成字典，加入记忆列表
    dialogue_history.append({"role": "user", "content": user_input})
    
    # 4. 带着完整的记忆列表去召唤 AI
    try:
        response = client.chat.completions.create(
            model="deepseek-flash",
            messages=dialogue_history  # 这里的消息包含了之前所有的对话！
        )
        
        # 5. 提取 AI 的回答
        ai_reply = response.choices[0].message.content
        print(f"AI: {ai_reply}\n")
        
        # 6. 【最关键的一步】将 AI 的回答也加入记忆列表！
        # 这样下一次循环时，AI 就能“看到”自己刚才说过的话了
        dialogue_history.append({"role": "assistant", "content": ai_reply})
        
    except Exception as e:
        print(f"通信受阻：{e}")
        # 如果通信失败，最好把刚刚加进去的用户问题弹出来，以免破坏上下文逻辑
        dialogue_history.pop()

```

### 内存修剪与“上下文腐化”

在这个程序中，随着你不断地聊天，`dialogue_history` 列表会变得越来越长。这会带来两个现实问题：

1. **费用与限制**：AI API 是按处理的字数（Token）计费的。每次都发送海量的历史记录，不仅会让 API 调用变慢，还会迅速消耗你的额度。更何况，每个模型都有最大上下文长度的硬性限制（如今主流模型普遍在几十万到一百万 Token 量级，具体数字以各家官方模型页为准），一旦超出，云端就会报错拒收。
2. **上下文腐化（Context Rot）**：即使没有超出长度限制，输入文本过长也会导致一种被称为“上下文腐化”的现象。AI 的注意力机制会被大量早期、无用的闲聊信息稀释，导致它开始遗忘最初设定的系统指令（System Prompt），或者产生逻辑混乱、答非所问的情况。

因此，在 Pythora 星球开发真正的大型 AI 应用时，居民们通常会编写一些“记忆修剪”的逻辑。比如：只保留最近的 10 轮对话，将更早的对话扔掉；或者当列表长度超过一定阈值时，自动调用另一个 AI 程序，把早期的长篇大论总结成短短的一两百字，再将这篇摘要作为新的“记忆起点”。

## 让回答变成数据：结构化输出

到目前为止，AI 的回答都是一段自由文本，适合给人看，却不适合给程序用。如果你想把回答直接喂给后面的代码——比如从一段介绍里抽出姓名和出生年份——靠提示词“请只输出 JSON”并不可靠，模型偶尔还是会多说两句。

**结构化输出（Structured Outputs）** 就是为此而生的：你先用 Pydantic 定义好想要的数据形状，模型被约束着只能按这个形状回答，SDK 还会直接帮你解析成 Python 对象：

```python
from pydantic import BaseModel
from openai import OpenAI

class Person(BaseModel):
    name: str
    birth_year: int

client = OpenAI()
response = client.responses.parse(
    model="gpt-6.2-sol",
    input="Ada Lovelace was born in London in 1815.",
    text_format=Person,
)
person = response.output_parsed
print(person.name, person.birth_year)  # Ada Lovelace 1815
```

注意结构化输出保证的是“形状正确”，不保证“内容正确”——字段齐全、类型无误，但数值对不对，仍然要靠你自己的校验。

## 让模型动手：工具调用

大模型再博学，也不知道今天的天气，更不能替你查数据库。**工具调用（Tool Calling）** 的思路是：你把自己写的函数“登记”给模型，模型在需要时不直接回答，而是返回一个“我要调用某函数、参数如下”的请求；你的程序真正执行函数，再把结果送回去，模型据此给出最终答复。

```python
import json
from openai import OpenAI

def get_weather(city: str) -> str:
    # 真实应用里这里会去调用天气 API
    return f"{city} 今天晴，25 度。"

tools = [{
    "type": "function",
    "name": "get_weather",
    "description": "查询某个城市今天的天气",
    "parameters": {
        "type": "object",
        "properties": {"city": {"type": "string", "description": "城市名"}},
        "required": ["city"],
        "additionalProperties": False,
    },
    "strict": True,
}]

client = OpenAI()
messages = [{"role": "user", "content": "北京今天适合出门跑步吗？"}]
response = client.responses.create(model="gpt-6.2-sol", input=messages, tools=tools)

# 模型可能要求调用工具，也可能直接回答；逐个处理它返回的条目
for item in response.output:
    if item.type == "function_call":
        args = json.loads(item.arguments)
        result = get_weather(**args)
        messages += response.output
        messages.append({
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": result,
        })
        response = client.responses.create(model="gpt-6.2-sol", input=messages, tools=tools)

print(response.output_text)
```

记住分工：**模型只负责“决定调用什么”，真正执行函数的永远是你的代码**。这也是为什么工具的描述要写清楚——模型正是靠读描述来判断该不该调用、参数该填什么的。Chat Completions 接口同样支持工具调用，只是字段的摆放略有不同，DeepSeek 的兼容接口也支持。

## 另一位云端智者：Anthropic Claude

除了 OpenAI 和 DeepSeek，Anthropic 的 Claude 也是当今最强的大模型之一。它的 API 不走 OpenAI 兼容格式，有自己的一套 **Messages API**，正好可以对照着看，理解“各家接口大同小异”到底异在哪里：

```bash
pip install anthropic
```

```python
import os
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()
client = Anthropic()  # 自动读取环境变量 ANTHROPIC_API_KEY

message = client.messages.create(
    model="claude-sonnet-5-5",  # 模型名同样迭代很快，以官方 models 页为准
    max_tokens=1024,  # 必填：最多生成多少 Token
    system="你是一位精通 Python 的编程宗师，说话总是带着武侠风格。",
    messages=[
        {"role": "user", "content": "请用一句话解释什么是 Python 中的列表？"}
    ],
)
print(message.content[0].text)
```

与 OpenAI 的写法对照，有三处不同值得记住：第一，系统提示不是混在 `messages` 列表里的一条消息，而是顶层的 `system` 参数；第二，`max_tokens` 是必填项，不写会直接报错；第三，回复不是一整段字符串，而是一个**内容块列表**（`message.content`），文本块、工具调用块都装在里面，取文本要先找到对应的块。流式输出、工具调用、结构化输出这些能力 Claude 同样都有，概念和前文相通，细节查官方文档即可。

至此，召唤云端智者的基本法术就齐了：选一家服务商、保管好密钥、用消息列表维护上下文，需要时再让它按结构回答、或伸手调用你的函数。剩下的，就是把你的想象力接到这颗云端的大脑上。
