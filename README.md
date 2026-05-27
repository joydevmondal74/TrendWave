# TrendWave - Full-Stack E-Commerce Application

A complete, production-ready e-commerce platform built with modern web technologies. TrendWave provides a seamless shopping experience with a customer-facing frontend, secure backend API, and comprehensive admin dashboard.

## 🎯 Project Overview

TrendWave is a full-featured e-commerce solution featuring:

- **Customer Frontend**: Responsive React application for browsing and purchasing products
- **Admin Dashboard**: Dedicated interface for managing inventory, orders, and users
- **RESTful API**: Robust Node.js/Express backend with MongoDB integration
- **Payment Integration**: Support for multiple payment gateways (Stripe, Razorpay)
- **Authentication**: Secure JWT-based user authentication
- **Image Management**: Cloudinary integration for efficient image hosting and optimization

---

## 📁 Project Structure

```
TrendWave/
├── frontend/                    # Customer-facing React application
│   ├── src/
│   │   ├── pages/              # Page components (Home, Product, Cart, Orders, etc.)
│   │   ├── components/         # Reusable UI components
│   │   ├── context/            # React context for state management
│   │   ├── assets/             # Static assets and utilities
│   │   ├── App.jsx             # Main app component
│   │   ├── main.jsx            # Entry point
│   │   └── index.css           # Global styles
│   ├── public/                 # Static files
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
│
├── admin/                       # Admin dashboard application
│   ├── src/
│   │   ├── pages/              # Admin page components
│   │   ├── components/         # Admin UI components
│   │   ├── assets/             # Static assets
│   │   ├── App.jsx             # Admin app component
│   │   ├── main.jsx            # Entry point
│   │   └── index.css           # Admin styles
│   ├── public/                 # Static files
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
│
└── backend/                     # Node.js/Express backend API
    ├── config/
    │   ├── mongodb.js          # MongoDB connection
    │   └── cloudinary.js       # Cloudinary configuration
    ├── controllers/            # Business logic
    │   ├── userController.js
    │   ├── productController.js
    │   ├── cartController.js
    │   └── orderController.js
    ├── middleware/             # Express middleware
    │   ├── auth.js             # User authentication
    │   ├── adminAuth.js        # Admin authentication
    │   └── multer.js           # File upload handling
    ├── models/                 # MongoDB schemas
    │   ├── userModel.js
    │   ├── productModel.js
    │   └── orderModel.js
    ├── routes/                 # API endpoints
    │   ├── userRoute.js
    │   ├── productRoute.js
    │   ├── cartRoute.js
    │   └── orderRoute.js
    ├── server.js               # Express server entry point
    ├── package.json
    └── vercel.json             # Deployment configuration
```

---

## 🛠️ Tech Stack

### Frontend

- **React 18.3** - UI library
- **Vite 5.4** - Build tool and dev server
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **React Router DOM 6.26** - Client-side routing
- **Axios 1.7** - HTTP client
- **React Toastify 10.0** - Toast notifications

### Admin Dashboard

- **React 18.3** - UI library
- **Vite 5.4** - Build tool
- **Tailwind CSS 3.4** - CSS framework
- **React Router DOM 6.26** - Navigation
- **Axios 1.7** - API communication
- **React Toastify 10.0** - Notifications

### Backend

- **Node.js** - JavaScript runtime
- **Express 4.19** - Web framework
- **MongoDB 8.5** - NoSQL database
- **Mongoose 8.5** - MongoDB ODM
- **JWT (jsonwebtoken 9.0)** - Authentication
- **Bcrypt 5.1** - Password hashing
- **Cloudinary 2.4** - Image hosting
- **Stripe 16.8** - Payment processing
- **Razorpay 2.9** - Indian payment gateway
- **Multer 1.4** - File upload middleware
- **CORS 2.8** - Cross-origin resource sharing
- **Validator 13.12** - Input validation
- **Nodemon 3.1** - Development server auto-restart
- **Dotenv 16.4** - Environment configuration

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or Atlas)
- Cloudinary account (for image uploads)
- Stripe account (for payment processing)
- Razorpay account (optional, for Indian payments)

### Installation

#### 1. Clone the Repository

```bash
git clone <repository-url>
cd TrendWave
```

#### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
STRIPE_API_KEY=your_stripe_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=admin_password
```

#### 3. Setup Frontend

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:4000
```

#### 4. Setup Admin Dashboard

```bash
cd admin
npm install
```

Create a `.env` file in the admin directory:

```env
VITE_API_URL=http://localhost:4000
```

---

## 📋 Core Features

### Customer Frontend Features

- 🏠 **Home Page** - Featured products and categories
- 🛍️ **Collection** - Browse all products with filtering
- 📦 **Product Details** - Detailed product information with images
- 🛒 **Shopping Cart** - Add/remove items, view totals
- 👤 **User Authentication** - Secure login/registration
- 💳 **Checkout** - Place orders with payment integration
- ✅ **Order Management** - View order history and status
- 🔍 **Search** - Find products by name

### Admin Dashboard Features

- 📊 **Dashboard** - Overview and analytics
- 📦 **Product Management** - Add, edit, delete products
- 📋 **Order Management** - View and update order status
- 👥 **User Management** - Manage customer accounts
- 💰 **Sales Reports** - Track revenue and performance
- 🔐 **Authentication** - Secure admin login

### Backend API Features

- ✨ **RESTful API** - Clean and well-organized endpoints
- 🔐 **Authentication** - JWT-based security
- 📦 **Product Management** - CRUD operations for products
- 🛒 **Cart Management** - Add/remove items, manage quantities
- 📋 **Order Processing** - Create and manage orders
- 💳 **Payment Integration** - Stripe and Razorpay support
- 📤 **Image Uploads** - Cloudinary integration for media
- ✔️ **Input Validation** - Comprehensive data validation
- 🛡️ **CORS** - Secure cross-origin requests

