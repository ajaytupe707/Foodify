# Foodify

A responsive multi-page restaurant and food ordering website built with HTML, CSS, and JavaScript.

**Live Demo:** [https://foodify-fawn.vercel.app](https://foodify-fawn.vercel.app)

## Screenshots

### Home Page
![Foodify Home Page](assets/screenshots/home.png)

### Menu Page
![Foodify Menu Page](assets/screenshots/menu.png)

### About Page
![Foodify About Page](assets/screenshots/about.png)

### Contact Page
![Foodify Contact Page](assets/screenshots/contact.png)

### Cart Page
![Foodify Cart Page](assets/screenshots/cart.png)

## Features

- **Home Page (`index.html`)** — Hero banner, key highlights, popular dishes, special offer section (`FOOD20`), customer reviews, and newsletter signup.
- **Menu Page (`menu.html`)** — Category filters (Pizza, Burger, Pasta, Biryani, Desserts, All), live search bar, Add to Cart buttons, and dynamic menu management modal (Add, Edit, Delete).
- **About Page (`about.html`)** — Brand story, mission & vision, chef profiles, and restaurant stats.
- **Contact Page (`contact.html`)** — Contact details, business hours, catering section, validated contact form, and embedded Google Map.
- **Cart Page (`cart.html`)** — Dynamic shopping cart powered by `localStorage` with quantity controls, item removal, clear cart, and automatic bill calculation (subtotal, delivery, packaging, discount, total).
- **Dark / Light Mode** — Theme toggle saved in `localStorage` across pages.
- **Responsive Design** — Layouts adapted for desktop, tablet, and mobile screens.

## Tech Stack

- HTML5
- CSS3 (Flexbox, Grid, Media Queries)
- Vanilla JavaScript (DOM Manipulation, `localStorage`, Fetch API)
- Google Fonts (`Poppins`, `Montserrat`, `Great Vibes`, `Allura`, `Lobster`)

## Folder Structure

```text
Foodify/
├── index.html
├── menu.html
├── about.html
├── contact.html
├── cart.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    ├── images/
    └── icons/
```

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/ajaytupe707/Foodify.git
   ```
2. Open the folder in VS Code and launch `index.html` (or use the Live Server extension).
