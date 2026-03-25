# 🌍 Currency Converter App

A sleek, responsive, and functional currency converter built with vanilla JavaScript. This application fetches real-time exchange rates from a live API to provide accurate financial conversions.

## 🚀 Live Demo
[View the Live Project Here](https://your-username.github.io/your-repo-name/)

---

## 🛠️ Features
- **Real-Time Data:** Fetches the latest exchange rates using the `Open Exchange Rates API`.
- **Smart Conversions:** Utilizes base-rate logic to convert between any two supported currencies (e.g., EUR to DKK).
- **Professional UI:** Styled with CSS Root variables for high maintainability and a modern aesthetic.
- **Auto-Formatting:** Uses the `Intl.NumberFormat` API to display localized currency symbols ($, €, kr., etc.).
- **Validation:** Built-in error handling for invalid or negative inputs.

---

## 🏗️ Core Logic Explained
As a developer, I focused on several key programming principles for this project:

### 1. Asynchronous Data Handling
I used the `fetch` API combined with `async/await` to ensure a smooth user experience while retrieving data from an external server.

### 2. Object Manipulation
The application parses a complex JSON object from the API. I used `Object.keys()` to dynamically populate the dropdown menus, ensuring the UI stays updated if the API adds new currencies.

### 3. Mathematical Ratio Formula
Since the API provides rates relative to USD, I implemented the following cross-conversion logic:
$$Result = (Amount / Rate_{From}) \times Rate_{To}$$

---

## 💻 Tech Stack
* **Frontend:** HTML5, CSS3 (Flexbox, CSS Variables)
* **Logic:** JavaScript (ES6+, Fetch API, DOM Manipulation)
* **API:** [Open Exchange Rates API](https://open.er-api.com/)

---

## 📖 How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
