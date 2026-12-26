# GitHub Clone 🚀

A GitHub-inspired web application built using React.js, Node.js, Express.js, MongoDB and AWS services. This project provides a platform for users to create accounts, manage their profiles and interact with repository-related features.

## 🌐 Live Demo

[Visit GitHub Clone – Login](https://aws-frontend-github-clone.vercel.app/auth)

## ✨ Features

- User Registration and Login
- Secure User Authentication
- User Profile Management
- Repository Listing and Management
- Backend API Integration
- MongoDB Database Integration
- AWS S3 Integration for File Storage
- Responsive User Interface

## 🛠️ Tech Stack

**Frontend**

- React.js
- Vite
- JavaScript
- HTML5
- CSS3
- Axios

**Backend**

- Node.js
- Express.js
- REST APIs
- Socket.IO
- JWT Authentication

**Database & Storage**

- MongoDB Atlas
- Mongoose
- AWS S3

**Deployment**

- Vercel (Frontend)
- Render (Backend)
- MongoDB Atlas (Database)

## 📂 Project Structure

**Frontend**
```text
AWS-Frontend-Github-Clone/
├── public/
├── src/
│   └── components/
│       ├── auth/
│       ├── dashboard/
│       └── user/
├── package.json
├── vite.config.js
└── vercel.json
```

**Backend**
```text
AWS-backend-Github-Clone/
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── index.js
└── package.json
```

## ⚙️ Installation and Setup

### 1. Clone the Frontend Repository

```bash
git clone https://github.com/md-tarik-izhar/AWS-Frontend-Github-Clone.git
cd AWS-Frontend-Github-Clone
npm install
```

### 2. Frontend Environment Setup

Create a `.env` file in the frontend root directory:

```env
VITE_API_URL=http://localhost:3002
```

Start the frontend development server:

```bash
npm run dev
```

### 3. Clone the Backend Repository

Open another terminal:

```bash
git clone https://github.com/md-tarik-izhar/AWS-backend-Github-Clone.git
cd AWS-backend-Github-Clone
npm install
```

### 4. Backend Environment Setup

Create a `.env` file inside the backend root directory and configure the required environment variables:

```env
PORT=3002
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
```

Configure your AWS credentials and bucket settings as required by the backend code.

Start the backend server using the command configured in `Backend/package.json`:

```bash
node index.js
```

## 🚀 Deployment

- **Frontend:** [Vercel](https://vercel.com/)
- **Backend:** [Render](https://render.com/)
- **Database:** [MongoDB Atlas](https://www.mongodb.com/atlas)
- **File Storage:** AWS S3

## 👨‍💻 Developer

**Md Tarik Izhar**

- GitHub: [md-tarik-izhar](https://github.com/md-tarik-izhar)
- LinkedIn: [md-tarik-izhar](https://www.linkedin.com/in/md-tarik-izhar/)

---

⭐ If you like this project, consider giving it a star!


# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
