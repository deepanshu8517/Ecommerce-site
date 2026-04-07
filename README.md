# 🛒 Professional E-Commerce Platform  

A comprehensive full-stack E-Commerce website built with the **MERN stack (MongoDB, Express.js, React, Node.js)** delivering a professional, scalable, and advanced shopping experience.  

![MERN Stack](https://img.shields.io/badge/MERN-Stack-blue?logo=MongoDB&logoColor=green)  
![Version](https://img.shields.io/badge/Version-2.0.0-green)  
![License](https://img.shields.io/badge/License-MIT-yellow)  
![NodeJS](https://img.shields.io/badge/Node.js-v16-green?logo=node.js&logoColor=white)  
![React](https://img.shields.io/badge/React-18-blue?logo=react&logoColor=white)  
![Status](https://img.shields.io/badge/Maintained-Yes-brightgreen)  

---  

## ✨ **Key Features**

### 🎯 **Advanced Shopping Features**  
- **🖼️ Professional Product Image Zoom**: Hover lens effect with full-screen modal zoom for the ultimate visual experience on product pages.  
- **🛍️ Seamless "Buy Now" Button**: Enable direct purchase capability without adding products to a cart.  
- **💡 Recommendation Engine**: Smart related products suggestions based on user preferences and category patterns.  
- **📉 Price Range Slider**: Intuitive dual-range filtering for easy price comparisons.  
- **🎫 Coupons System**: Percentage, fixed amount discounts, and real-time coupon validation.  
- **📸 High-Quality Product Images**: 100+ authentic category-specific images from Unsplash.

### 👩‍💻 **User Experience**  
- **🏠 Modern Home Page**: Clean, responsive home interface with featured product tiles and categorized browsing.  
- **🔍 Advanced Search**: Filter, sort, and search functionalities to discover products efficiently.  
- **🛒 Enhanced Cart Management**: Persistent carts with smart quantity management.  
- **💾 Wishlists**: Save your favorite products for later.  
- **🔐 Secure Authentication**: Implemented using JWT for enhanced security.  
- **📦 Order Management**: Manage orders and easily track order histories and delivery schedules.  
- **💵 Streamlined Checkout and Payment**: Integration of Razorpay for hassle-free and secure payments.  

### 📊 **Admin Panel**
- **📈 Comprehensive Dashboard**: Analyze key metrics and gain business insights.  
- **🛠️ Full Product Management**: CRUD operations for administrators for easy management.  
- **🛒 Order & Category Management**: Status updates, order tracking, and categorized listings.  
- **🎫 Advanced Coupon Management**: Create custom discount codes and set usage limits seamlessly.

---  

## 🛠️ **Tech Stack**

### 🚀 Backend
- **Node.js**: Lightweight JavaScript runtime.  
- **Express.js**: Robust server framework for API development.  
- **MongoDB with Mongoose**: Flexible and scalable database solution.  
- **JWT Authentication**: Industry-standard security practice for authentication.  
- **Razorpay Integration**: Efficient handling of payments.  
- **Other Packages**: bcrypt, nodemailer, and cors for additional features.

### 🚀 Frontend
- **React 18** with **Vite**: Modern JavaScript framework.  
- **Redux Toolkit**: Elegant state management solution.  
- **React Router v6**: Efficient routing with fast transitions.  
- **Tailwind CSS**: Sleek and customizable styling-library for a mobile-friendly layout.  
- **React Hot Toast**: Toast notifications made easy.

---  

## ⚡ **Quick Start - Build Your E-Commerce App in Minutes!**

### 🔧 **Prerequisites**
Make sure you have installed the following on your machine before getting started:  
- **Node.js** (v16+ preferred)  
- **MongoDB** (Local or Cloud Instance like Atlas)  
- **Git**

### 📦 **Installation Setup**

To get your E-Commerce platform up and running:

**1. Clone this Repository**
```bash
git clone https://github.com/Abhishek-sandhu/Ecommerce-site.git
cd Ecommerce-site
```

**2. Setup the Backend**
```bash
cd backend
npm install
```

**3. Setup the Frontend**
```bash
cd ../frontend
npm install
```

### ⚙️ **Configuration**

1️⃣ **Backend Environment Variables**  
Create a `.env` file inside the **`backend/`** directory and add the following configuration keys properly:  
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_password
```

2️⃣ **Seed Dummy Data** *(Optional Step)*  
Generate dummy products and users for initial setup by running:  
```bash
cd backend
node seeder.js
```

### 🎉 **Run the Application**

1️⃣ First, start the **backend server**:  
```bash
cd backend
npm start
```

2️⃣ Then, launch the **frontend server**:  
```bash
cd frontend
npm start
```

You can now visit:  
- 🌐 `Frontend Application`: **[Localhost Address](http://localhost:5173)**  
- 🔃 `Backend Server & Online Custom API`: ** http://localhost:5000