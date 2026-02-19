# 💱 Currency Converter — Frankfurter API

A fully client-side Currency Converter built with pure HTML, CSS, and JavaScript. Convert between currencies and view a **30-day rate history chart** — completely free, no API key required.

---

## ✨ Features

- 💱 **Live Conversion** — Convert any amount between supported currencies instantly
- 📈 **30-Day History Chart** — Line chart drawn with pure Canvas (no libraries)
- 📅 **History Table** — Shows the last 12 days of exchange rates
- 🔄 **Swap Button** — Switch From/To currencies with one click
- ⚡ **AbortController** — Cancels old requests when user clicks quickly
- 🌐 **No API Key** — Uses the free Frankfurter (ECB) public API
- ⌨️ **Keyboard Support** — Press `Enter` on amount to convert
- 📱 **Responsive** — Works on mobile and desktop

---

## 🚀 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/Adnan-Ghiyath/Certificate-generator.git
   ```
2. Open `Currency Converter — Public API (Frankfurter).html` in your browser
3. Select the **From** and **To** currencies from the dropdowns
4. Enter an amount and click **Convert** or press `Enter`
5. View the conversion result + 30-day chart + rate history table

---

## 🔗 API Used

| API | Purpose | Cost |
|-----|---------|------|
| [Frankfurter](https://api.frankfurter.dev/) | ECB daily exchange rates | Free |

> Supports European currencies (ECB reference rates). No account or API key needed. ✅

**Endpoints used:**

| Endpoint | Purpose |
|----------|---------|
| `/v1/currencies` | Load all supported currencies |
| `/v1/latest?base=X&symbols=Y` | Get current exchange rate |
| `/v1/YYYY-MM-DD..?base=X&symbols=Y` | Get 30-day rate history |

---

## 📁 Project Structure

```
Currency Converter.html    # Main HTML structure
Style.css                  # All styles and responsive layout
JavaScript.js              # API calls, chart drawing, UI logic
```

---

## ⚙️ How It Works

```
Page loads
    ↓
Load currencies → fill dropdowns
    ↓
Auto-run first conversion (USD → AED)
    ↓
User converts → fetch latest rate → show result
    ↓
Fetch 30-day history → draw Canvas chart + table
```

**Key JavaScript concepts used:**
- `fetch()` + `async/await`
- `AbortController` to cancel stale requests
- `response.ok` check for HTTP error handling
- Pure **Canvas API** for line chart (no Chart.js or any library)
- ES Modules (`type="module"`)

---

## 🛠️ Built With

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

- Pure Vanilla JavaScript (ES Modules)
- Canvas API for chart rendering
- Zero dependencies — no npm, no frameworks
- Frankfurter (free, open ECB exchange rate API)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Made with ❤️ by [Adnan-Ghiyath](https://github.com/Adnan-Ghiyath)
