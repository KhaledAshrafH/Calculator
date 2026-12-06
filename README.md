<div align="center">

<img src="assets/Calculator-cover-rounded.png" alt="Calculator cover" width="100%" />

# Calculator

**A browser calculator in plain HTML, CSS and JavaScript: a 4×4 keypad on a frosted card, decimals and chained expressions with normal operator precedence, and one-tap Clear All.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/calculator"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Calculator/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Calculator** is a small, dependency-free calculator and one of the first front-end projects in this profile. The keypad is an HTML table of buttons. Each press appends a character to the display, and **=** evaluates the whole expression, so `12+7*3` gives **33**, not 57.

| | |
|---|---|
| 🔢 **Keys** | Digits 0–9, `.`, `+`, `-`, `*`, `/`, `=`, **Clear All** |
| 🧮 **Evaluation** | The full expression at once, with normal operator precedence |
| 🎨 **Look** | Translucent card centred on a full-screen desk photo, grey keys that darken on hover |
| 📦 **Dependencies** | None: three files and one image, no build step |

## 📸 Screenshots

| Typing an expression | After **=** |
|:-:|:-:|
| <img src="assets/calculator.png" alt="Calculator showing 128*4.5 on the display" width="420" /> | <img src="assets/result.png" alt="Calculator showing the result 576" width="420" /> |

## 🔄 How It Works

```mermaid
flowchart LR
    A[Key pressed<br/>onclick] --> B["insertElem(key)<br/>append to display"]
    B --> C{Which key?}
    C -- digit or operator --> B
    C -- "=" --> D["Equal()<br/>eval(display text)"]
    C -- Clear All --> E["Clear()<br/>empty the display"]
    D --> F[Result shown<br/>and can be extended]
```

The display is read-only (`disabled`), so the keypad is the only input. Because `Equal()` hands the text to JavaScript's `eval()`, the result follows JavaScript number rules:

| Typed | Shows | Why |
|---|---|---|
| `12+7*3` | `33` | `*` before `+` |
| `7/2` | `3.5` | Decimal division |
| `-5*3` | `-15` | A leading `-` makes a negative number |
| `0.1+0.2` | `0.30000000000000004` | Floating-point rounding |
| `1/0` | `Infinity` | No divide-by-zero check |
| `2**10` | `1024` | Two `*` presses make JavaScript's power operator |

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Markup** | HTML5 (keypad built as a table of buttons) |
| **Styling** | CSS3 (centred translucent card, hover states, full-screen background photo) |
| **Logic** | Vanilla JavaScript: `insertElem()`, `Equal()`, `Clear()` with inline `onclick` handlers |

## 📁 Project Structure

```text
Calculator
├── index.html     # display and keypad (table of buttons)
├── Style.Css      # card, keys and background
├── Script.JS      # insertElem(), Equal(), Clear()
└── Images/1.jpg   # background photo
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/Calculator.git
cd Calculator
```

On **Windows or macOS**, open `index.html` in a browser. On **Linux**, or to host it on GitHub Pages, first give the files the names `index.html` asks for:

```bash
git mv Style.Css style.tmp && git mv style.tmp style.css
git mv Script.JS script.tmp && git mv script.tmp script.js
```

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
