<div align="center">

# 🔧 myPolyfills

**A deep dive into JavaScript Prototypes & Polyfills — hand-crafted from scratch.**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-Compatible-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()

[View Repo](https://github.com/Abhishek278604/myPolyfills) · [Report Bug](https://github.com/Abhishek278604/myPolyfills/issues) · [Request Feature](https://github.com/Abhishek278604/myPolyfills/issues)

</div>

---

## 📖 About the Project

`myPolyfills` is a focused JavaScript repository dedicated to understanding how core JS built-in methods work under the hood — by implementing them manually using **prototypes** and **polyfills**.

Whether you're preparing for interviews, strengthening your JavaScript fundamentals, or just curious about how `map`, `reduce`, or `flat` actually work — this repo has you covered.

> _"The best way to understand a tool is to build it yourself."_

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **JavaScript (ES6+)** | Core language for all polyfill implementations |
| **Prototypal Inheritance** | Extending native objects via `Array.prototype`, `String.prototype`, etc. |
| **Vanilla JS** | Zero dependencies — pure JavaScript, nothing else |
| **Node.js** | Runtime environment for executing and testing files locally |

> ✅ No frameworks. No libraries. No build tools. Just pure JavaScript.

---

## 📂 Files & Features

### `mypolyfill-Array1.js` &nbsp; ✅ Latest

Custom polyfills and prototype extensions for **n-level nested arrays of numbers**.

| Polyfill | Description |
|---|---|
| **Flatten** | Recursively flattens an array of any nesting depth |
| **Mean** | Calculates arithmetic mean to **6 decimal places** |
| **Median** | Calculates median value to **6 decimal places** |
| **Mode** | Determines the most frequently occurring value(s) |

---

## 🚀 Getting Started

No installation or setup required — just clone and run.

### Prerequisites

- [Node.js](https://nodejs.org/) installed on your machine, **or**
- Any modern browser's Developer Console

### Usage

```bash
# Clone the repository
git clone https://github.com/Abhishek278604/myPolyfills.git

# Navigate into the project
cd myPolyfills

# Run a specific file
node mypolyfill-Array1.js
```

Alternatively, paste any file's content directly into your **browser DevTools console** and experiment in real time.

---

## 🧠 Concepts Covered

```
myPolyfills
├── Prototypal Inheritance       → Extending built-in objects via .prototype
├── Polyfills                    → Custom re-implementations of native methods
├── Array Methods
│   ├── forEach
│   ├── map
│   ├── reduce
│   └── flat (n-level deep)
└── Statistical Algorithms
    ├── Mean   (6 decimal precision)
    ├── Median (6 decimal precision)
    └── Mode
```

---

## 🗺️ Roadmap

- [x] Flatten n-level nested arrays
- [x] Statistical methods: Mean, Median, Mode
- [ ] `filter` polyfill
- [ ] `find` & `findIndex` polyfills
- [ ] `every` & `some` polyfills
- [ ] `bind`, `call`, `apply` polyfills
- [ ] `Promise` polyfill

---

## 💡 Why Build Polyfills?

- Deepens your understanding of **how native JS methods really work**
- Builds stronger intuition around **prototypal inheritance**
- Sharpens your **algorithm and problem-solving skills**
- Great preparation for **technical interviews** 🎯
- Helps you write more predictable, performant code

---

## 🤝 Contributing

Contributions are always welcome! If you'd like to add your own polyfill or improve an existing one:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/my-polyfill`)
3. Commit your changes (`git commit -m 'Add my-polyfill'`)
4. Push to the branch (`git push origin feature/my-polyfill`)
5. Open a Pull Request

---

## 📬 Stay Updated

This repo is actively maintained and expanding.  
**⭐ Star the repo** to get notified when new polyfills drop — keep visiting for updates!

---

## 👤 Author

**Abhishek** — [@Abhishek278604](https://github.com/Abhishek278604)

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">
  <sub>Built with ❤️ and vanilla JavaScript</sub>
</div>