---

## 🏃 Running the Application

### Development Mode

**Terminal 1 - Backend Server:**

```bash
cd backend
npm run server
# or
npm start
```

Server runs on `http://localhost:4000`

**Terminal 2 - Frontend Application:**

```bash
cd frontend
npm run dev
```

Frontend runs on `http://localhost:5173`

**Terminal 3 - Admin Dashboard:**

```bash
cd admin
npm run dev
```

Admin runs on `http://localhost:5174` (or next available port)

### Production Build

**Frontend:**

```bash
cd frontend
npm run build
npm run preview
```

**Admin:**

```bash
cd admin
npm run build
npm run preview
```

**Backend:**

```bash
cd backend
npm start
```

---

## 📡 API Endpoints

### User Routes (`/api/user`)

- `POST /register` - Register new user
- `POST /login` - User login
- `GET /profile` - Get user profile (protected)
- `PUT /profile` - Update user profile (protected)

### Product Routes (`/api/product`)

- `GET /list` - Get all products
- `GET /:id` - Get product by ID
- `POST /add` - Add new product (admin only)
- `PUT /update/:id` - Update product (admin only)
- `DELETE /remove/:id` - Delete product (admin only)

### Cart Routes (`/api/cart`)

- `POST /add` - Add item to cart (protected)
- `GET /get` - Get user's cart (protected)
- `PUT /update` - Update cart (protected)

### Order Routes (`/api/order`)

- `POST /place` - Create new order (protected)
- `GET /list` - Get user's orders (protected)
- `PUT /status/:id` - Update order status (admin only)
- `POST /verify` - Verify payment (protected)

---

## 🔐 Authentication & Security

- **JWT Tokens** - Secure token-based authentication
- **Password Hashing** - Bcrypt for secure password storage
- **Admin Routes** - Dedicated middleware for admin protection
- **CORS** - Configured for safe cross-origin requests
- **Input Validation** - All inputs validated before processing
- **Environment Variables** - Sensitive data stored securely

---

## 🗄️ Database Schema

### User Model

```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (required),
  cartData: Object
}
```

### Product Model

```javascript
{
  name: String (required),
  description: String (required),
  price: Number (required),
  image: Array (required),
  category: String (required),
  subCategory: String (required),
  sizes: Array (required),
  bestseller: Boolean,
  date: Number (required)
}
```

### Order Model

```javascript
{
  userId: String,
  items: Array,
  amount: Number,
  address: Object,
  status: String,
  paymentMethod: String,
  payment: Boolean,
  date: Number
}
```

---

## 🤝 API Communication

The frontend applications communicate with the backend through RESTful API calls using **Axios**:

```javascript
// Example API call
const response = await axios.post(
  `${import.meta.env.VITE_API_URL}/api/user/login`,
  { email, password },
);
```

Authentication is handled via JWT tokens stored in local storage and sent with each request via headers.

---

## 📦 Payment Integration

### Stripe Integration

- Create and manage payment intents
- Handle webhook events
- Support for multiple payment methods

### Razorpay Integration

- Indian payment gateway support
- Order creation and verification
- Webhook handling for payment confirmations

---

## 🚀 Deployment

### Frontend & Admin (Vercel, Netlify, or similar)

```bash
# Build the application
npm run build

# Deploy the dist folder to your hosting service
```

### Backend (Vercel, Heroku, or similar)

The project includes `vercel.json` for easy Vercel deployment.

```bash
# Deploy using Vercel CLI
vercel
```

---

## 🐛 Troubleshooting

### MongoDB Connection Issues

- Verify MongoDB URI in `.env`
- Ensure MongoDB is running (if local)
- Check network access on MongoDB Atlas

### CORS Errors

- Verify backend CORS configuration
- Check that frontend URL is whitelisted in backend

### Cloudinary Upload Errors

- Verify Cloudinary credentials in `.env`
- Ensure API key and secret are correct
- Check file size limits

### Payment Gateway Issues

- Verify API keys in `.env`
- Check payment gateway account status
- Review payment gateway documentation for webhook setup

---

## 📝 Scripts Summary

### Frontend

```bash
npm run dev      # Start development server
npm run build    # Create production build
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

### Admin

```bash
npm run dev      # Start development server
npm run build    # Create production build
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

### Backend

```bash
npm start        # Start production server
npm run server   # Start with nodemon (development)
```

---

## 📚 Project Structure Explanation

- **Pages** - Complete page components for different routes
- **Components** - Reusable UI components for building pages
- **Context** - Global state management using React Context
- **Controllers** - Business logic for each entity (User, Product, Cart, Order)
- **Models** - MongoDB schema definitions using Mongoose
- **Routes** - API endpoint definitions and routing
- **Middleware** - Custom middleware for authentication and file uploads
- **Config** - Configuration files for services (MongoDB, Cloudinary)

---

## 🔄 Development Workflow

1. **Backend Development** - Modify controllers and routes
2. **Database Updates** - Update models if schema changes
3. **Frontend Development** - Build UI components and pages
4. **Testing** - Test API endpoints and UI interactions
5. **Admin Updates** - Update admin dashboard features
6. **Deployment** - Build and deploy to production

---

## 📞 Support & Contributing

For issues or questions:

1. Check the troubleshooting section
2. Review API documentation
3. Consult tech stack documentation
4. Check environment configuration

---

## 📄 License

ISC

---

## 👨‍💻 Author

TrendWave Development Team

---

**Last Updated:** May 27, 2026

For the latest updates and issues, refer to the project repository.
