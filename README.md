# CS601 - Assignment 6: Local Grocery Store Inventory Management Application V2 (Routing & Product Details Updates)

**Name:** Tiansheng Fu  
**Date:** December 3 2026  
**Course:** CS601_O2 Frontend Web Development  

## Overview
This project expands the Holiday Inventory Management Application from Assignment 5 by adding client-side routing with React Router, individual product detail pages, product photos and descriptions, and fallback handling for invalid product URLs. Built with React, Vite, HTML5, and CSS3, the application preserves the minimalist snow-white and Christmas-stripe holiday theme while allowing users to click any inventory item to view its full details and navigate back to the Home page.

## Work Process, Architecture & Design Decisions
I started by duplicating my Assignment 5 codebase into `CS601_HW6_Fu` and installing `react-router-dom`. To keep the project organized as routing was introduced, I added a `src/pages/` folder for route-level views (`HomePage.jsx` and `ProductDetailPage.jsx`) alongside the existing `src/components/`, `src/models/`, `src/lib/`, and `src/assets/` folders. I also created `public/images/` to store the 6 `.jpg` product photos so Vite can serve them directly via root-relative `/images/...` paths.

For routing and data flow, I wrapped `<App />` in `<BrowserRouter>` inside `src/main.jsx` and configured `<Routes>` inside `src/App.jsx`, keeping `Header` and `Footer` outside `<Routes>` so they stay persistent across every page. The `/` route renders `HomePage.jsx` (`InventorySummary` and `InventoryList`), and each `InventoryItem.jsx` card is wrapped in a React Router `<Link>` pointing to `/product/<SKU>`. I updated `src/models/inventory.json` to include a brief `description` and `image` path for each of the 6 seasonal grocery items.

To keep the product detail view reusable and prop-driven, I split the route logic from the presentation. `ProductDetailPage.jsx` reads the dynamic `:sku` parameter using `useParams()` and looks up the matching product with `Array.prototype.find()`, then passes its fields as props into `src/components/ProductDetail.jsx`. `ProductDetail.jsx` displays the product's name, description, photo, SKU, quantity, formatted price, and a **Home** button (`<Link to="/">`). For defensive error handling, if a user navigates to an unrecognized SKU (such as `/product/HOL-999`), `ProductDetailPage.jsx` catches the missing item and renders a "Product Not Found" fallback card with a **Home** link instead of crashing.

For styling, I extended `src/App.css` while keeping the Assignment 5 Home layout and holiday color palette intact. I added subtle hover lift and crimson border transitions on `.inventory-card-link` so users can tell the cards are clickable, and styled `.product-detail` as a centered white card with a responsive `object-fit: cover` product image and an evergreen **Home** button that transitions to crimson on hover.

## How to Run the Application
1. Open a terminal in the project root directory (`CS601_HW6_Fu`).
2. Install project dependencies: `npm install`
3. Start the Vite development server: `npm run dev`
4. Open the local URL shown in the terminal in a browser.

## Testing & Validation
* 1. HTML W3C Markup Validation: verified `index.html` with zero errors and zero warnings.
* 2. CSS W3C CSS Validation Service: verified `src/App.css` with zero errors.
* 3. Linter & Build Verification: ran `npm run lint` (Oxlint) and `npm run build` with zero errors.
* 4. Browser Testing (Firefox): verified the Home page summary totals (`6` products, `173` units in stock, `$847.53` total value), all 6 clickable product cards, dynamic `/product/:sku` routes with loaded images and descriptions, the **Home** navigation button, and the "Product Not Found" fallback for invalid SKUs (`/product/HOL-999`).

## References for assignment 5
* 1. **Passing Props Between Components**: https://react.dev/learn/passing-props-to-a-component
* 2. **Rendering Lists & Unique Keys**: https://react.dev/learn/rendering-lists
* 3. **Custom Snowman SVG Logo Design**: https://www.w3schools.com/graphics/svg_intro.asp
* 4. **Christmas Candy-Cane Stripes**: https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/repeating-linear-gradient
* 5. **Summary Bar & Product Card Grid**: https://www.w3schools.com/css/css_grid.asp
* 6. **Dynamic Inventory Totals**: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce
* 7. **Overall assignment structure and template**: CS601 Moduel 5 Demo - BU Course Tracker

## References for assignment 6 
* 1. **React Router — `BrowserRouter`, `Routes`, and `Route`**: https://reactrouter.com/en/main/router-components/browser-router
* 2. **React Router — Dynamic URL Parameters (`useParams`)**: https://reactrouter.com/en/main/hooks/use-params
* 3. **React Router — Client-Side Navigation (`<Link>`)**: https://reactrouter.com/en/main/components/link
* 4. **Conditional Rendering & Fallback Error Handling**: https://react.dev/learn/conditional-rendering
* 5. **Looking Up Items by SKU (`Array.prototype.find()`)**: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find
* 6. **Serving Static Product Images (`public/` Directory in Vite)**: https://vite.dev/guide/assets.html#the-public-directory

## Images used for assignment 6
* 1. **Apple Cider**: https://www.reddit.com/r/gardening/comments/1fiejpo/homemade_apple_cider_from_our_small_orchard_just/
* 2. **Cookie**: https://www.reddit.com/r/food/comments/af3epx/homemade_soft_and_chewy_chocolate_chip_cookies/
* 3. **Pumpkin Pie**: https://www.reddit.com/r/food/comments/1g7np7r/homemade_pumpkin_pie/
* 4. **Hot Chocolate**: https://www.reddit.com/r/food/comments/my2gtx/homemade_thick_italian_hot_chocolate/
* 5. **Ham**: https://www.reddit.com/r/recipes/comments/fz7ezm/brown_sugar_ham_glaze_recipe/
* 6. **Eggnog**: https://www.reddit.com/r/cocktails/comments/1wgb67v/tis_the_season_get_that_eggnog_aging/
