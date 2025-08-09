# WatchStore - Premium Watch E-commerce Platform

A modern, fully-featured e-commerce platform built with React and TypeScript, specifically designed for watch retailers. This application provides a complete online shopping experience with separate interfaces for customers and administrators.

## 🌟 Features

### Customer Features
- **Browse & Search**: Advanced product browsing with category filtering, search functionality, and price range filters
- **Product Details**: Comprehensive product pages with multiple images, specifications, and reviews
- **Shopping Cart**: Full cart functionality with quantity adjustments and price calculations
- **User Authentication**: Secure login and registration system
- **Checkout Process**: Streamlined checkout with multiple payment options
- **Order Management**: User profile with order history and tracking
- **Responsive Design**: Mobile-friendly interface that works on all devices

### Admin Features
- **Dashboard Overview**: Sales statistics, recent orders, and business metrics
- **Product Management**: Add, edit, and delete products with full CRUD operations
- **Order Management**: View and manage customer orders
- **Customer Management**: Access to customer information and accounts
- **Inventory Tracking**: Monitor stock levels and product availability

### Technical Features
- **TypeScript**: Full type safety and better development experience
- **Context API**: Efficient state management for authentication and cart
- **React Router**: Client-side routing with protected routes
- **Modern UI**: Clean, professional design with smooth animations
- **Mock Data**: Pre-populated with sample watch products and data

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd watch-store
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to see the application

## 📱 Demo Accounts

To explore the full functionality, you can use these demo accounts:

### Customer Account
- **Email**: `customer@demo.com`
- **Password**: `demo123`

### Admin Account
- **Email**: `admin@watchstore.com`
- **Password**: `admin123`

## 🛠️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── ProductCard.tsx
│   └── ProtectedRoute.tsx
├── pages/              # Page components
│   ├── Home.tsx
│   ├── Login.tsx
│   ├── Register.tsx
│   ├── Products.tsx
│   ├── ProductDetail.tsx
│   ├── Cart.tsx
│   ├── Checkout.tsx
│   ├── Payment.tsx
│   ├── UserProfile.tsx
│   └── AdminDashboard.tsx
├── context/            # React Context providers
│   ├── AuthContext.tsx
│   └── CartContext.tsx
├── data/               # Mock data and utilities
│   └── products.ts
├── types/              # TypeScript type definitions
│   └── index.ts
├── App.tsx             # Main application component
└── index.tsx           # Application entry point
```

## 🎨 Design Features

- **Modern UI**: Clean, minimalist design with professional color scheme
- **Responsive Layout**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Hover effects, transitions, and micro-interactions
- **Consistent Branding**: Cohesive visual identity throughout the application
- **Accessibility**: Proper semantic HTML and keyboard navigation support

## 🔧 Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (use with caution)

## 📦 Dependencies

### Core Dependencies
- **React 19** - UI library
- **React Router DOM** - Client-side routing
- **TypeScript** - Type safety and better development experience
- **Lucide React** - Modern icon library

### Development Dependencies
- **@types/react** - TypeScript definitions for React
- **@types/node** - TypeScript definitions for Node.js

## 🌐 Key Pages

1. **Home Page** (`/`)
   - Hero section with featured products
   - Category showcase
   - Trust indicators and features

2. **Products Page** (`/products`)
   - Product grid with filtering and sorting
   - Search functionality
   - Category-based navigation

3. **Product Detail** (`/product/:id`)
   - Detailed product information
   - Image gallery
   - Add to cart functionality
   - Related products

4. **Shopping Cart** (`/cart`)
   - Cart items management
   - Quantity adjustments
   - Price calculations
   - Checkout initiation

5. **Checkout** (`/checkout`)
   - Shipping information form
   - Payment method selection
   - Order summary

6. **Admin Dashboard** (`/admin`)
   - Business metrics overview
   - Product management
   - Order processing
   - Customer insights

## 🔐 Authentication System

The application includes a complete authentication system with:
- User registration and login
- Role-based access (Customer/Admin)
- Protected routes
- Session persistence
- Demo account functionality

## 🛒 Shopping Cart Features

- Add/remove products
- Quantity adjustments
- Real-time price calculations
- Persistent cart state
- Visual feedback for actions

## 💳 Payment Integration

The checkout process includes:
- Multiple payment methods (Credit/Debit, PayPal, Apple Pay)
- Shipping address collection
- Tax calculations
- Order confirmation
- Receipt generation

## 📱 Responsive Design

The application is fully responsive with:
- Mobile-first approach
- Flexible grid layouts
- Touch-friendly interactions
- Optimized navigation for small screens

## 🚀 Future Enhancements

Potential improvements for production use:
- Real backend API integration
- Payment gateway integration (Stripe, PayPal)
- Email notifications
- Advanced search with filters
- Product reviews and ratings
- Inventory management
- Order tracking
- Wishlist functionality
- Multi-language support
- Performance optimizations

## 📄 License

This project is created for demonstration purposes. Feel free to use it as a starting point for your own e-commerce projects.

## 🤝 Contributing

This is a demo project, but contributions are welcome! Please feel free to submit issues and enhancement requests.

## 📞 Support

For questions or support, please contact the development team or create an issue in the repository.

---

**Built with ❤️ using React, TypeScript, and modern web technologies.**