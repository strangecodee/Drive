# Project Drive

A modern, full-stack file management application inspired by Google Drive. Built with a React 19 frontend and Node.js/Express backend, featuring secure file storage, sharing capabilities, and a clean, intuitive dark-themed interface.

![Project Drive](https://img.shields.io/badge/Project-Drive-blue?style=for-the-badge)
![React](https://img.shields.io/badge/React-19.2.0-blue?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-22.13.0-green?style=flat-square)
![Express.js](https://img.shields.io/badge/Express.js-5.1.0-black?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-8.17.0-green?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-2.53.0-orange?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1.17-blue?style=flat-square)

## ✨ Features

### 🔐 Authentication & Security

- **User Registration/Login**: Secure user authentication with JWT tokens
- **Password Hashing**: bcrypt-based password encryption
- **Protected Routes**: Middleware-based route protection
- **Session Management**: Token-based authentication system

### 📁 File Management

- **File Upload**: Secure multipart file uploads with Multer and Supabase Storage
- **File Download**: Direct file downloads with proper headers and authentication
- **File Deletion**: Complete removal from both database and cloud storage
- **File Metadata**: Comprehensive file information storage (name, size, type, upload date)
- **File Organization**: User-specific file isolation and management

### 🔗 File Sharing

- **Shareable Links**: Generate unique, secure shareable links for files
- **Password Protection**: Optional password protection for shared files
- **Expiration Control**: Set custom expiration times for shared links
- **Email Notifications**: Automated email sharing notifications via Nodemailer
- **Public Access**: Password-protected public file access without authentication

### 🎨 User Interface

- **Modern Dark Theme**: Beautiful dark UI optimized for file management
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Toast Notifications**: Real-time user feedback with custom toast system
- **Loading States**: Smooth loading indicators and progress feedback
- **Intuitive Navigation**: Clean, Google Drive-inspired interface

### 🛠️ Technical Features

- **RESTful API**: Well-structured Express.js API endpoints
- **Error Handling**: Comprehensive error handling and validation
- **File Validation**: Size limits and MIME type restrictions
- **Database Integration**: MongoDB with Mongoose ODM
- **Cloud Storage**: Supabase Storage for scalable file management
- **CORS Support**: Cross-origin resource sharing configuration

## 🛠️ Tech Stack

### Backend

- **Runtime**: Node.js 22.13.0
- **Framework**: Express.js 5.1.0
- **Database**: MongoDB 8.17.0 with Mongoose
- **File Storage**: Supabase Storage 2.53.0
- **Authentication**: JSON Web Tokens (jsonwebtoken)
- **File Upload**: Multer
- **Email Service**: Nodemailer
- **Security**: bcrypt, CORS, Cookie Parser
- **Validation**: Express Validator

### Frontend

- **Framework**: React 19.2.0 with Vite 7.2.4
- **Styling**: Tailwind CSS 4.1.17
- **Routing**: React Router DOM 7.9.6
- **HTTP Client**: Axios 1.13.2
- **Icons**: React Icons 5.5.0
- **State Management**: React Hooks
- **Build Tool**: Vite with React plugin

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **MongoDB** (local installation or MongoDB Atlas cloud instance)
- **Supabase Account** (for file storage and configuration)

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/project-drive.git
   cd project-drive
   ```

2. **Backend Setup:**

   ```bash
   cd backend
   npm install
   ```

3. **Frontend Setup:**

   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Configuration:**

   Create a `.env` file in the `backend` directory:

   ```env
   # Database Configuration
   MONGO_URI=mongodb://localhost:27017/project-drive

   # JWT Authentication
   JWT_SECRET=your_super_secret_jwt_key_here_change_this_in_production

   # Supabase Configuration
   SUPABASE_URL=https://your-project-ref.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

   # Email Configuration (Optional - for file sharing notifications)
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_SECURE=false
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   EMAIL_FROM=your_email@gmail.com

   # Frontend URL (for generating share links)
   FRONTEND_URL=http://localhost:5173
   ```

5. **Start the Backend Server:**

   ```bash
   cd backend
   npm run dev
   ```

   Backend will be available at `http://localhost:5000`

6. **Start the Frontend Development Server:**
   ```bash
   cd ../frontend
   npm run dev
   ```
   Frontend will be available at `http://localhost:5173`

## 📖 API Documentation

### Authentication Endpoints

| Method | Endpoint             | Description       | Request Body                                                        |
| ------ | -------------------- | ----------------- | ------------------------------------------------------------------- |
| `POST` | `/api/user/register` | Register new user | `{ "username": "string", "email": "string", "password": "string" }` |
| `POST` | `/api/user/login`    | User login        | `{ "email": "string", "password": "string" }`                       |
| `POST` | `/api/user/logout`   | User logout       | -                                                                   |

### File Management Endpoints

| Method   | Endpoint                   | Description             | Auth Required | Request Body                                                       |
| -------- | -------------------------- | ----------------------- | ------------- | ------------------------------------------------------------------ |
| `GET`    | `/api/file`                | Get all user files      | ✅            | -                                                                  |
| `GET`    | `/api/file/:id`            | Get file metadata by ID | ✅            | -                                                                  |
| `GET`    | `/api/file/download/:path` | Download file by path   | ✅            | -                                                                  |
| `DELETE` | `/api/file/:id`            | Delete file by ID       | ✅            | -                                                                  |
| `POST`   | `/api/upload`              | Upload new file         | ✅            | `multipart/form-data`                                              |
| `POST`   | `/api/file/share/:id`      | Share file with link    | ✅            | `{ "email": "string", "password": "string", "expiresIn": number }` |
| `GET`    | `/api/file/shared/:linkId` | Access shared file      | ❌            | `{ "password": "string" }` (if protected)                          |

### API Request/Response Examples

**User Registration:**

```bash
curl -X POST http://localhost:5000/api/user/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

**User Login:**

```bash
curl -X POST http://localhost:5000/api/user/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepassword123"
  }'
```

**Upload File:**

```bash
curl -X POST http://localhost:5000/api/upload \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "file=@/path/to/your/document.pdf"
```

**Get User Files:**

```bash
curl -X GET http://localhost:5000/api/file \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

**Share File:**

```bash
curl -X POST http://localhost:5000/api/file/share/64f1a2b3c4d5e6f7g8h9i0j1 \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "friend@example.com",
    "password": "optional_password",
    "expiresIn": 24
  }'
```

**Access Shared File:**

```bash
curl -X GET http://localhost:5000/api/file/shared/abc123def456 \
  -H "Content-Type: application/json" \
  -d '{
    "password": "shared_password"
  }'
```

## 📁 Project Structure

```
project-drive/
├── backend/
│   ├── config/
│   │   ├── db.js                    # MongoDB connection configuration
│   │   ├── multer.config.js         # Multer file upload configuration
│   │   └── supabaseClient.js        # Supabase client initialization
│   ├── controllers/
│   │   ├── file.controller.js       # File CRUD operations logic
│   │   ├── upload.controller.js     # File upload handling
│   │   └── user.controller.js       # User authentication logic
│   ├── middlewares/
│   │   └── auth.js                  # JWT authentication middleware
│   ├── models/
│   │   ├── files.models.js          # File schema definition
│   │   ├── sharedLink.model.js      # Shared link schema
│   │   └── user.model.js            # User schema definition
│   ├── routes/
│   │   ├── file.routes.js           # File-related API routes
│   │   ├── upload.routes.js         # Upload API routes
│   │   └── user.routes.js           # Authentication routes
│   ├── app.js                       # Express application setup
│   ├── package.json                 # Backend dependencies
│   └── .gitignore                   # Git ignore rules
├── frontend/
│   ├── public/
│   │   └── vite.svg                 # Vite logo
│   ├── src/
│   │   ├── apiClient.js             # Axios HTTP client configuration
│   │   ├── App.jsx                  # Main React application component
│   │   ├── main.jsx                 # React application entry point
│   │   ├── toastContext.jsx         # Toast notification context
│   │   ├── index.css                # Global styles and Tailwind imports
│   │   ├── assets/
│   │   │   └── react.svg            # React logo
│   │   └── pages/
│   │       ├── Index.jsx            # Landing page component
│   │       ├── Login.jsx            # User login page
│   │       ├── Register.jsx         # User registration page
│   │       ├── Home.jsx             # Main dashboard with file list
│   │       └── FileView.jsx         # Individual file view page
│   ├── index.html                   # HTML template
│   ├── package.json                 # Frontend dependencies
│   ├── vite.config.js               # Vite build configuration
│   └── eslint.config.js             # ESLint configuration
└── README.md                        # Project documentation
```

## 🚀 Deployment

### Backend Deployment

1. **Database Setup:**

   - Create a MongoDB Atlas cluster or use a local MongoDB instance
   - Update `MONGO_URI` in environment variables

2. **Supabase Configuration:**

   - Create a new Supabase project
   - Set up a storage bucket named `drive-storage`
   - Configure storage policies for file access
   - Update Supabase credentials in environment variables

3. **Environment Variables:**

   - Set all required environment variables in your hosting platform
   - Ensure `FRONTEND_URL` points to your deployed frontend

4. **Deployment Platforms:**
   - **Railway**: Connect GitHub repo, set environment variables
   - **Heroku**: Use Heroku CLI or GitHub integration
   - **Vercel**: Deploy as serverless functions (requires adapter)
   - **AWS EC2**: Manual server setup with PM2 for process management

### Frontend Deployment

1. **Build Production Bundle:**

   ```bash
   cd frontend
   npm run build
   ```

2. **Environment Variables:**

   - Create `VITE_API_URL` environment variable pointing to your backend
   - Example: `VITE_API_URL=https://your-backend-api.com`

3. **Deployment Platforms:**
   - **Vercel**: Connect GitHub repo, set environment variables
   - **Netlify**: Drag & drop dist folder or connect GitHub
   - **GitHub Pages**: Use GitHub Actions for automated deployment
   - **AWS S3 + CloudFront**: Static hosting with CDN

## 🔧 Troubleshooting

### Common Issues

**MongoDB Connection Error:**

- Verify `MONGO_URI` is correct
- Check network connectivity to MongoDB instance
- Ensure MongoDB is running (for local setup)

**Supabase Upload Errors:**

- Verify Supabase credentials are correct
- Check storage bucket permissions
- Ensure bucket name matches configuration

**JWT Authentication Issues:**

- Verify `JWT_SECRET` is set and matches between requests
- Check token expiration (default: 24 hours)
- Ensure Authorization header format: `Bearer <token>`

**File Upload Failures:**

- Check file size limits (default: configured in Multer)
- Verify supported file types
- Ensure proper multipart/form-data encoding

**CORS Errors:**

- Verify frontend URL is allowed in CORS configuration
- Check if backend is running on correct port

### Development Tips

- Use `npm run dev` in both backend and frontend for hot reloading
- Check browser console and server logs for debugging
- Use Postman or similar tools to test API endpoints
- Ensure all environment variables are properly set

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines

- Follow ESLint configuration for code style
- Write descriptive commit messages
- Test API endpoints thoroughly
- Update documentation for new features

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **[Supabase](https://supabase.com/)** - Excellent backend-as-a-service platform
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[React](https://reactjs.org/)** - JavaScript library for building user interfaces
- **[Express.js](https://expressjs.com/)** - Fast, unopinionated web framework for Node.js
- **[MongoDB](https://www.mongodb.com/)** - NoSQL document database
- **[Vite](https://vitejs.dev/)** - Next generation frontend tooling

## 📞 Support

If you have any questions or need help:

- Open an issue on GitHub
- Check the troubleshooting section above
- Review the API documentation
- Contact the maintainers

---

**Made with ❤️ for developers who love clean, functional file management**
