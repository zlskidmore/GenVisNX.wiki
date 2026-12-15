**TL;DR.** Paste these into a terminal, then open **<http://localhost:8800>**.

```bash
git clone https://github.com/zlskidmore/GenVisNX.git
cd GenVisNX
python3 serve.py
```

That's all of it. There is nothing to build, and no packages to install. The commands are for macOS and Linux.

---

## What you need first

| Need | Why | Check you have it |
|---|---|---|
| **git** | Downloads the code | `git --version` |
| **Python 3** (3.9 or newer) | Runs the small web server. It uses only what comes with Python | `python3 --version` |
| **A web browser** | The app is a set of web pages | |
| **Internet access** | The pages load D3 (the plotting library), fonts and icons from the web | |

**On a Mac, missing git or Python?** One command installs both (Apple's Command Line Tools):

```bash
xcode-select --install
```

**Not needed for the demo:** uv, Node.js or the gene annotation download. Those are for your own data and for
development.

---

## The steps, and why

### 1. Get the code (first time only)

```bash
git clone https://github.com/zlskidmore/GenVisNX.git
```

**Why:** this copies the project to your computer. The demo data and its gene files come with it, which is why there's
no build step.

### 2. Go into the folder

```bash
cd GenVisNX
```

**Why:** the next command looks for `serve.py` in the folder you're in.

### 3. Start the app

```bash
python3 serve.py
```

**Why:** browsers won't let a page opened by double-clicking load its data files, so something has to serve them. This
does, and it answers only your own computer. Leave the terminal window open: closing it stops the app.

### 4. Open it

Go to **<http://localhost:8800>**.

**Why that address:** `localhost` means "this computer", and 8800 is the port `serve.py` uses.

### 5. Stop it

Press **Ctrl+C** in the terminal.

**Next time** you only need steps 2 to 4.

---

## What you're looking at

A **made-up** cohort: 60 samples from 48 invented subjects with colorectal cancer, non-small cell lung cancer or
melanoma. It covers seven chromosomes, to keep the download small. It's for trying the app, not for learning biology:
[what's real and what isn't](https://github.com/zlskidmore/GenVisNX/blob/main/demo/README.md).

Three things to try:

1. **Cohort:** filter `cancer_type` to one cancer, then open another page. The filter comes with you.
2. **Oncoprint:** click *KRAS* to see its mutations pile up at G12.
3. **Structural variants:** click a chromosome to unroll it.

---

## Something wrong?

| You see | Do this |
|---|---|
| `command not found: git` or `python3` | Install them: see [What you need first](#what-you-need-first) |
| `can't open file … serve.py` | You're in another folder: `cd GenVisNX` first |
| `Can't use port 8800` | Something else is using it. Run `python3 serve.py 8801` and open <http://localhost:8801> |
| The page loads but the plots don't | Check your internet connection: D3 comes from the web |

**Ready for your own data?** Start with
[How your data gets in](https://github.com/zlskidmore/GenVisNX#4-how-your-data-gets-in) in the README.
