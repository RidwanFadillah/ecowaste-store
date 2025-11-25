# 🌍 EcoWaste Store

A modern, eco-friendly e-commerce platform dedicated to sustainable living products. Built with HTML, CSS (Tailwind), and vanilla JavaScript.

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Pages](#pages)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Technologies Used](#technologies-used)
- [Products](#products)
- [Local Storage](#local-storage)
- [Browser Support](#browser-support)

## ✨ Features

- 🛍️ **Product Catalog** - Browse eco-friendly products with detailed information
- 🛒 **Shopping Cart** - Add/remove items, adjust quantities, persistent cart
- 💳 **Checkout Process** - Complete order form with shipping options
- 📦 **Order Confirmation** - Order tracking with detailed receipt
- ❓ **FAQ Section** - Common questions and answers
- 📧 **Contact Form** - Get in touch with the store
- ♻️ **Eco-Friendly Focus** - All products are sustainable and environmentally conscious
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile
- 🌱 **Green Theme** - Beautiful eco-inspired color scheme

## 📁 Project Structure

```
netify/
├── index.html              # Home page with products, FAQ, and contact
├── product-detail.html     # Detailed product information page
├── cart.html              # Shopping cart management
├── checkout.html          # Checkout and order placement
├── order-confirmation.html # Order confirmation and details
├── README.md              # This file
└── assets/
    ├── Bamboo Utensils.jpg
    ├── Organic Cotton Bag.jpg
    ├── Recycled Water Bottle.jpg
    └── Compostable Straws.jpg
```

## 📄 Pages

### 1. **index.html** - Home Page
- Hero section with welcome message
- Product showcase (4 eco-friendly items)
- FAQ section with expandable answers
- Contact form with email, phone, and chat info
- Navigation and cart counter

### 2. **product-detail.html** - Product Details
- Full product information and images
- Eco-friendly benefits list
- Product specifications table
- Customer reviews
- Add to cart and wishlist functionality
- Product care instructions
- Shipping and return information

### 3. **cart.html** - Shopping Cart
- View all cart items with images
- Adjust quantities or remove items
- Real-time total calculation
- Shipping cost display
- Proceed to checkout button

### 4. **checkout.html** - Checkout Process
- Shipping information form
- Multiple shipping method options (Standard/Free, Express, Overnight)
- Billing address selection
- Payment information form (card details)
- Order notes section
- Order summary with tax calculation
- Order placement

### 5. **order-confirmation.html** - Order Confirmation
- Order number and date
- Estimated delivery date
- Shipping address display
- Order items summary
- Total cost breakdown
- Next steps guidance
- Contact support link

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server or backend required (uses localStorage)

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd netify
   ```

2. **Add product images to assets folder**
   - Place the product images in the `assets/` folder
   - Required images:
     - `Bamboo Utensils.jpg`
     - `Organic Cotton Bag.jpg`
     - `Recycled Water Bottle.jpg`
     - `Compostable Straws.jpg`

3. **Open in browser**
   - Open `index.html` in your web browser
   - Or use a local server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Python 2
     python -m SimpleHTTPServer 8000
     
     # Using Node.js (with http-server)
     npx http-server
     ```
   - Visit `http://localhost:8000`

## 💻 Usage

### Shopping Workflow

1. **Browse Products**
   - View all products on the home page
   - Click any product card to see detailed information
   - Read specifications, benefits, and care instructions

2. **Add to Cart**
   - Click "Add to Cart" button on product card or detail page
   - Adjust quantity on the detail page before adding
   - Cart counter updates in real-time

3. **View Cart**
   - Click the cart icon (🛒) in navigation
   - Modify quantities or remove items
   - See total with shipping costs

4. **Checkout**
   - Click "Proceed to Checkout"
   - Fill in shipping information
   - Select shipping method
   - Enter payment details
   - Add optional order notes

5. **Order Confirmation**
   - Review order details
   - Receive order number
   - Check estimated delivery date
   - Access tracking information

### Additional Features

- **Product Details**: Click any product to view comprehensive information
- **FAQ**: Scroll to FAQ section and click questions to expand answers
- **Contact**: Use the contact form to send messages
- **Wishlist**: Save products for later from the product detail page

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Styling with Tailwind CSS framework
- **JavaScript (ES6+)** - Interactivity and state management
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **LocalStorage API** - Client-side data persistence

### External Dependencies

- Tailwind CSS (via CDN): `https://cdn.tailwindcss.com`

No build tools, bundlers, or package managers required!

## 🌱 Products

### 1. Bamboo Utensils - $29.99
- Made from 100% sustainable bamboo
- Includes fork, spoon, knife, chopsticks
- Biodegradable and compostable
- FSC Certified

### 2. Organic Cotton Bag - $39.99
- 100% certified organic cotton
- GOTS and OEKO-TEX certified
- Durable reusable shopping bag
- 20-liter capacity

### 3. Recycled Water Bottle - $49.99
- Made from 100% recycled plastic
- Double-wall vacuum insulation
- 750ml capacity
- BPA-free, FDA approved

### 4. Compostable Straws - $59.99
- Pack of 100 plant-based straws
- Industrially compostable
- EN13432 certified
- 21cm length

## 💾 Local Storage

The application uses browser localStorage to persist data:

```javascript
// Cart structure
{
  "cart": [
    {
      "name": "Product Name",
      "price": 29.99,
      "image": "path/to/image.jpg",
      "description": "Product description",
      "quantity": 1
    }
  ]
}

// Orders structure
{
  "orders": [
    {
      "shipping": { /* customer info */ },
      "shippingMethod": "standard",
      "cart": [ /* ordered items */ ],
      "orderDate": "2024-11-25T..."
    }
  ]
}

// Contact messages structure
{
  "contactMessages": [
    {
      "name": "Customer Name",
      "email": "email@example.com",
      "subject": "Message subject",
      "message": "Message content",
      "date": "2024-11-25T..."
    }
  ]
}

// Wishlist structure
{
  "wishlist": [
    {
      "name": "Product Name",
      "price": 29.99,
      "image": "path/to/image.jpg"
    }
  ]
}
```

## 🌐 Browser Support

- Chrome/Chromium 60+
- Firefox 55+
- Safari 11+
- Edge 79+

## 📊 Shipping Options

| Method | Delivery Time | Cost |
|--------|---------------|------|
| Standard | 5-10 business days | Free |
| Express | 2-3 business days | $15.00 |
| Overnight | Next business day | $30.00 |

## 💳 Payment

- All major credit cards (Visa, Mastercard, American Express)
- Secure SSL encrypted transactions
- No real payment processing (demo/development only)

## 🔒 Security Features

- SSL encryption for payment forms
- No sensitive data transmitted to servers
- Client-side form validation
- Secure localStorage usage

## 📞 Support & Contact

- **Email**: support@ecowaste.com
- **Phone**: +1 (800) ECO-WASTE
- **Live Chat**: Available on website
- **Response Time**: 24 hours

## 🌍 Sustainability Commitment

EcoWaste Store is committed to:
- ♻️ Promoting sustainable products
- 🌱 Reducing plastic waste
- 📦 Carbon-neutral shipping
- 🌍 Supporting environmental conservation
- 💚 Making eco-friendly choices accessible

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Improve documentation
- Add new eco-friendly products

## ❓ FAQ

**Q: Is this a real store?**
A: This is a demonstration e-commerce platform built for educational purposes.

**Q: Where is my order data stored?**
A: All data is stored locally in your browser's localStorage.

**Q: Can I clear my cart?**
A: Yes, simply remove items from the cart page or clear your browser's localStorage.

**Q: How do I add more products?**
A: Edit `product-detail.html` to add products to the database, then reference them in `index.html`.

**Q: Is there an admin panel?**
A: Currently, this is a customer-facing e-commerce platform. No admin panel is included.

## 🎯 Future Enhancements

Potential features for future versions:
- Backend API integration
- Real payment processing
- User authentication and accounts
- Product search and filters
- Customer reviews and ratings
- Discount codes and promotions
- Email notifications
- Multi-language support
- Advanced inventory management

## 📧 Contact Developer

For questions or support, please contact through the contact form on the website.

---

**Made with 💚 for a sustainable future** ♻️

*EcoWaste Store - Committed to Environmental Excellence*
