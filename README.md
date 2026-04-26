# MERN E-Commerce Web Application (Full Stack Project)

![amazona](/frontend/public/images/amazona.jpg)

## About Project

This is a full-stack E-Commerce web application built using MERN stack (MongoDB, Express.js, React.js, Node.js).
This project demonstrates core e-commerce functionalities such as product browsing, cart management, authentication, and order processing.

## My Improvements

- Fixed frontend warnings (ESLint issues)
- Improved UI responsiveness
- Enhanced overall user experience
- Cleaned and structured codebase

## Features

- User Authentication (Login/Register)
- Product Listing & Details
- Add to Cart functionality
- Order Placement System
- Admin Dashboard (Manage Products & Orders)
- Payment Integration (PayPal)

## Tech Stack

- Frontend: React.js, Bootstrap
- Backend: Node.js, Express.js
- Database: MongoDB
- Tools: Git, GitHub, Axios


## Run Locally

### 1. Clone repo

```
git clone https://github.com/your-username/your-repo-name.git
```

### 2. Create .env File

- duplicate .env.example in backend folder and rename it to .env

### 3. Setup MongoDB

- Local MongoDB
  - Install it from [here](https://www.mongodb.com/try/download/community)
  - In .env file update MONGODB_URI=mongodb://localhost/amazona
- OR Atlas Cloud MongoDB
  - Create database at [https://cloud.mongodb.com](https://cloud.mongodb.com)
  - In .env file update MONGODB_URI=mongodb+srv://your-db-connection

### 4. Run Backend

```
$ cd backend
$ npm install
$ npm start
```

### 5. Run Frontend

```
# open new terminal
$ cd frontend
$ npm install
$ npm start
```

### 6. Seed Users and Products

- Run this on browser: http://localhost:4000/api/seed
- It returns admin email and password and 6 sample products

### 7. Admin Login

- Run http://localhost:3000/signin
- Enter admin email and password and click signin


# Project Status

This project is currently being improved with additional features and UI enhancements.