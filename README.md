# StyleCart

   StyleCart is a static fashion storefront for browsing clothing for men, women, and kids. It is a front-end demo built with HTML, CSS, and JavaScript — no build step or server is required.

## Features

- **Home page** with a rotating hero slideshow, category cards, and a new-arrivals grid
- **Category pages** for Men, Women, and Kids, each with product cards and prices in INR
- **Navigation dropdowns** that open on hover on desktop and on tap on smaller screens
- **Search** that highlights matching sections as you type
- **Add to cart** that shows a confirmation and updates the cart count in the header
- **About** and **Contact** sections, including a contact form that confirms the message was sent

## Project structure

```
Fashion/
├── index.html      Home page (hero, categories, arrivals, brands, about, contact)
├── mens.html       Men's collection
├── women.html      Women's collection
├── kids.html       Kids' collection
├── style.css       Home page styles
├── mens.css        Men's page styles
├── women.css       Women's page styles
├── kids.css        Kids' page styles
├── script.js       Slideshow, search, cart count, dropdowns, contact form
├── images/         Product and banner images
└── README.md
```

## How to run

Open `index.html` in a browser. No install or build is needed.

From this folder you can also start a simple local server:

```bash
# Python 3
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Pages

| Page | File | What it shows |
| --- | --- | --- |
| Home | `index.html` | Slideshow, shop-by-category, new arrivals, brands, about, contact |
| Men | `mens.html` | T-shirts, formal shirts, kurtas, blazers, jeans, trousers, cargos, pajamas |
| Women | `women.html` | Sarees, kurtas, tops, dresses, palazzos, and related styles |
| Kids | `kids.html` | Shorts, tops, t-shirts, pajamas, skirts, party wear |

Category links in the header and on the home page go to these collection pages. Product prices are shown in rupees (₹).

## Scripts

`script.js` is loaded on the home page and handles:

- The hero slideshow (advances every 3 seconds)
- Live search highlighting
- The cart count when **Add to Cart** is clicked
- Dropdown menus for Men, Women, and Kids
- The contact form submit message

Cart updates stay in the page for the current visit. Nothing is saved to a backend or browser storage.
