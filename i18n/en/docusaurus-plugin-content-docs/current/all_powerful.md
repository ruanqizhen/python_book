# All-Powerful

![](images/011.png)

In the previous parts, we have been training inside the planet Pythora: variables, functions, classes, data structures... No matter how well you master the moves, sooner or later you have to descend the mountain and venture into the wider world. Python's reputation as "all-powerful" does not come from the language itself being magical, but from the vast armory standing behind it — tens of thousands of third-party libraries, with a ready-made weapon for almost every field. This part pushes the armory door open a crack, shows you what is inside, and lets you try a few of the most commonly used pieces.

First, a roadmap of this part, so you do not get lost along the way:

* **Everyday tools**: [Working with time](time) and [regular expressions](regex) are basic skills nearly every program needs; [pytest](pytest) teaches you to write unit tests for your own code — after practicing a move, you need a wooden dummy to check whether it actually works.
* **Data analysis**: [NumPy](numpy) handles matrix computation, [Pandas](pandas) handles tabular data, and [Matplotlib](matplotlib) turns data into charts — this trio is the bread and butter of data science. When the data gets really big, [PySpark](pyspark) takes over with distributed processing; when it comes with latitudes and longitudes, [Folium](folium) plots it on a map.
* **GUIs and games**: [Tkinter](tkinter) is the desktop-window toolkit bundled with the standard library, while [Pygame](pygame) lets you write little games that run and jump.
* **Networking and AI**: [requests](requests) teaches you to send HTTP requests to the outside world and fetch data; [FastAPI](fastapi) does the reverse, teaching you to provide network APIs for others to call; and finally, [Calling AI Large Language Models](ai_api) wires a large language model (LLM) into your own program — the entry point to today's hottest topic, LLM application development.

Of course, the armory holds far more than these. A few names this book does not cover in depth, but which you will inevitably hear about, deserve a mention and a pointer here:

* **Web development** is not FastAPI alone: Django is the "batteries-included" full-stack framework, great for quickly building a complete website; Flask is known for being lightweight and flexible, suited to small projects. This book chooses FastAPI because it plays well with type hints, generates API documentation automatically, and performs well — a good fit for modern API development.
* **Data processing** has two rising stars, Polars and DuckDB: the former is like a much faster Pandas, the latter an embedded analytics database that runs SQL directly over CSV and Parquet files. When Pandas starts to feel slow, give them a try.
* **Quick app interfaces**: Streamlit and Gradio turn a data-analysis script or an AI model into a web app in a few dozen lines of Python, ideal for demos and internal tools. This book's Tkinter and Pygame chapters follow the more traditional desktop and game routes instead.
* **Machine learning and deep learning**: the mainstream framework today is PyTorch, and the vast majority of new papers and models release code based on it. TensorFlow, once its great rival, has seen its share shrink dramatically and now shows up mostly in older projects and certain production deployments. If you enter this field, starting with PyTorch is a safe bet.

## Installation Conventions: Virtual Environments and uv {#install}

Before we start, one small matter needs to be settled once and for all, so that every later chapter does not have to repeat it: **install third-party libraries into a virtual environment, not into the system Python.**

The reasoning is simple: different projects may need conflicting versions of the same library, and the system Python may be used by the operating system's own tools. A virtual environment gives each project its own little room; libraries live inside that room, projects do not interfere with each other, and deleting the project deletes the room with it. Clean and tidy.

The most painless tool for this today is **uv** (an extremely fast Python package and project manager written in Rust). Once uv is installed, creating a project, adding a library, and running your program look like this:

```bash
uv init myproject      # Create a project (sets up the virtual environment for you)
cd myproject
uv add requests        # Install requests into this project's virtual environment, recorded in pyproject.toml
uv run python main.py  # Run the program inside the virtual environment
```

`uv add` automatically creates the `.venv` virtual environment and locks versions; you never need to activate anything by hand. `uv run` guarantees the program uses exactly this environment's Python and libraries.

If you would rather not use uv for now, the traditional approach works just as well:

```bash
python -m venv .venv           # Create a virtual environment
source .venv/bin/activate      # Activate it (on Windows: .venv\Scripts\activate)
pip install requests           # Install libraries inside the activated environment
python main.py
```

**Please remember this convention: every `pip install xxx` in the chapters that follow assumes an activated virtual environment. If you use uv, simply replace it with `uv add xxx` and run your code with `uv run ...` — the effect is exactly the same.** Later chapters will not repeat this explanation when installation commands appear.

With the map read and your pack ready, let's start with the most everyday — and most pitfall-prone — topic of all: [time](time).
