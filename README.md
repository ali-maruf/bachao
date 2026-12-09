<div align="center">

# 🥐 Bachao · বাঁচাও

**Save good food. Pay less.** &nbsp;·&nbsp; *ভালো খাবার বাঁচান। কম দামে।*

A surplus-food marketplace for Dhaka. Bakeries, sweet shops and restaurants sell their unsold end-of-day food as discounted **Surprise Bags**.

![Status](https://img.shields.io/badge/status-pre--launch%20MVP-f59e0b?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-none-22c55e?style=flat-square)
![Languages](https://img.shields.io/badge/languages-বাংলা%20%7C%20English-6366f1?style=flat-square)

</div>

---

## 📦 What's in this repo

| | File | What it is |
|---|---|---|
| 📘 | [`DESIGN.md`](DESIGN.md) | The MVP design spec: brand directions, information architecture, user flows, design system, screen specs, bilingual microcopy and riskiest assumptions |
| 🏠 | [`prototype/index.html`](prototype/index.html) | The marketing home page |
| 📱 | [`prototype/app.html`](prototype/app.html) | The buyer app screens (see below) |
| 🎨 | [`prototype/assets/tokens.css`](prototype/assets/tokens.css) | Design tokens and components |
| ⚙️ | [`prototype/assets/common.js`](prototype/assets/common.js) | Translations (i18n), icons, mock data and the demo clock |

The prototype is **static and dependency-free**. No build step, no npm install.

## ✨ Buyer app screens

- 🗺️ **Discover**: list and map views of nearby shops
- 🛍️ **Bag detail**: what's in the Surprise Bag, price and pickup window
- 💳 **Checkout** with phone OTP
- 🎟️ **Pickup ticket** to show at the shop
- 🧪 **Prototype states**: empty, offline and payment-failed screens you can switch between

## 🚀 Run it locally

**You need:** Python 3 (already installed on macOS and most Linux; on Windows get it from [python.org](https://www.python.org/downloads/)).

1. **Clone the repo**
   ```bash
   git clone https://github.com/ali-maruf/bachao.git
   cd bachao
   ```
2. **Start a local server**
   ```bash
   python3 -m http.server 4321 --directory prototype
   ```
   > 💡 On Windows, use `python` instead of `python3`.
3. **Open** 👉 <http://localhost:4321>

> 🕖 The demo clock starts at **7:40 PM Dhaka time**, so the pickup windows make sense.
> 🏪 All shops in the prototype are fictional.

## 🗂️ Project structure

```
bachao/
├── DESIGN.md              # 📘 MVP design spec
└── prototype/
    ├── index.html         # 🏠 Marketing home page
    ├── app.html           # 📱 Buyer app screens
    └── assets/
        ├── tokens.css     # 🎨 Design tokens + components
        └── common.js      # ⚙️ i18n, icons, mock data, demo clock
```

---

<div align="center"><sub>Made in Dhaka 🇧🇩 · less waste, more mishti</sub></div>
