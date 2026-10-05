## Bootstrap/CSS/JS/React/Vite

Bootstrap 5 was used to for coolmugs responsive CSS framework. I utilized the responsive grid system to customize the product layout [col-6 col-md-4 col-xl-3], in addition to responsive navigation bar functionality and utility classes for sizing/alignment and other display behavior. I used navbar-expand-lg to have the navigation bar collapse for mobile screens, as well as d-xl-none to customize visibility of scroll buttons for the featured products section based on screen size (pc screens would see all items at once, making the scroll buttons irrelevant).

Bootstrap elements were customized using my own CSS, including colors, fonts, product image sizing, buttons, and the responsive Featured Products behavior. 

React was used to create the SPA and its components. React state useState manages the items in the shopping cart, selected products, as well as current view, and product options.

JavaScript array methods .map(), .filter(), and .reduce() are also used for mapping product collections, as well as filtering featured products, and cart actions (removing items/calculating the cart subtotal. 

The project specific views, components, product behavior, cart functionality, and form behavior were created/ modified for the coolmugs webpage.

Vite was used to run the React development environment and as a build tool for the eventual Google Cloud deployment. Vite was also modified for static deployment.

## Google Fonts
I used Google Fonts to import the Galindo and Nunito Sans fonts, particularly selecting Galindo as the stand out branded font for the storefront. 

## Pixabay

Pixabay was used as the source for product photos in the shop. The royalty-free images were selected and assigned to the products contained in products.json. Additionally product details were customized by directly editing the json.

## ChatGPT / AI Use

ChatGPT as well as the integrated gemini feature in google search were both utilized throughout my development process as a troubleshooting, programming, and learning resource. While gemini was helpful for quick clarifications like proper syntax via google search, ChatGPT was the main reference for the bulk of my AI usage. It helped to clarify foundational concepts surrounding the utilization of React, Vite, and Bootstrap. It assisted with suggestions and code generation for portions of the initial project/component structuring as well as code cleanup. ChatGPT was especially relevant in the debugging process and utilized to help with portions of the CSS code, shopping cart logic, and well as the featured products carousel. It additionally helped with code cleanup and organization, ensuring a streamlined development process.
Any AI-related suggestions were reviewed, tested, and potentially modified during the implementation process. I selected/customized coolmugs visual design elements, products, responsive behavior, and the final application structure.  

## Templates

Official Bootstrap component documentation and examples reflect the layout patterns used throughout the webpage which includes the navbar, responsive grid, cards, hero layout, and the three column feature section on the homepage. These patterns were implemented in React and customized with CoolMugs content, styling, product data, and functionality.



## References
---------------------------

[1] Bootstrap, “Grid system,” *Bootstrap 5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/layout/grid/. [Accessed: October 2026].

[2] Bootstrap, “Navbar,” *Bootstrap 5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/components/navbar/. [Accessed: October 2026].

[3] Bootstrap, “Utilities,” *Bootstrap 5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/utilities/api/. [Accessed: October 2026].

[4] Bootstrap, “Cards,” *Bootstrap 5.3 Documentation*. [Online]. Available: https://getbootstrap.com/docs/5.3/components/card/. [Accessed: October 2026].

[5] Bootstrap, “Album example,” *Bootstrap 5.3 Examples*. [Online]. Available: https://getbootstrap.com/docs/5.3/examples/album/. [Accessed: October 2026].

[6] Bootstrap, “Features,” *Bootstrap 5.3 Examples*. [Online]. Available: https://getbootstrap.com/docs/5.3/examples/features/. [Accessed: October 2026].

[7] Bootstrap, “Heroes,” *Bootstrap 5.3 Examples*. [Online]. Available: https://getbootstrap.com/docs/5.3/examples/heroes/. [Accessed: October 2026].

[8] Bootstrap, “Product example,” *Bootstrap 5.3 Examples*. [Online]. Available: https://getbootstrap.com/docs/5.3/examples/product/. [Accessed: October 2026].

[9] React, “React Documentation,” *React*. [Online]. Available: https://react.dev/. [Accessed: October 2026].

[10] React, “useState,” *React*. [Online]. Available: https://react.dev/reference/react/useState. [Accessed: October 2026].

[11] React, “Rendering Lists,” *React*. [Online]. Available: https://react.dev/learn/rendering-lists. [Accessed: October 2026].

[12] React, “Passing Props to a Component,” *React*. [Online]. Available: https://react.dev/learn/passing-props-to-a-component. [Accessed: October 2026].

[13] Vite, “Getting Started,” *Vite Documentation*. [Online]. Available: https://vite.dev/guide/. [Accessed: October 2026].

[14] Google Fonts, “Galindo,” *Google Fonts*. [Online]. Available: https://fonts.google.com/specimen/Galindo?query=galindo&preview.script=Latn. [Accessed: October 2026].

[15] Google Fonts, “Nunito Sans,” *Google Fonts*. [Online]. Available: https://fonts.google.com/specimen/Nunito+Sans. [Accessed: October 2026].

[16] OpenAI, “ChatGPT,” *OpenAI*. [Online]. Available: https://chatgpt.com/. [Accessed: October 2026].

[17] Google, “Expanding AI Overviews and introducing AI Mode,” *Google*. [Online]. Available: https://blog.google/products-and-platforms/products/search/ai-mode-search/. [Accessed: October 2026].

[18] Pixabay, “Content License,” *Pixabay*. [Online]. Available: https://pixabay.com/service/license-summary/. [Accessed: October 2026].


### Product Image Sources

[19] Pixabay, “Tea Coffee Cup Mug Cookies Teacup,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/tea-coffee-cup-mug-cookies-teacup-5973046/. [Accessed: October 2026]. Used for **Madeline**.

[20] Pixabay, “Set Mug Cup Cups Blue Pattern,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/set-mug-cup-cups-blue-pattern-1818678/. [Accessed: October 2026]. Used for **Carnation**.

[21] Pixabay, “Mug Mugs Ceramics Kitchen Cups,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-mugs-ceramics-kitchen-cups-4970583/. [Accessed: October 2026]. Used for **Star**.

[22] Pixabay, “Mug Yellow Drink Colorful Color,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-yellow-drink-colorful-color-5238258/. [Accessed: October 2026]. Used for **Coolguy**.

[23] Pixabay, “Coffee Cup Book Vintage Aesthetic,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/coffee-cup-book-vintage-aesthetic-7439237/. [Accessed: October 2026]. Used for **Seabreeze**.

[24] Pixabay, “Mug Drink Cup Beverage Coffee,” *Pixabay*. [Online]. Available: https://pixabay.com/illustrations/mug-drink-cup-beverage-coffee-1015994/. [Accessed: October 2026]. Used for **Coffee**.

[25] Pixabay, “AI Generated Mug Cup Drink Ceramic,” *Pixabay*. [Online]. Available: https://pixabay.com/illustrations/ai-generated-mug-cup-drink-ceramic-8046837/. [Accessed: October 2026]. Used for **Stripes**.

[26] Pixabay, “Beer Metal Mug Wineglass Foam,” *Pixabay*. [Online]. Available: https://pixabay.com/illustrations/beer-metal-mug-wineglass-foam-1777940/. [Accessed: October 2026]. Used for **Romulus**.

[27] Pixabay, “Hot Drink Coffee Mug Cup Table,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/hot-drink-coffee-mug-cup-table-2596790/. [Accessed: October 2026]. Used for **Oceanic**.

[28] Pixabay, “Mug Work Desk Calendar Coffee,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-work-desk-calendar-coffee-1129433/. [Accessed: October 2026]. Used for **Interlocked**.

[29] Pixabay, “Kayak Tea Mug Rest River Holiday,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/kayak-tea-mug-rest-river-holiday-2786634/. [Accessed: October 2026]. Used for **Camper**.

[30] Pixabay, “The Golden Goblet Mug Tableware,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/the-golden-goblet-mug-tableware-2447504/. [Accessed: October 2026]. Used for **King**.

[31] Pixabay, “Mug Fox Mug Marshmallows Autumn,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-fox-mug-marshmallows-autumn-7576724/. [Accessed: October 2026]. Used for **Fox**.

[32] Pixabay, “Mug for Tea Tea Mug Tableware Cup,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-for-tea-tea-mug-tableware-cup-3251020/. [Accessed: October 2026]. Used for **Alice**.

[33] Pixabay, “Beer Mug Chasing Traditions,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/beer-mug-chasing-traditions-2447554/. [Accessed: October 2026]. Used for **Founder**.

[34] Pixabay, “Ceramics Runastudios Art Pottery,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/ceramics-runastudios-art-pottery-4965160/. [Accessed: October 2026]. Used for **Sipping**.

[35] Pixabay, “Mug Porcelain Dishwasher Households,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/mug-porcelain-dishwasher-households-4227275/. [Accessed: October 2026]. Used for **Peace**.

[36] Pixabay, “Rustic Tankard Wooden Mug,” *Pixabay*. [Online]. Available: https://pixabay.com/illustrations/rustic-tankard-wooden-mug-9139708/. [Accessed: October 2026]. Used for **Charm**.

[37] Pixabay, “Coffee Cup Spoon Mug Cup of Coffee,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/coffee-cup-spoon-mug-cup-of-coffee-6571884/. [Accessed: October 2026]. Used for **Soup**.

[38] Pixabay, “Cup Spotted Mug Coffee Cup,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/cup-spotted-mug-coffee-cup-2315563/. [Accessed: October 2026]. Used for **Bug**.

[39] Pixabay, “Coffee Cup Cookies Mug Coffee Cup,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/coffee-cup-cookies-mug-coffee-cup-1869599/. [Accessed: October 2026]. Used for **Withlove**.

[40] Pixabay, “Wildflower Mug Mug Printed Mug Hand,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/wildflower-mug-mug-printed-mug-hand-6503178/. [Accessed: October 2026]. Used for **Sunflower**.

[41] Pixabay, “Beer Mug Metal Mug Tradition,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/beer-mug-metal-mug-tradition-2447495/. [Accessed: October 2026]. Used for **Spade**.

[42] Pixabay, “Coffee Mug Piano Design Musical Cup,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/coffee-mug-piano-design-musical-cup-5057116/. [Accessed: October 2026]. Used for **Virtuoso**.

[43] Pixabay, “Cup Coffee Vintage Drink Cafe,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/cup-coffee-vintage-drink-cafe-2315565/. [Accessed: October 2026]. Used for **Rio**.

[44] Pixabay, “Cup Top View Coffee Table Vintage,” *Pixabay*. [Online]. Available: https://pixabay.com/photos/cup-top-view-coffee-table-vintage-2318315/. [Accessed: October 2026]. Used for **Sprite**.

