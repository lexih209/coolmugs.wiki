Welcome to the coolmugs wiki! 

Website: [coolmugs](https://storage.googleapis.com/cs351-resume26/index.html)

<img width="100" alt="homemug" src="https://github.com/user-attachments/assets/f62ed826-3297-41ee-93c4-1d85b6763cbe" />


***
 
any significant CSS and JavaScript/React functionality you implemented.

Overall Architecture:
Coolmugs has a singular index.html file as the entry point. React gets loaded via Vite and makes the app inside the root element. Below is the application structure:

```text
index.html
    ↓
main.jsx
    ↓
App.jsx
    ├── navigationbar.jsx
    │    ├── Home
    │    ├── Shop
    │    ├── Account
    │    └── Cart
    │
    └── renderView()
         ├── Home.jsx
         ├── Shop.jsx
         │    └── ProductCard click
         │         └── ProductsDetail.jsx
         ├── Account.jsx
         │    └── CreateAccount.jsx
         └── Cart.jsx

```
   
Components Created:

* CartItem.jsx
  
   displays each item in the cart as well as controls for adjusting quantity/removing item.
* FeaturedProducts.jsx

   carousel style product showcase feature on homepage, filters products via featured-product boolean variable.
* navigationbar.jsx

   allows users to navigate between the Home, Shop, Account, and Cart views with cart count previewed.

* productCard.jsx

   displays initial details about mug, clicking a card opens product detail view
* productList.jsx

   receives product data from products.json and displays each product using .map()


***

Significant JS/React/CSS Functionality

React state is used to control cart contents, current view, product options, the selected product, and form data. .map() is used to render product and cart data. Additionally .filter() is used for featured products as well as cart removal functionality. The shopping cart has multiple functions such as quantity adjusting, addition/removal of items, as well as subtotal calculation. The account creation form has required fields with validation safeguards implemented (see createAccount demo). Responsive functionality was implemented with bootstrap including mobile layout, spacing, the navbar, and more. Custom CSS was used for the site's color theme, fonts, homepage styles, as well as to customize the responsive featured products carousel.
