# Python Programming Basics

In this section, we introduce the core syntax and fundamental usage of the Python language. Programming is a highly practical skill: you can start learning from anywhere, but you must write code yourself to truly master it. First, we need to answer a fundamental question: where do we write our code?

There are several options. Beginners on the planet Pythora usually start with free, third-party online development environments. Once they have a basic understanding of Python and are ready for more in-depth learning, they install professional development environments on their local machines.

## Third-Party Online Development Environments

Traditionally, writing, running, and testing code required installing specific tools on your local machine. Today, however, you can use online Integrated Development Environments (IDEs) directly in your browser. This removes the need for any local installation—just open a webpage and start coding. As one of the most popular programming languages, Python has many web-based IDEs designed specifically for it. Below, we introduce how to use these online platforms.

If you do not have a preferred online IDE yet, a quick Google search for "online Python IDE" will reveal plenty of free options. Rankings and availability change quickly, so treat the following as examples that were common at the time of writing rather than a recommendation of any particular one:

* [https://www.online-ide.com/online_python_ide](https://www.online-ide.com/online_python_ide)
* [https://ideone.com/](https://ideone.com/)

* Other commonly used online IDEs include Replit, Programiz, etc.

The page of a typical online programming environment looks like this:

![](images/001.png)

The main area is a text editor where you write your program. Online IDEs typically feature a "Run" or "Execute" button that runs your code on a remote server and displays the output. The bottom half of the interface displays the program's running status, output, and execution logs.

More advanced platforms allow you to create an account to store your projects and share code links with others. Keep in mind that unregistered users will lose their progress when they close the browser tab, so you must download your files to save them. There is also a notebook-style category of online environment, the best known being [Google Colab](https://colab.research.google.com/), where many open-source data science projects are built and shared; it is essentially a cloud version of the Jupyter Notebook discussed below, rather than a traditional IDE.

While the platforms mentioned above run code on their servers, another lightweight category runs Python directly inside your browser. For example, you can try these in-browser environments built on [Pyodide](https://qizhen.xyz/pyodide) or [Brython](https://qizhen.xyz/brython). These are incredibly convenient for quick experiments. They work differently under the hood: Pyodide compiles the CPython interpreter itself to WebAssembly (not JavaScript), so real Python runs in the browser; Brython, by contrast, translates Python code into JavaScript before executing it.

While in-browser interpreters are easy to embed and use, they generally support only basic Python features. Additionally, their behavior might occasionally differ from CPython (the standard Python interpreter written in C). Therefore, we recommend using server-backed online IDEs or a local installation for systematic learning.

## Installing the Python Interpreter

Once online environments no longer suffice, it is time to install Python locally.

The short answer: **the recommended main line is the official Python distribution + virtual environments + pyproject.toml**, with the modern [uv](https://docs.astral.sh/uv/) tool managing versions, environments, and dependencies. Conda becomes an option, mainly for heavy scientific-computing binary packages or teams already standardized on it.

- **Official distribution**: Downloaded from the [official Python website](https://www.python.org/downloads/). For learning, install the current stable release (Python 3.15 at the time of writing; 3.14 is perfectly fine too, while 3.9, 3.10, and other old releases are end-of-life and should no longer be installed). It is lightweight, and combined with virtual environments it covers the vast majority of projects.
- **uv**: An extremely fast tool written in Rust that installs a chosen Python version, creates virtual environments, and installs dependencies with single commands. It is rapidly becoming the community standard, and this book uses it as the default example; if you prefer not to adopt it, the built-in venv + pip works just as well in principle, only slower and more verbose.
- **Conda distribution (optional)**: If you plan to do data analysis or machine learning and some dependencies (certain CUDA-related packages, say) are painful to install with pip, Conda remains a convenient choice. It bundles its own Python interpreter, so installing it usually means you do not need the official package separately.

Developers often face conflicting project requirements. For instance, an older codebase might still be on Python 3.11, while a newer one wants Python 3.15 features; or one project depends on PyTorch 1.x while another requires PyTorch 2.x. Installing everything into a single Python is a recipe for frustration. The standard solution is an isolated "parallel universe" — a virtual environment — per project: each project gets its own interpreter version and its own set of libraries. The libraries and Python version a project needs are declared in a `pyproject.toml` file in the project root, so the same environment can be recreated on another machine with one command.

### Managing Environments with uv (Recommended)

First install uv following its [official documentation](https://docs.astral.sh/uv/getting-started/installation/) (a one-line command). Then create and run a project:

```sh
uv init game           # create the project, generating pyproject.toml and friends
cd game
uv add requests        # add requests as a dependency; the .venv environment is created automatically
uv run python main.py  # run the program inside this project's virtual environment
```

`uv init` uses the latest Python by default. If an older project needs a specific version, install it with `uv python install 3.11` and pin it in the project with `uv python pin 3.11`. The virtual environment lives in a `.venv` folder inside the project; when configuring VS Code or PyCharm, point the interpreter path at the Python inside `.venv`.

If you would rather not adopt uv, the venv module built into official Python does the same job, just more slowly and with more commands:

```sh
python3 -m venv .venv            # create the virtual environment (use python instead of python3 on Windows)
source .venv/bin/activate        # activate it (on Windows: .venv\Scripts\activate)
pip install requests             # install libraries into the virtual environment
```

After activation, the prompt gains a `(.venv)` prefix showing you are inside this project's environment. Any libraries you install now go only into this environment, without affecting the system Python outside it, and vice versa.

### Managing Environments with Conda (Optional)

If you do take the Conda route, mind the licensing: the Anaconda distribution and its default package channels are paid products for for-profit organizations with more than 200 employees (free for individuals, education, and small organizations). To sidestep that license, use the community-maintained [Miniforge](https://github.com/conda-forge/miniforge), which defaults to the free conda-forge channel and uses exactly the same commands; [Miniconda](https://docs.conda.io/en/latest/miniconda.html) is Anaconda's stripped-down core-only variant. Pre-installing the huge Anaconda bundle is no longer recommended — install libraries as you need them.

Once installed, open your terminal (Anaconda Prompt on Windows). You will see a `(base)` prefix in the command prompt, indicating you are in the default environment.

To avoid conflicts with other applications, let's create a new virtual environment named `game` with Python 3.14:

```sh
(base) qizhen@deep:~$ conda create --name game python=3.14
```

Use the `conda env list` command to view all virtual environments and their installation paths. Make a note of this path, as you will need it when configuring your IDE.

```sh
(base) qizhen@deep:~$ conda env list
# conda environments:
#
base                  * /home/qizhen/miniforge3
game                     /home/qizhen/miniforge3/envs/game
```

To activate and enter this new environment, run:

```sh
(base) qizhen@deep:~$ conda activate game
(game) qizhen@deep:~$ 
```

The command prompt changes to `(game)`. Any libraries you install now will remain isolated within this environment, without affecting the `base` environment or other projects.
## Professional Local IDEs

The standard Python interpreter only provides a bare-bones command-line interface. Running the `python` command launches an interactive session where you can execute code line by line:

![](images/002.png)

This is not the most comfortable environment for writing large projects. A better approach is to write code in a text editor (such as Notepad++) and run the file using the `python` command. Modern development, however, relies on IDEs (Integrated Development Environments) that offer advanced coding features. The two most popular IDEs for Python are Visual Studio Code (VS Code) and PyCharm. If you work with multiple programming languages, VS Code is an excellent choice. If you only write Python, PyCharm is highly recommended.

### Visual Studio Code (VS Code)

VS Code is a lightweight, highly customizable code editor. You can download it from the [official website](https://code.visualstudio.com/). To enable Python support, open the Extensions tab on the left sidebar (or press `Ctrl+Shift+X`), search for "Python", and install the official Microsoft extension. This unlocks essential features like syntax highlighting, auto-completion, and debugging. Internally the work is split: language services such as smart completion and type checking come from Pylance, while linting and formatting are best handled by additionally installing the Ruff extension — Ruff is the community's current standard linter/formatter, extremely fast, and replaces several older tools (flake8, black, isort, and friends) at once.

The image below shows a Python program opened in VS Code:

![](images/003.png)

When you open a Python file, you can select your target Python interpreter in the status bar (bottom-right) or editor corner. Click it and select the interpreter inside your project's virtual environment (the `.venv` folder, or your Conda environment if you use one).

As you type, the extension provides smart completions, syntax checking, and parameter hints.

To run your code, click the green Play/Run button in the top-right corner of the editor, or right-click and select "Run Python File in Terminal".

VS Code also supports debugging, version control, and virtual environments. Unit tests need no extra plugin: the Python extension integrates test discovery, running, and debugging into VS Code's built-in Testing panel (the flask icon on the left), where pytest or unittest tests can be run with one click.

### PyCharm

PyCharm, developed by JetBrains, is a dedicated, fully featured IDE designed specifically for Python. It integrates smart code completion, debugging, testing frameworks, and version control tools out of the box.

Download PyCharm from the [official JetBrains website](https://www.jetbrains.com/pycharm/). PyCharm used to come in two separate products — a free Community edition and a paid Professional edition — but they have been merged into a single unified PyCharm: the core features (editing, running, debugging, version control) are free for everyone, while advanced features (web framework support, database tools, remote development, and so on) require a Pro subscription. For learning, the free core is more than sufficient.

In PyCharm, you organize your code into projects, each configured with its own virtual environment and interpreter path. It provides a highly polished developer experience with robust linting and project management.

The image below shows the same program opened in PyCharm:

![](images/004.png)

## Web-Based Programming Environments

While traditional IDEs are standalone applications, web-based environments have become widely popular. Jupyter Notebook and its modern upgrade, JupyterLab, are prime examples. (Google Colab, mentioned earlier, belongs to this category: it is a cloud-hosted descendant of Jupyter Notebook.)

Jupyter Notebook is an open-source web application that lets you create and share documents containing live code, equations, visualizations, and narrative text. It offers several unique advantages:

* **Interactive Execution**: Code is split into "cells" that can be run independently, showing outputs and charts instantly. This is extremely useful for step-by-step data analysis.
* **Rich Text Support**: You can write formatted text using Markdown and render complex equations with LaTeX, combining documentation and code into a single notebook.
* **Seamless Sharing**: Notebooks can be exported as PDFs, HTML files, or slide shows, making it straightforward to share reports and research.
* **Multi-Language Support**: Beyond Python, Jupyter supports dozens of other programming languages (like R and Julia) through its pluggable kernel system.

Jupyter Notebook is especially popular among data scientists, researchers, and academics. The image below shows a program opened in Jupyter Notebook:

![](images/005.png)

### Installation and Usage:

Jupyter should be installed into your project's virtual environment, not into the system Python. Many Linux distributions and Homebrew mark the system Python as "externally managed" (see PEP 668), so running `pip install` against it is refused with an error — that is not a malfunction, it is the system protecting itself from being modified by pip. The right approach is to activate the project's virtual environment (or use uv) and install there:

```sh
uv add jupyterlab        # for a uv-managed project
# or, after activating .venv:
pip install jupyterlab
```

With Conda, likewise `conda activate` into your environment first; the Anaconda bundle already includes Jupyter.

Launch the notebook server by running:

```sh
jupyter lab
```

This will automatically open the Jupyter dashboard in your browser. Note that the terminal prints a URL containing a token, like `http://localhost:8888/lab?token=<random string>` — the token is the local server's security credential, and the browser normally logs in through it automatically. If the page does not open, or you close it by accident, do not just type the bare `http://localhost:8888/` (you will be asked for the token); instead copy the full token URL printed in the terminal into your browser, or run `jupyter lab list` in the terminal to see the token URL again.

From the dashboard, create a new notebook file (with Python 3 as the kernel). Inside a notebook cell, type your code and press `Shift+Enter` to run it. Use the `+` button in the toolbar to add a new cell. You can change any cell's type to "Markdown" to write text notes. Save your work with `Ctrl+S`. To exit the environment, close the browser tab and press `Ctrl+C` in your terminal to stop the local server.

Jupyter notebooks are saved with a `.ipynb` extension because they store code, outputs, and rich text layout together in JSON format. You can export the notebook as a standard `.py` script via the File menu.

---

In Pythora, developers match their environment to their tasks: online playgrounds are used for quick tests, VS Code is the choice for lightweight scripting and web apps, PyCharm is preferred for large-scale applications, and Jupyter Notebooks are the standard for data science and analysis.
