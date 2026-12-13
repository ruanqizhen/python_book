# Network Requests and Web Scraping

On the planet Pythora, swordsmen cannot merely practice behind closed doors; they must exchange intelligence with the vast martial world (the Internet). In modern software development, the most valuable data and services are distributed across the web. Whether it's fetching today's weather forecast, pulling stock market quotes, or automatically sending an alert to a Slack channel, everything relies on one core technology: **HTTP Requests**.

While Python has a built-in module called `urllib` for making network requests, its interface is clunky and archaic—like wielding a rusted, blunt sword. Fortunately, the Python community birthed what is widely considered one of the greatest and most user-friendly third-party libraries ever created: **`requests`**.

Its official motto says it all: *"Requests is an elegant and simple HTTP library for Python, built for human beings."*

## Installing requests

First, install it via your terminal (see the virtual-environment and uv conventions in [All-Powerful](all_powerful#install); with uv, replace the command below with `uv add requests`):

```bash
pip install requests
```

## The Fundamental Stance: GET Requests

The most common operation in the HTTP protocol is the `GET` request, used to "fetch" data from a server. When you type a URL into your browser's address bar and hit enter, you are initiating a GET request.

We can easily simulate this process using `requests.get()`. Let's fetch data from GitHub's public API. Notice the `timeout=10` in the example: **from the very first example, every request we send carries a timeout** — if a server hangs and never answers, a request without a timeout leaves your program stuck there forever. The details of timeouts and exception handling get their own treatment in [Network Robustness and Exception Handling](#network-robustness-and-exception-handling) below; for now, let's just build the habit:

```python
import requests

# Initiate a GET request (timeout=10: wait at most 10 seconds, then raise instead of hanging forever)
response = requests.get("https://api.github.com", timeout=10)

# Print the HTTP status code (200 means OK, 404 means Not Found, etc.)
print(f"Status Code: {response.status_code}")

# If the server returns plain text or HTML, you can view the content directly
# print(response.text)

# If the server returns JSON data, requests provides an incredibly convenient .json() method
data = response.json()
print("Current rate limit API endpoint:", data["rate_limit_url"])
```

### Passing Query Parameters

When you search for "Python" on a search engine, the URL typically transforms into something like `https://www.google.com/search?q=Python&hl=en`. The part after the question mark `?` consists of query parameters.

With `requests`, you don't need to manually concatenate these error-prone strings. You simply pass a dictionary:

```python
import requests

url = "https://httpbin.org/get"
# Store query parameters in a dictionary
params = {
    "q": "Python",
    "hl": "en"
}

# requests automatically appends the params to the URL
response = requests.get(url, params=params, timeout=10)
print(response.url)  # Output: https://httpbin.org/get?q=Python&hl=en
```

## Advanced Stance: POST Requests

Besides fetching data, we sometimes need to "submit" data to the server—like logging into an account or posting a comment. This requires a `POST` request.

### Submitting JSON Data

In modern Web development (such as interacting with the FastAPI services mentioned later), clients and servers communicate primarily via JSON. `requests.post()` provides a `json` parameter that automatically serializes your dictionary into a JSON string and sets the appropriate request headers:

```python
import requests

url = "https://httpbin.org/post"
intelligence_data = {
    "reporter": "Lancelot",
    "target": "Arthur",
    "secret_level": 5
}

# Directly pass the dictionary to the json parameter
response = requests.post(url, json=intelligence_data, timeout=10)

print("Server received the data. Response below:")
print(response.json())
```

## Customizing Headers (The Art of Disguise)

To prevent bots and web scrapers from maliciously downloading data, many websites check the origin of a request. They typically inspect the `User-Agent` in the HTTP Headers. If they detect the default signature of a scripting language, they will outright reject the request (often returning a 403 Forbidden status code).

To bypass this basic defense, we can disguise our script as a normal web browser by passing a custom `headers` dictionary:

```python
import requests

url = "https://httpbin.org/headers"
# Disguise the request as coming from a Chrome browser
fake_headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/13x.0.0.0 Safari/537.36"
}

response = requests.get(url, headers=fake_headers, timeout=10)
print("Headers seen by the server:", response.json())
```

The `Chrome/13x` in that User-Agent is only a placeholder: browser versions move fast, and a hard-coded version number starts looking suspicious within a few months. If you really need the disguise, open your own browser, type `chrome://version` in the address bar, and copy the current version from there — let your own browser be the reference.

One rule of the road before we move on: disguising your User-Agent only makes a request *look* normal; it is not a license to do as you please. Before scraping a site, check its `robots.txt` and terms of service and respect its crawling rules; leave a pause between requests and keep the rate reasonable instead of hammering someone else's server. Polite scrapers last longer.

## Network Robustness and Exception Handling

In the real world, network fluctuations and server outages are commonplace. If you don't add defensive mechanisms to your code, a sudden network drop will crash your entire program.

To write robust network scripts, you must follow two rules:
1. **Always set a `timeout`**: If a server hangs and doesn't respond, `requests` will wait indefinitely by default.
2. **Catch Exceptions (`try-except`)**: Use `requests.exceptions.RequestException` to catch all network-related errors gracefully.

```python
import requests
from requests.exceptions import RequestException

url = "https://api.github.com"

try:
    # timeout=3 means if the server doesn't respond within 3 seconds, abort and raise an exception
    response = requests.get(url, timeout=3)
    
    # raise_for_status() actively throws an exception if the status code is an error (e.g., 404, 500)
    response.raise_for_status()
    
    print("Request successful!")
    
except requests.exceptions.Timeout:
    print("The server took too long to respond. Request timed out!")
except requests.exceptions.HTTPError as e:
    print(f"The server returned an error status code: {e}")
except RequestException as e:
    print(f"A general network error occurred: {e}")
```

## Going Further: Session and Automatic Retries

So far every request has been a one-off: each `requests.get()` opens a brand-new connection. If your script sends many requests to the same site (scraping paginated results, calling an API in bulk), that is slow and wasteful. `Session` exists for exactly this scenario: it reuses the underlying connections (connection pooling) and lets you set headers and cookies once, so every subsequent request carries them automatically.

Pair it with `urllib3`'s `Retry` adapter and requests can also back off and retry automatically on transient failures (rate limiting with 429, server-side 5xx errors) instead of dying on the spot:

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

# total=3: retry at most 3 times; backoff_factor stretches the gap between retries
# so you do not hammer an already-struggling server
retry = Retry(
    total=3,
    backoff_factor=0.5,
    status_forcelist=[429, 500, 502, 503, 504],  # Only retry on these status codes
)

with requests.Session() as session:
    # Shared headers: every request from this session carries them automatically
    session.headers.update({"User-Agent": "Mozilla/5.0 ... Chrome/13x.0.0.0 Safari/537.36"})
    # Mount the retry policy for both http and https URLs
    session.mount("https://", HTTPAdapter(max_retries=retry))
    session.mount("http://", HTTPAdapter(max_retries=retry))

    response = session.get("https://api.github.com", timeout=10)
    response.raise_for_status()
    print(response.json()["rate_limit_url"])
```

Two cautions. First, `Session` has no notion of a "default timeout" — each request still needs its own `timeout`. Second, `Retry` by default only retries idempotent requests like GET; automatically resending a POST that may have half-succeeded can cause accidents such as duplicate orders, so the default is sensible. If you truly need to retry POSTs, think it through and configure it explicitly.

## After Fetching the HTML: Parsing and Encoding

This chapter's title mentions "web scraping", but `requests` only **fetches** the page; **extracting** the data you want from the HTML is a separate craft. The standard pairing is BeautifulSoup with the lxml parser (which is fast):

```bash
pip install beautifulsoup4 lxml
```

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(response.text, "lxml")
# Locate elements with a CSS selector, then read their text or attributes
for link in soup.select("a.title"):
    print(link.get_text(strip=True), link["href"])
```

Another beginner trap is **encoding**: if the server does not declare a charset in its response headers, `response.text` may guess wrong and produce a screen full of mojibake. In that case, let requests infer the encoding from the content first — `response.encoding = response.apparent_encoding` — and only then read `response.text`.

## A Point of Comparison: httpx

You may also have heard of another HTTP library, `httpx`. Its API is very close to `requests` (`httpx.get(url, timeout=10)` is nearly a drop-in replacement), and it adds two things `requests` does not have: **async requests** (`async with httpx.AsyncClient() as client: await client.get(...)`, handy when firing off many requests at once) and **HTTP/2**. If your scenario needs either of those, httpx is a fine choice.

Do keep an eye on its status when choosing, though: as of late 2026, httpx has moved to low-intensity maintenance, with a community httpx2 branch carrying its development forward, so check its latest state before adopting it in a new project. Meanwhile `requests` 2.34 is still actively maintained, and the synchronous-request basics are as solid as ever. The concepts from this chapter — timeouts, sessions, retries — all carry over to httpx, so nothing you learned here goes to waste.

## Summary

By mastering `requests`, you have unlocked the gateway connecting Python to the outside world. Whether you are writing web scrapers to mine the internet for treasure or calling third-party APIs to integrate systems, `requests` is the most reliable weapon in your arsenal. Equipped with this skill, we are now perfectly positioned to understand how to use FastAPI to **provide** these network interfaces for others to consume.
