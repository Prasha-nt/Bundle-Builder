
# 📦 Bundle Builder UI

A static "Bundle Builder" web UI built using **HTML**, **CSS**, and **JavaScript** – simulating a Shopify-style bundle builder experience. Users can select products, track bundle progress, view discounts, and see a dynamic bundle summary.

---

## 📁 Folder Structure

```
bundle-builder/
├── index.html          # Main structure (HTML)
├── style.css           # Styling (CSS)
├── script.js           # Interactivity (JavaScript)
├── README.md           # Project info
└── assets/             # Images & icons
    ├── product-1.jpg
    ├── product-2.jpg
    ├── ...
```

---

## 🛠️ Features

- 🧱 Responsive Product Grid Layout (CSS Grid)
- ✅ Toggle-style "Add to Bundle" buttons
- 📊 Dynamic progress bar & sidebar
- 💰 Discount logic: 30% off on 3+ items
- 🧾 Subtotal price updates in real time
- 🛒 Bundle button activates at 3+ items
- 📱 Fully mobile responsive

---

## 🧪 How to Run

1. Clone or Download the repo
2. Open `index.html` in your browser
3. All interaction is handled in `script.js`

---

## 🧠 Tech Stack

- HTML5
- CSS3 (Flexbox & Grid)
- JavaScript (Vanilla)

---


### Sample CSS:
```css
.product-card button {
  background-color: white;
  color: white;
}

.product-card button:hover {
  background-color: black;
  color: white;
}

.product-card button.selected {
  background-color: #444444;
  color: white;
}
```

---

## ✍️ Author

**Prashant Gupta**

---

## 📃 License

This project is open-source and free to use under the MIT License.
