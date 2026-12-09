# CIV Data Foundations – Programming

Python programming notebooks for the Certificate IV Data Foundations course at Kangan Institute.

You'll run these notebooks in **Google Colab**: a free, browser-based Jupyter Notebook environment. There's nothing to install on your computer.

> **About the pictures in this guide:** they are simplified drawings of the screens. Red boxes and numbered red circles show where to click, in order. The real screens may look slightly different, but the buttons and menu names are the same.

---

## Contents

1. [Part 1: Create a Google Colab account](#part-1-create-a-google-colab-account)
2. [Part 2: Import the course notebooks into Colab](#part-2-import-the-course-notebooks-into-colab)
3. [Part 3: How to use a Jupyter Notebook](#part-3-how-to-use-a-jupyter-notebook)
4. [Notebook list](#notebook-list)
5. [Troubleshooting](#troubleshooting)

---

## Part 1: Create a Google Colab account

Colab doesn't have its own account. It uses your **Google account**, so if you already have Gmail you can skip to step 4.

1. Go to <https://accounts.google.com/signup>.
2. Enter your first and last name, then click **Next**.
3. Follow the prompts to enter your date of birth, choose a Gmail address, set a password and add a recovery phone number or email. Then accept the terms.

   <img src="img/readme/01_google_signup.png" alt="Google sign-up page: type your name, then click Next" width="700">
4. Go to <https://colab.research.google.com>.
5. Click **Sign in** (top-right corner) and sign in with your Google account.

   <img src="img/readme/02_colab_signin.png" alt="Colab home page with the Sign in button in the top-right corner" width="700">
6. You'll see the **Open notebook** window. That means Colab is ready to use. Close it for now, or go straight on to Part 2.

> **Tip:** Some school or work Google accounts have Colab turned off by the administrator. If you see an access error, sign in with a personal Gmail account.

---

## Part 2: Import the course notebooks into Colab

The notebooks live in this GitHub repository:

```
https://github.com/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming
```

### Option A: Open from GitHub inside Colab (recommended)

1. Go to <https://colab.research.google.com> and sign in.
2. In the **Open notebook** window, click the **GitHub** tab.
   (If the window isn't showing, go to **File → Open notebook**.)
3. Paste this URL into the search box and press **Enter**:
   ```
   https://github.com/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming
   ```
4. Check that the **Branch** dropdown is set to `master`.
5. You'll see a list of all `.ipynb` files. Click the one you want, for example `01_Introduction.ipynb`.

   <img src="img/readme/03_open_from_github.png" alt="Open notebook window: GitHub tab, paste the link, check branch is master, click a notebook" width="760">
6. The notebook opens in Colab.

### Option B: Use the direct "Open in Colab" links

Click any **Open in Colab** badge in the [Notebook list](#notebook-list) below. It opens that notebook in Colab straight away.

### ⚠️ Important: save your own copy

A notebook opened from GitHub is a **temporary, read-only copy**. If you close the tab without saving, **your work is lost**.

To keep your work:

1. In Colab, go to **File → Save a copy in Drive** (or click the **Copy to Drive** button near the top).

   <img src="img/readme/04_save_copy_in_drive.png" alt="File menu open with Save a copy in Drive highlighted" width="700">
2. Colab saves the copy to a folder called **Colab Notebooks** in your Google Drive and opens it in a new tab.
3. **Work in the new tab.** You'll know you're in your copy because the title starts with `Copy of …`. You can rename it by clicking the title.

   <img src="img/readme/05_your_copy.png" alt="Notebook title starting with Copy of, meaning it is your own copy" width="700">

Next time, open your saved copy from <https://drive.google.com> → **Colab Notebooks**, or from Colab via **File → Open notebook → Google Drive**.

### Option C: Download and upload manually

1. On the GitHub page, click the green **Code** button → **Download ZIP**, then unzip the file on your computer.

   <img src="img/readme/13_github_download_zip.png" alt="GitHub page with the green Code button and Download ZIP highlighted" width="700">
2. In Colab, go to **File → Upload notebook** and choose the `.ipynb` file you want.

### Notebooks that use files (07 and Assessment 2)

`07_File_Manipulation.ipynb` and `Assessment_2.ipynb` read and write text files in your Google Drive (for example `/content/drive/My Drive/example.txt`). Before running those cells, connect Colab to your Drive by running:

```python
from google.colab import drive
drive.mount('/content/drive')
```

A pop-up will ask you to choose your Google account and allow access. Click **Allow**. Your Drive is then available at `/content/drive/My Drive/`.

<img src="img/readme/06_mount_drive.png" alt="Pop-up asking to connect to Google Drive, with the Connect to Google Drive button highlighted" width="700">

> **Note on images:** Some notebooks show pictures from the `img/` folder. These may not show up when you open a notebook in Colab, because Colab only loads the notebook itself and not the folders next to it. The code still works. To see the pictures, view the notebook on GitHub.

---

## Part 3: How to use a Jupyter Notebook

A Jupyter Notebook (`.ipynb`) is an interactive document made up of **cells**. Colab is one way of running Jupyter Notebooks; the ideas below work the same in JupyterLab, VS Code and other tools.

### 3.1 What's on the screen

<img src="img/readme/07_notebook_parts.png" alt="A Colab notebook with numbered labels: add cell buttons, connected indicator, text cell, code cell, run button and output" width="820">

### 3.2 The two types of cell

| Cell type | What it holds | How it looks |
|---|---|---|
| **Text (Markdown)** | Explanations, headings, instructions, images | Formatted text |
| **Code** | Python code you can run | Grey box with a ▶ play button on the left |

### 3.3 Running code

- Click the **▶ play button** on the left of a code cell, **or**
- Click inside the cell and press **Shift + Enter** (runs the cell and moves to the next one), **or**
- Press **Ctrl + Enter** (⌘ + Enter on Mac) to run the cell and stay on it.

The output appears directly below the cell:

```python
print("Hello, world!")
```
```
Hello, world!
```

The first time you run code, Colab takes a few seconds to **connect to a runtime** (a computer in the cloud that runs your Python). You'll see **Connecting…** then a green tick ✔ and **RAM/Disk** in the top-right.

### 3.4 Run cells in order ⚠️

The notebook remembers variables **from cells you have already run**, not from cells you've only read. If you skip a cell, later cells may fail.

```python
# Cell 1
name = "Alex"
```
```python
# Cell 2
print("Hi", name)   # NameError if Cell 1 hasn't been run!
```

The number in square brackets next to a cell, e.g. `[3]`, shows the order cells were run in. A blank `[ ]` means the cell hasn't been run yet.

<img src="img/readme/08_run_in_order.png" alt="Left: Cell 1 skipped causes a NameError. Right: cells run in order print Hi Alex" width="760">

**Quick fix:** **Runtime → Run before** runs every cell above the current one. **Runtime → Run all** runs the whole notebook.

### 3.5 Programs that ask for input

Many exercises use `input()`. When you run one, a **text box appears under the cell**. Type your answer and press **Enter**. The cell keeps running (shown by a spinning icon) until you do, and **no other cell can run while it waits**.

```python
age = input("How old are you? ")
print("You are", age)
```

<img src="img/readme/09_input_box.png" alt="A text box under the cell where you type your answer and press Enter" width="700">

### 3.6 Adding, editing and moving cells

| Action | How (Colab) |
|---|---|
| Add a code cell | **+ Code** button (top-left), or hover between cells |
| Add a text cell | **+ Text** button |
| Edit a cell | Click inside it (double-click for text cells) |
| Move a cell | ↑ / ↓ arrows in the cell's toolbar (top-right of the cell) |
| Delete a cell | 🗑 icon in the cell's toolbar |
| Undo a deleted cell | **Edit → Undo delete cells** |

<img src="img/readme/10_cell_toolbar.png" alt="Cell toolbar with the move up/down arrows and the delete (bin) icon highlighted" width="700">

### 3.7 Writing text cells (Markdown basics)

```markdown
# Heading 1
## Heading 2
**bold**  *italic*  `code`
- bullet point
1. numbered item
[link text](https://example.com)
```

Press **Shift + Enter** to see the formatted result.

### 3.8 Useful keyboard shortcuts (Colab)

| Shortcut | Action |
|---|---|
| `Shift + Enter` | Run cell and move to next |
| `Ctrl + Enter` | Run cell and stay |
| `Ctrl + M` then `A` | Insert code cell **above** |
| `Ctrl + M` then `B` | Insert code cell **below** |
| `Ctrl + M` then `D` | Delete cell |
| `Ctrl + M` then `M` | Change cell to text |
| `Ctrl + M` then `Y` | Change cell to code |
| `Ctrl + /` | Comment / uncomment selected lines |
| `Ctrl + M` then `H` | Show all shortcuts |

On a Mac, use **⌘** instead of **Ctrl**.

### 3.9 Restarting and stopping

- **Stuck cell / infinite loop:** click the ⏹ stop button on the cell, or **Runtime → Interrupt execution**.
- **Start fresh (clear all variables):** **Runtime → Restart session**. Then run your cells again from the top.
- **Clear outputs:** **Edit → Clear all outputs**.

<img src="img/readme/11_runtime_menu.png" alt="Runtime menu with Run all, Run before, Interrupt execution and Restart session highlighted" width="700">

### 3.10 Saving your work

- Colab autosaves **your Drive copy** every few minutes. You can also press **Ctrl + S**.
- To download a notebook to your computer: **File → Download → Download .ipynb**.

  <img src="img/readme/12_download_ipynb.png" alt="File menu, then Download, then Download .ipynb" width="640">
- To submit a notebook as an assessment, download the `.ipynb` file and upload it where your teacher asks, or share the Drive copy with **Share** (top-right).

---

## Notebook list

Work through the notebooks in order. Remember to **File → Save a copy in Drive** after opening each one.

| # | Notebook | Open |
|---|---|---|
| 01 | Introduction | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/01_Introduction.ipynb) |
| 02 | Sequence & Selection | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/02_Sequence_Selection.ipynb) |
| 02 | Sequence & Selection – Extension | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/02_Sequence_Selection_Extension.ipynb) |
| 03 | Iteration 1 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/03_Iteration_1.ipynb) |
| 03 | Iteration 1 – Extension | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/03_Iteration_1_Extension.ipynb) |
| 03 | Iteration 2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/03_Iteration_2.ipynb) |
| 04 | Lists, Tuples & Dictionaries | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/04_Lists_Tuples_Dictionaries.ipynb) |
| 04 | Lists, Tuples & Dictionaries – Extension | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/04_Lists_Tuples_Dictionaries_Extension.ipynb) |
| 05 | Functions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/05_Functions.ipynb) |
| 05 | Functions – Extension | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/05_Functions_Extension.ipynb) |
| 06 | Practice Assessment | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/06_Practice_Assessment.ipynb) |
| 06 | Practice Assessment 2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/06_Practice_Assessment_2.ipynb) |
| 07 | File Manipulation *(needs Google Drive mounted)* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/07_File_Manipulation.ipynb) |
| — | Assessment 2 *(needs Google Drive mounted)* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Digital-Initiatives-Kangan-Institute/CIV-Data-Foundations-Programming/blob/master/Assessment_2.ipynb) |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `NameError: name '...' is not defined` | You skipped a cell. Use **Runtime → Run before**, then try again. |
| Cell keeps spinning and nothing happens | It's probably waiting for `input()`. Look for a text box under the cell. Otherwise press ⏹ to stop it. |
| "Runtime disconnected" | Colab disconnects after a period of inactivity. Click **Reconnect**, then re-run your cells from the top. Your code is kept; only variables are lost. |
| My changes disappeared | You were probably editing the temporary GitHub copy. Always use **File → Save a copy in Drive** first. |
| `FileNotFoundError` with `/content/drive/...` | Mount Google Drive first (see [Notebooks that use files](#notebooks-that-use-files-07-and-assessment-2)), and check the file exists in **My Drive**. |
| Can't find the repo in the GitHub tab | Check the URL is pasted exactly and the branch is set to `master`. |
| Colab is blocked on my account | Sign in with a personal Gmail account instead. |
