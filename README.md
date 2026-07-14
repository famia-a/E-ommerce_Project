E-Commerce Platform - Features & Functionality

## 🛍️ Core Features

### 1. User Authentication System
- **Sign Up**: New users can create accounts with email and password
- **Login**: Registered users can securely log in
- **Logout**: Users can safely log out of their session
- **Password Security**: Passwords are hashed for protection

### 2. Product Management
- **Product Catalog**: View all available products in a clean grid layout
- **Product Details**: Each product has a dedicated page showing:
  - Product name and description
  - Price and brand information
  - Stock availability status
  - Category information
- **Product Images**: Visual representation of each product

### 3. Search & Filter System
- **Search Bar**: Find products by name or description
- **Category Filter**: Browse products by categories:
  - Automobile
  - Clothes and wear
  - Home interior
  - Computer and tech
  - Kitchen
  - Tools and Equipment
  - Animals and Pets
- **Real-time Filtering**: Instant product filtering as you type

### 4. Shopping Cart
- **Add to Cart**: Users can add products with quantity selection
- **Quantity Control**: Increase/decrease product quantities
- **Remove Items**: Delete individual items from cart
- **Clear Cart**: Remove all items at once
- **Real-time Updates**: Cart total updates automatically
- **Price Calculations**: Shows:
  - Subtotal
  - Discount (10% off, max $60)
  - Tax (5%)
  - Final Total

### 5. Wishlist
- **Save Products**: Users can ❤️ their favorite items
- **Quick Access**: Easily view saved products
- **Toggle**: Add or remove from wishlist with one click

### 6. Checkout Process
- **Order Summary**: Review all items before purchasing
- **Price Breakdown**: Clear display of all charges
- **Order Confirmation**: Success message after checkout
- **Cart Clearing**: Cart automatically empties after successful order

### 7. User Dashboard
- **Profile Access**: View account information
- **Order History**: Track past purchases
- **Wishlist Management**: Manage saved items

## 🎨 User Interface

### Navigation
- **Header**: Always visible with:
  - Search bar
  - Category filter
  - Cart icon with item count
  - User profile/Login link
- **Categories Menu**: Quick access to product categories
- **Footer**: Information about the store and policies

### Responsive Design
- **Desktop**: Full-featured layout
- **Tablet**: Optimized for mid-sized screens
- **Mobile**: Touch-friendly interface

### Visual Elements
- **Product Cards**: Clean display with product info
- **Icons**: Font Awesome icons for better UX
- **Notifications**: Success/error messages for user actions
- **Loading States**: Feedback during data loading

## 💡 User Experience

### Interactive Features
- **Live Search**: Products filter as you type
- **Instant Cart Updates**: No page refresh needed
- **Toast Notifications**: Quick feedback for actions
- **Quantity Selectors**: Easy product quantity changes
- **Hover Effects**: Visual feedback on interactive elements

### Security Features
- **Password Hashing**: Secure password storage
- **Session Management**: User stays logged in
- **Validation**: Input validation on forms
- **SQL Injection Protection**: Parameterized queries

## 🛠️ Technical Features

### Backend (Python Flask)
- **RESTful API**: Clean API structure
- **Session-based Cart**: Temporary cart storage
- **Database Integration**: MySQL for data persistence
- **Error Handling**: Graceful error management

### Frontend (HTML/CSS/JS)
- **Dynamic Content**: JavaScript for interactivity
- **AJAX Requests**: Smooth data fetching
- **Template Engine**: Jinja2 for dynamic HTML

## 📱 Mobile Features
- Touch-friendly buttons and inputs
- Responsive product cards
- Collapsible navigation
- Optimized cart view

## 🎯 Key User Journeys

1. **New User** → Sign Up → Browse Products → Add to Cart → Checkout
2. **Returning User** → Login → View Cart → Update Items → Complete Order
3. **Shopper** → Search Products → Filter by Category → View Details → Add to Wishlist
4. **Customer** → Add to Cart → Adjust Quantities → Apply Discount → Checkout

## ✨ Special Features
- **Discount System**: 10% off on all orders (max $60)
- **Tax Calculation**: 5% tax automatically added
- **Stock Management**: Shows available quantity
- **Category Browsing**: Explore products by category
