Included both shop and home page mobile readiness screenshots


**# PC View:**
<img width="850" alt="PC VIEW-HOME" src="https://github.com/user-attachments/assets/0f7845f4-4d5a-42d6-960d-96cc1d7853fa" />

<img width="850" alt="PC VIEW-SHOP" src="https://github.com/user-attachments/assets/fcb45da5-a142-4e9a-a023-727fdbe90a4a" />



**# Medium View/Half Screen:**


<img width="600" alt="MEDIUM VIEW-HOME" src="https://github.com/user-attachments/assets/d514dd10-dade-4f5b-8b83-96411c7a7fb0" />

<img width="600" alt="MEDIUM VIEW-SHOP" src="https://github.com/user-attachments/assets/5ef554e6-ae05-41ac-a9ca-241f9007e400" />




**# Mobile View**

Note: Navigation buttons collapse into a menu

<img width="500" height="1020" alt="MOBILE VIEW-HOME" src="https://github.com/user-attachments/assets/54bf3cc4-36d6-4128-951a-f8974f361c9c" />

<img width="490" height="1016" alt="MOBILE VIEW-SHOP" src="https://github.com/user-attachments/assets/f63b32d3-94c1-4581-97dd-4abf604fe378" />


***



Bootstrap is utilized throughout the entire site to be able to dynamically adjust screen size. col-6 col-md-4 col-xl-3 was used for product cards, showing 2 items side by side for mobile, 3 for medium screens, and 4 for large screens/pc. The navbar-expand-lg class was used for the navigation size adjustments, and in medium/small views it collapses into a button menu. Bootstrap utility classes used include g-4, py-4, mb-3, d-flex, and text-center which were used for layout/alignment as well as responsive spacing. Additionally custom CSS was utilized to add the featured products section on the homepage, as well as make it scrollable on mobile. The carousel also uses the d-xl-none class via Bootstrap so that arrow/scroll functionality only shows for medium and small screens. The scroll buttons use scrollBy() to navigate the products in this feature as well.
