Just like JavaScript has `npm`, `yarn`, and `pnpm`, Python has several package managers too!

While **`pip`** is the standard default (like `npm`), the Python ecosystem has evolved to solve some of the same 
problems that JS package managers solve (like strict lockfiles, workspace support, and dependency resolution speed).

Here are the main ones:

### 1. `pip` (The Classic - equivalent to `npm`)
* **What it is:** The default, built-in package manager for Python.
* **What it uses:** `requirements.txt`
* **Pros:** It's everywhere. Everyone knows how to use it. You almost never have to install it separately.
* **Cons:** It doesn't natively handle isolated environments (you have to use a separate tool called `venv` alongside 
  it). It also doesn't natively generate strict lockfiles by default.

### 2. `poetry` (The Modern Standard - equivalent to `yarn`)
* **What it is:** A very popular modern dependency manager that handles both packages and virtual environments in one 
  tool.
* **What it uses:** `pyproject.toml` and `poetry.lock` (very similar to `package.json` and `yarn.lock`).
* **Pros:** Strict lockfiles, easy publishing, resolves dependency conflicts much better than `pip`.
* **Cons:** Written in Python, so it can sometimes be slow to resolve large dependency trees.

### 3. `uv` (The Blazing Fast Newcomer - equivalent to `pnpm` or `bun`)
* **What it is:** A brand new, extremely fast Python package manager written in **Rust** (by the creators of the popular
  `ruff` linter).
* **What it uses:** Drop-in replacement for pip, but also supports `pyproject.toml` and lockfiles.
* **Pros:** It is *unbelievably* fast—often 10x to 100x faster than standard pip or poetry. It automatically downloads 
  and manages Python versions for you.
* **Cons:** It's relatively new, though it is rapidly becoming the new industry standard.

### 4. `pipenv` (The Older "All-in-One")
* **What it is:** An officially recommended tool from a few years ago that combined `pip` and virtual environments.
* **What it uses:** `Pipfile` and `Pipfile.lock`
* **Pros:** Brought lockfiles to Python before Poetry did.
* **Cons:** Very slow dependency resolution. Most people who used to use `pipenv` have moved to `poetry` or `uv`.