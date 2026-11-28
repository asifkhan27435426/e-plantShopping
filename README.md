# e-plantShopping

An online plant shopping application built with React, Redux, and Vite.

Users can browse a list of plants, view plant details, add plants to the cart, increase / decrease quantity, and remove items from the cart.

## Project Overview

e-plantShopping is a simple e-commerce front-end application for buying indoor and outdoor plants. It is built as a part of the React course project.

The app has 3 main pages:
- **Product List Page:** Shows all available plants with price and Add to Cart button
- **Cart Page:** Shows added plants, total quantity, total price, and checkout option
- **About Us Page:** Information about the e-plantShopping store

## Features

- Browse plants by category
- Add plants to cart
- Increase / Decrease quantity in cart
- Remove items from cart
- Live cart total and total amount calculation
- Responsive design for mobile and desktop

## Technologies Used

- React.js
- Redux Toolkit for state management
- React Router for navigation
- Vite as build tool
- JavaScript, HTML, CSS

## Project Structure

- `src/App.jsx` - Main app and routing
- `src/ProductList.jsx` - Displays list of plants
- `src/CartItem.jsx` - Cart items display
- `src/CartSlice.jsx` - Redux slice for cart logic
- `src/store.js` - Redux store configuration
- `src/AboutUs.jsx` - About Us page

## How to Run Locally

```bash
npm install
npm run dev