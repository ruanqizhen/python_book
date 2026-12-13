# 网络请求与 Web 抓取

在 Pythora 星球，侠客们不仅要在自己的一方天地里闭门造车，更需要与广阔的江湖（互联网）交换情报。在现代软件开发中，绝大多数有价值的数据和服务都分布在网络上：从获取今天的天气预报、拉取股票行情，到自动向钉钉或微信发送报警消息，都离不开一个核心技术——**网络请求（HTTP Requests）**。

虽然 Python 内置了 `urllib` 模块用于发送网络请求，但它的接口设计相对繁琐，如同手握一把生锈的钝剑，让人用得极其痛苦。幸运的是，Python 社区孕育出了一个被公认为最伟大、最人性化的第三方库：**`requests`**。

它的官方口号是："Requests is an elegant and simple HTTP library for Python, built for human beings."（Requests 是一个为人类构建的、优雅而简单的 Python HTTP 库）。

## 安装 requests

首先，在终端中安装（虚拟环境与 uv 的约定见[无所不能](all_powerful#install)，用 uv 的话把下面换成 `uv add requests`）：

```bash
pip install requests
```

## 基础功法：GET 请求

HTTP 协议中最常见的操作是 `GET` 请求，即向服务器“获取”数据。你平时在浏览器地址栏输入网址并敲击回车，就是发起了一个 GET 请求。

我们可以用 `requests.get()` 轻松模拟这个过程。假设我们要请求 GitHub 的公共 API。注意看示例里的 `timeout=10`：**从第一个示例起，我们就给每个请求带上超时时间**——服务器若是卡死不回话，没有超时的请求会让你的程序无限期挂在那里。超时与异常处理的细节，后面[网络异常处理与健壮性](#网络异常处理与健壮性)一节会细讲，这里先把习惯立起来：

```python
import requests

# 发起 GET 请求（timeout=10 表示最多等 10 秒，超时就抛异常，而不是无限等待）
response = requests.get("https://api.github.com", timeout=10)

# 打印响应状态码（200 表示成功，404 表示未找到等）
print(f"状态码: {response.status_code}")

# 如果返回的是纯文本或 HTML，可以直接查看文本内容
# print(response.text)

# 如果服务器返回的是 JSON 数据，requests 提供了极为方便的 .json() 方法
data = response.json()
print("当前速率限制的 API 接口地址:", data["rate_limit_url"])
```

### 携带查询参数 (Query Parameters)

当我们用搜索引擎搜索“Python”时，URL 通常会变成类似 `https://www.google.com/search?q=Python&hl=zh` 的格式。问号 `?` 后面的就是查询参数。

使用 `requests`，你不需要手动拼接这种容易出错的字符串，只需传入一个字典即可：

```python
import requests

url = "https://httpbin.org/get"
# 将查询参数存入字典
params = {
    "q": "Python",
    "hl": "zh"
}

# requests 会自动将 params 拼接到 URL 后面
response = requests.get(url, params=params, timeout=10)
print(response.url)  # 输出: https://httpbin.org/get?q=Python&hl=zh
```

## 进阶功法：POST 请求

除了获取数据，我们有时需要向服务器“提交”数据，比如登录账户、发布一条评论等，这时需要使用 `POST` 请求。

### 提交 JSON 数据

在现代 Web 开发（如对接上文提到的 FastAPI 服务）中，客户端与服务器主要通过 JSON 进行通信。`requests.post()` 提供了一个 `json` 参数，能够自动将你的字典转化为 JSON 字符串并设置相应的请求头：

```python
import requests

url = "https://httpbin.org/post"
intelligence_data = {
    "reporter": "西门吹雪",
    "target": "叶孤城",
    "secret_level": 5
}

# 直接传递字典给 json 参数
response = requests.post(url, json=intelligence_data, timeout=10)

print("服务器已收到，返回信息如下：")
print(response.json())
```

## 定制 Headers（防爬虫的伪装术）

许多网站为了防止机器人（爬虫）恶意抓取数据，会检查请求来源。它们通常会查看 HTTP 头部（Headers）中的 `User-Agent`，如果发现是脚本语言默认的标识，就会直接拒绝服务（返回 403 Forbidden 等状态码）。

要绕过这种基础的防御，我们可以在发送请求时，通过传入 `headers` 字典将自己伪装成一个普通的浏览器：

```python
import requests

url = "https://httpbin.org/headers"
# 伪装成 Chrome 浏览器
fake_headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/13x.0.0.0 Safari/537.36"
}

response = requests.get(url, headers=fake_headers, timeout=10)
print("服务器看到的 Headers：", response.json())
```

上面 UA 里的 `Chrome/13x` 只是个示意写法：浏览器版本号更新很快，写死某个具体版本过几个月就显得可疑了。真要伪装，就打开你自己的浏览器，在地址栏输入 `chrome://version` 看一眼当前版本，照着填——以自己浏览器为准。

最后说一句江湖规矩：伪装 UA 只是让请求“看起来正常”，不等于可以为所欲为。抓取之前先看一眼目标站点的 `robots.txt` 和服务条款，尊重对方的抓取规则；请求之间留一点间隔、控制好频率，别把人家的服务器当成自家后院猛敲。礼貌的爬虫才走得长远。

## 网络异常处理与健壮性

在现实的互联网中，网络波动、服务器宕机是家常便饭。如果你在代码里不加防御，一旦网络断开，整个程序就会崩溃抛出异常。

为了写出健壮的网络脚本，我们需要注意两点：
1. **永远设置超时时间 (`timeout`)**：如果服务器卡死了不返回数据，默认情况下 `requests` 会无限等待下去。
2. **捕获异常 (`try-except`)**：使用 `requests.exceptions.RequestException` 捕获所有与网络相关的报错。

```python
import requests
from requests.exceptions import RequestException

url = "https://api.github.com"

try:
    # 设置 timeout=3 表示如果服务器在 3 秒内未响应，则主动放弃并抛出异常
    response = requests.get(url, timeout=3)
    
    # raise_for_status() 会在状态码是 4xx/5xx（如 404、500）时主动抛出异常（3xx 重定向不会触发）
    response.raise_for_status()
    
    print("请求成功！")
    
except requests.exceptions.Timeout:
    print("服务器响应太慢，请求超时了！")
except requests.exceptions.HTTPError as e:
    print(f"服务器返回了错误的状态码: {e}")
except RequestException as e:
    print(f"发生了其他网络错误: {e}")
```

## 进阶：Session 与自动重试

前面每个请求都是“打一枪换一个地方”：每次 `requests.get()` 都重新建立连接。如果你的脚本要对同一个站点发很多次请求（抓取分页、批量调 API），这样既慢又浪费。`Session` 就是为这种场景准备的：它复用底层连接（连接池），还能统一设置 headers、cookies，后续每个请求自动带上，不必每次重复传。

再配上 `urllib3` 的 `Retry` 适配器，还能让请求在遇到临时故障（限流 429、服务器 5xx）时自动退避重试，而不是直接报错退出：

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

# total=3：最多重试 3 次；backoff_factor 让重试间隔逐次拉长（退避），别把服务器敲得更狠
retry = Retry(
    total=3,
    backoff_factor=0.5,
    status_forcelist=[429, 500, 502, 503, 504],  # 遇到这些状态码才重试
)

with requests.Session() as session:
    # 统一 headers：之后这个 session 发出的每个请求都会自动带上
    session.headers.update({"User-Agent": "Mozilla/5.0 ... Chrome/13x.0.0.0 Safari/537.36"})
    # 把重试策略挂到 http 和 https 两种地址上
    session.mount("https://", HTTPAdapter(max_retries=retry))
    session.mount("http://", HTTPAdapter(max_retries=retry))

    response = session.get("https://api.github.com", timeout=10)
    response.raise_for_status()
    print(response.json()["rate_limit_url"])
```

两个提醒：一是 `Session` 没有“默认超时”这种东西，`timeout` 仍然要每个请求自己带；二是 `Retry` 默认只重试 GET 这类幂等请求，POST 提交了一半自动重发可能造成重复下单之类的事故，所以默认不重试是合理的，真要重试 POST 请三思后再显式配置。

## 抓到 HTML 之后呢：解析与编码

这一章标题里写了“Web 抓取”，但 `requests` 只负责把页面**抓回来**，从 HTML 里**抠出**你要的数据是另一门手艺，标准搭配是 BeautifulSoup（配 lxml 解析器，速度快）：

```bash
pip install beautifulsoup4 lxml
```

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(response.text, "lxml")
# 用 CSS 选择器定位元素，再取它的文本或属性
for link in soup.select("a.title"):
    print(link.get_text(strip=True), link["href"])
```

还有一个新手常踩的坑是**编码**：如果服务器没在响应头里声明字符集，`response.text` 猜错编码就会满屏乱码。这时可以先让 requests 按内容推测：`response.encoding = response.apparent_encoding`，再去读 `response.text`。

## 对照一下：httpx

你可能还听说过另一个 HTTP 库 `httpx`。它的 API 和 `requests` 非常像（`httpx.get(url, timeout=10)` 几乎可以直接平替），额外支持 `requests` 没有的两样东西：**异步请求**（`async with httpx.AsyncClient() as client: await client.get(...)`，适合同时发大量请求）和 **HTTP/2**。如果你的场景需要这两样，选 httpx 没错。

不过选型时留意一下现状：截至 2026 年底，httpx 已转入低强度维护，社区另有 httpx2 分支在延续它的开发，新项目采用前先确认一下它的最新状态；而 `requests` 2.34 仍在正常维护，同步请求这个基本盘稳得很。本章用 requests 讲的 timeout、Session、重试这些概念，换到 httpx 里也都成立，不会白学。

## 结语

掌握了 `requests`，你便打通了 Python 与外部世界的任督二脉。无论是编写爬虫去互联网上挖掘宝藏数据，还是调用第三方 API 实现系统集成，`requests` 都是你手中最趁手的神兵利器。有了这项技能，我们接下来便可以更好地理解如何使用 FastAPI 去**提供**这些网络接口供他人调用了。
