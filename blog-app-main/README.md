# 📝 CilliBlog — Full Stack Blog Application

A full-stack blog application with **user authentication**, **admin panel**, and **Cloudinary image uploads**. Built with React on the frontend and Node.js/Express on the backend, with MongoDB as the database.

---

## 🚀 Features

- 🔐 **User Authentication** — Register, Login & Logout with JWT-based auth stored in cookies
- 👤 **Role-Based Access** — Separate `user` and `admin` roles with protected routes
- 📝 **Blog Management** — Admins can Create, Read, Update, and Delete blog posts
- 🖼️ **Image Uploads** — Profile photos and blog images uploaded to Cloudinary
- 📱 **Responsive UI** — Built with React and TailwindCSS for a clean, responsive design
- 🔒 **Protected Routes** — Middleware-based route protection on both frontend and backend

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI Framework |
| Vite | Build Tool & Dev Server |
| React Router DOM | Client-side Routing |
| Axios | HTTP Requests |
| TailwindCSS | Styling |
| React Hot Toast | Notifications |
| React Hook Form | Form Management |
| React Icons | Icons |

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express | Server & REST API |
| MongoDB + Mongoose | Database & ODM |
| JWT (jsonwebtoken) | Authentication Tokens |
| bcryptjs | Password Hashing |
| Cloudinary | Image Storage |
| express-fileupload | File Upload Handling |
| cookie-parser | Cookie Management |
| dotenv | Environment Variables |
| nodemon | Dev Auto-restart |

---

## 📁 Project Structure

```
blog-app-main/
├── frontend/                  # React + Vite frontend
│   ├── src/
│   │   ├── components/        # Reusable UI components (Navbar, Footer, Home)
│   │   ├── pages/             # Page components (Blogs, About, Contact, Login, Register, etc.)
│   │   ├── dashboard/         # Admin dashboard components
│   │   ├── context/           # Auth context (AuthProvider)
│   │   ├── App.jsx            # Root component with routing
│   │   └── main.jsx           # Entry point
│   ├── public/
│   ├── index.html
│   └── package.json
│
└── backend/                   # Node.js + Express backend
    ├── controller/
    │   ├── user.controller.js # Register, Login, Logout, Profile
    │   └── blog.controller.js # CRUD for blogs
    ├── models/
    │   ├── user.model.js      # User schema
    │   └── blog.model.js      # Blog schema
    ├── routes/
    │   ├── user.route.js      # /api/users/*
    │   └── blog.route.js      # /api/blogs/*
    ├── middleware/
    │   └── authUser.js        # isAuthenticated, isAdmin middleware
    ├── jwt/
    │   └── AuthToken.js       # JWT token creation & cookie setup
    ├── .env                   # Environment variables (DO NOT COMMIT)
    ├── index.js               # Entry point
    └── package.json
```

---

## ⚙️ API Endpoints

### User Routes — `/api/users`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/register` | Public | Register a new user |
| POST | `/login` | Public | Login user |
| GET | `/logout` | Protected | Logout user |
| GET | `/my-profile` | Protected | Get logged-in user's profile |
| GET | `/admins` | Public | Get all admin users |

### Blog Routes — `/api/blogs`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/create` | Admin only | Create a new blog post |
| GET | `/all-blogs` | Public | Get all blog posts |
| GET | `/single-blog/:id` | Protected | Get a single blog post |
| GET | `/my-blog` | Admin only | Get blogs by logged-in admin |
| PUT | `/update/:id` | Admin only | Update a blog post |
| DELETE | `/delete/:id` | Admin only | Delete a blog post |

---

## 🔧 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or above)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)
- [Cloudinary](https://cloudinary.com/) account (for image uploads)
- [Git](https://git-scm.com/)

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/blog-app.git
cd blog-app
```

---

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` folder:

```env
PORT=4001
MONOG_URI=your_mongodb_connection_string

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_SECRET_KEY=your_cloudinary_secret_key

JWT_SECRET_KEY=your_jwt_secret_key

FRONTEND_URL=http://localhost:5173
```

Start the backend server:

```bash
npm start
```

The backend will run on **http://localhost:4001**

---

### 3. Setup Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend will run on **http://localhost:5173**

---

## 🌐 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Port for the backend server (e.g. `4001`) |
| `MONOG_URI` | MongoDB connection string |
| `CLOUD_NAME` | Cloudinary cloud name |
| `CLOUD_API_KEY` | Cloudinary API key |
| `CLOUD_SECRET_KEY` | Cloudinary API secret |
| `JWT_SECRET_KEY` | Secret key used to sign JWT tokens |
| `FRONTEND_URL` | URL of the frontend (for CORS) |

> ⚠️ **Never commit your `.env` file to version control!**

---

## 👤 Author

**Akhil K**

---

## 📄 License

This project is licensed under the **ISC License**.
