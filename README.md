# 📝 Blog App — Full Stack MERN Blog Application

<div align="center">

![Blog App Banner](https://img.shields.io/badge/Blog-App-blueviolet?style=for-the-badge&logo=react)
![MERN Stack](https://img.shields.io/badge/Stack-MERN-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)
![Node](https://img.shields.io/badge/Node.js-v18+-brightgreen?style=for-the-badge&logo=node.js)

A full-stack blog platform with **JWT Authentication**, **Admin Dashboard**, **Role-Based Access Control**, and **Cloudinary Image Uploads** — built with the MERN stack.

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Authentication** | Secure Register / Login / Logout using JWT stored in HTTP-only cookies |
| 👥 **Role-Based Access** | Two roles: `user` and `admin`, each with specific access levels |
| 📝 **Blog CRUD** | Admins can Create, Read, Update & Delete blog posts |
| 🖼️ **Image Uploads** | Profile photos & blog images uploaded to Cloudinary |
| 📊 **Admin Dashboard** | Dedicated sidebar dashboard for managing blogs and profile |
| 🌐 **Public Blog Feed** | All users can browse published blog posts |
| 🔍 **Blog Detail Page** | Clickable blog cards with full detail view |
| 👤 **Creators Page** | Lists all admin authors on the platform |
| 📱 **Responsive Design** | Fully responsive UI built with TailwindCSS |
| 🛡️ **Protected Routes** | Middleware protection on both frontend and backend |

---

## 🛠️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | 18.3.1 | UI Framework |
| **Vite** | 5.4.1 | Build Tool & Dev Server |
| **React Router DOM** | 6.26.1 | Client-Side Routing |
| **Axios** | 1.7.5 | HTTP Client |
| **TailwindCSS** | 3.4.10 | Utility-First Styling |
| **React Hot Toast** | 2.4.1 | Toast Notifications |
| **React Hook Form** | 7.53.0 | Form State Management |
| **React Icons** | 5.3.0 | Icon Library |
| **React Spinners** | 0.14.1 | Loading Spinners |
| **React Multi Carousel** | 2.8.5 | Carousel Component |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Node.js + Express** | 4.19.2 | Server & REST API |
| **MongoDB + Mongoose** | 8.5.3 | Database & ODM |
| **jsonwebtoken** | 9.0.2 | JWT Auth Tokens |
| **bcryptjs** | 2.4.3 | Password Hashing |
| **Cloudinary** | 2.4.0 | Cloud Image Storage |
| **express-fileupload** | 1.5.1 | File Upload Handling |
| **cookie-parser** | 1.4.6 | Cookie Parsing |
| **cors** | 2.8.5 | Cross-Origin Requests |
| **dotenv** | 16.4.5 | Environment Variables |
| **nodemon** | 3.1.4 | Dev Auto-Restart |
| **validator** | 13.12.0 | Input Validation |

---

## 📁 Project Structure

```
blog-app-main/
│
├── frontend/                        # React + Vite frontend
│   ├── public/
│   ├── index.html
│   ├── package.json
│   └── src/
│       ├── App.jsx                  # Root component with all routes
│       ├── main.jsx                 # Entry point
│       ├── index.css                # Global styles
│       │
│       ├── components/              # Shared UI components
│       │   ├── Navbar.jsx
│       │   ├── Footer.jsx
│       │   └── Home.jsx
│       │
│       ├── pages/                   # Route-level page components
│       │   ├── Blogs.jsx            # All blogs listing
│       │   ├── About.jsx            # About page
│       │   ├── Contact.jsx          # Contact page
│       │   ├── Creators.jsx         # Admin authors list
│       │   ├── Dashboard.jsx        # Protected dashboard entry
│       │   ├── Detail.jsx           # Single blog detail view
│       │   ├── Login.jsx            # Login page
│       │   ├── Register.jsx         # Register page
│       │   └── NotFound.jsx         # 404 page
│       │
│       ├── dashboard/               # Admin dashboard components
│       │   ├── Sidebar.jsx          # Dashboard navigation
│       │   ├── MyProfile.jsx        # View own profile
│       │   ├── MyBlogs.jsx          # Manage own blogs
│       │   ├── CreateBlog.jsx       # Create new blog post
│       │   └── UpdateBlog.jsx       # Edit existing blog post
│       │
│       └── context/
│           └── AuthProvider.jsx     # Global auth context & state
│
└── backend/                         # Node.js + Express backend
    ├── index.js                     # Server entry point
    ├── package.json
    ├── .env                         # Environment variables (DO NOT COMMIT)
    │
    ├── controller/
    │   ├── user.controller.js       # Register, Login, Logout, Profile
    │   └── blog.controller.js       # Blog CRUD operations
    │
    ├── models/
    │   ├── user.model.js            # User Mongoose schema
    │   └── blog.model.js            # Blog Mongoose schema
    │
    ├── routes/
    │   ├── user.route.js            # /api/users/* endpoints
    │   └── blog.route.js            # /api/blogs/* endpoints
    │
    ├── middleware/
    │   └── authUser.js              # isAuthenticated, isAdmin middleware
    │
    └── jwt/
        └── AuthToken.js             # JWT token creation & cookie setup
```

---

## ⚙️ API Reference

### 🔑 User Routes — `/api/users`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/register` | Public | Register a new user with optional photo |
| `POST` | `/login` | Public | Login with email, password & role |
| `GET` | `/logout` | Protected | Clear JWT cookie and logout |
| `GET` | `/my-profile` | Protected | Get currently logged-in user's profile |
| `GET` | `/admins` | Public | Get list of all admin users |

### 📝 Blog Routes — `/api/blogs`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/create` | Admin only | Create a new blog post with image |
| `GET` | `/all-blogs` | Public | Fetch all published blog posts |
| `GET` | `/single-blog/:id` | Protected | Get one blog post by ID |
| `GET` | `/my-blog` | Admin only | Get all blogs by logged-in admin |
| `PUT` | `/update/:id` | Admin only | Update a blog post |
| `DELETE` | `/delete/:id` | Admin only | Delete a blog post |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) **v18 or above**
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [MongoDB](https://www.mongodb.com/) (local instance or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- [Cloudinary Account](https://cloudinary.com/) (for image hosting)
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

Create a `.env` file inside the `backend/` folder:

```env
PORT=4001
MONOG_URI=your_mongodb_connection_string

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_SECRET_KEY=your_cloudinary_api_secret

JWT_SECRET_KEY=your_super_secret_jwt_key

FRONTEND_URL=http://localhost:5173
```

Start the backend dev server:

```bash
npm start
```

> ✅ Backend will run at **http://localhost:4001**

---

### 3. Setup Frontend

Open a new terminal window:

```bash
cd frontend
npm install
npm run dev
```

> ✅ Frontend will run at **http://localhost:5173**

---

## 🌐 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | ✅ | Port for the Express server (e.g. `4001`) |
| `MONOG_URI` | ✅ | MongoDB connection string (Atlas or local) |
| `CLOUD_NAME` | ✅ | Your Cloudinary cloud name |
| `CLOUD_API_KEY` | ✅ | Your Cloudinary API key |
| `CLOUD_SECRET_KEY` | ✅ | Your Cloudinary API secret |
| `JWT_SECRET_KEY` | ✅ | Secret key for signing JWT tokens |
| `FRONTEND_URL` | ✅ | Frontend URL for CORS (e.g. `http://localhost:5173`) |

> ⚠️ **Never commit your `.env` file to version control!** It is already included in `.gitignore`.

---

## 🔐 Authentication Flow

```
User Registers / Logs In
        │
        ▼
Backend validates credentials & role
        │
        ▼
JWT Token created & stored in HTTP-only cookie
        │
        ▼
Frontend stores token in localStorage (for route guarding)
        │
        ▼
Protected routes check token via isAuthenticated middleware
        │
        ▼
Admin routes additionally verify role via isAdmin middleware
```

---

## 🗺️ Application Routes

| Route | Access | Description |
|---|---|---|
| `/` | Protected | Home page (redirects to `/login` if not authenticated) |
| `/blogs` | Public | Browse all blog posts |
| `/blog/:id` | Protected | Full blog post detail view |
| `/about` | Public | About page |
| `/contact` | Public | Contact page |
| `/creators` | Public | List of all admin authors |
| `/login` | Public | Login page |
| `/register` | Public | Registration page |
| `/dashboard` | Admin only | Admin dashboard with sidebar |
| `/blog/update/:id` | Admin only | Edit a specific blog post |
| `*` | Public | 404 Not Found page |

---

## 📸 Image Upload Details

Images are handled via `express-fileupload` and streamed to Cloudinary in two places:

- **User Registration** — Optional profile photo (supports JPEG, PNG, WebP)
- **Blog Creation / Update** — Blog cover/thumbnail image

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. **Fork** the repository
2. **Create** your feature branch: `git checkout -b feature/your-feature`
3. **Commit** your changes: `git commit -m 'Add some feature'`
4. **Push** to the branch: `git push origin feature/your-feature`
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **ISC License**.

---

## 👤 Author

**Piyush Pathak**

- GitHub: [@piyushpathak01]([https://github.com/piyushpathak01/blog-application])

---

<div align="center">

Made with ❤️ using the MERN Stack

⭐ Star this repo if you found it helpful!

</div>
