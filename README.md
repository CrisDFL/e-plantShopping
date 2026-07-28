# Paradise Nursery — E-Commerce Plant Shopping App

**Repository Name:** e-plantShopping

**Project Name:** Paradise Nursery

**Author:** Cristhian Fabra / CrisDFL

**Live Demo:** [https://crisdfl.github.io/e-plantShopping/]
---

## 🌿 Description

**Paradise Nursery** is a modern React front-end e-commerce application designed for indoor plant enthusiasts. The application offers an intuitive interface where users can explore a curated catalog of indoor plants grouped into multiple functional categories (Air Purifying, Aromatic, Insect Repellent, Medicinal, and Low Maintenance).

Users can seamlessly add plants to their shopping cart, dynamic badge indicators update in real-time, and state management is seamlessly handled across components using **Redux Toolkit**. The application includes full shopping cart capabilities, such as updating item quantities, calculating subtotals and grand totals, and managing cart items efficiently.

---

## ✨ Features

### 1. Landing Page
* **Company Branding:** Displays the company name (*Paradise Nursery*) and an engaging introduction about its mission.
* **Background Image:** Visually attractive full-screen background styled in `App.css`.
* **Call to Action:** Features a "Get Started" button directing users to the Product Listing page.

### 2. Product Listing Page (`ProductList.jsx`)
* **Categorized Catalog:** Displays over 6 unique plant species organized across distinct categories.
* **Plant Details:** Showcases a thumbnail image, plant name, description, and price for each item.
* **Interactive Cart Actions:** 
  * "Add to Cart" button updates the global cart state.
  * Disables the "Add to Cart" button once an item has been added.
* **Global Navigation Header:** Contains dynamic links to navigate between Home, Products, and Shopping Cart.

### 3. Header & Dynamic Navigation
* **Global Navbar:** Accessible from both product listing and cart views.
* **Dynamic Cart Badge:** Displays a real-time count of total items in the shopping cart (`calculateTotalQuantity`).

### 4. Shopping Cart Page (`CartItem.jsx`)
* **Cart Summary:** Shows total plant count and total cost computed dynamically.
* **Itemized List:** Lists all selected plants with thumbnails, titles, unit prices, and sub-totals.
* **Quantity Control:**
  * **Increment (+)** and **Decrement (-)** buttons update item quantities and top header counts.
  * Decrementing quantity to zero or pressing **Delete** removes the product completely.
* **Checkout Action:** "Checkout" button displays a "Coming Soon" notification alert.
* **Continue Shopping:** Quickly returns the user to the plant catalog.

---

## 🛠️ Tech Stack & Architecture

* **Frontend Framework:** React.js (Hooks, Functional Components)
* **State Management:** Redux Toolkit (`@reduxjs/toolkit`, `react-redux`) via `CartSlice.jsx`
* **Styling:** Modular CSS & Inline Flexbox layouts (`App.css`, `ProductList.css`, `CartItem.css`)
* **Deployment:** GitHub Pages

---

## 📂 Project Structure

```text
e-plantShopping/
├── public/
├── src/
│   ├── assets/
│   ├── AboutUs.jsx          # Company description and background component
│   ├── App.css              # Main application styling (Background image, general layout)
│   ├── App.jsx              # Landing page component and main view router state
│   ├── CartItem.css         # Styling for Shopping Cart page
│   ├── CartItem.jsx         # Shopping Cart component (calculates totals, handles quantity change)
│   ├── CartSlice.jsx        # Redux slice managing shopping cart state (addItem, removeItem, updateQuantity)
│   ├── ProductList.css      # Grid layout styling for product cards
│   ├── ProductList.jsx      # Plant listing component (categories, product grid, navbar)
│   ├── main.jsx             # React entry point with Redux Provider integration
│   └── store.js             # Redux store configuration
├── package.json
└── README.md
```

## Screenshots
<img width="1836" height="921" alt="image" src="https://github.com/user-attachments/assets/208792b2-c734-422b-8330-d99a189962f0" />
<img width="1843" height="876" alt="image" src="https://github.com/user-attachments/assets/9980a90f-17d6-419d-a689-1da40709c2c4" />

