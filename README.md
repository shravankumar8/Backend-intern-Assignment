# Scalable API - Backend Developer Intern Assignment

## 🎯 Project Overview
This is a complete implementation of a **Scalable REST API with Authentication & Role-Based Access** built for a Backend Developer Intern position. The project includes both backend API and frontend UI to demonstrate the API functionality.

## 🚀 Features
- ✅ **JWT Authentication** with user registration & login
- ✅ **Role-Based Access Control** (User vs Admin)
- ✅ **CRUD Operations** for task management
- ✅ **Input Validation** and sanitization
- ✅ **API Documentation** with Swagger UI
- ✅ **PostgreSQL Database** with Prisma ORM
- ✅ **React Frontend** with Tailwind CSS
- ✅ **Docker Support** for containerization
- ✅ **Deployment Ready** for Render (backend) and Vercel (frontend)

## 📁 Project Structure
```
scalable-api-intern/
├── backend/
│   ├── controllers/         # Business logic
│   ├── middleware/          # Auth, validation, error handling
│   ├── routes/              # API endpoints
│   ├── prisma/              # Database schema
│   ├── server.js            # Main server file
│   ├── package.json
│   ├── .env.example
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── services/        # API integration
│   │   └── App.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
└── README.md
```

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js (Latest LTS)
- **Framework**: Express.js
- **Database**: PostgreSQL + Prisma ORM
- **Authentication**: JWT + bcrypt.js
- **Validation**: express-validator
- **Documentation**: Swagger UI
- **Security**: Helmet, CORS, Rate limiting

### Frontend
- **Framework**: React.js with Vite
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Routing**: React Router DOM

## ⚡ Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL database
- Git

### 1. Clone & Setup
```bash
git clone <your-repo-url>
cd scalable-api-intern
```

### 2. Backend Setup
```bash
cd backend

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env
# Edit .env with your database URL and JWT secret

# Setup database
npx prisma migrate dev --name init
npx prisma generate

# Start server
npm run dev
```

Backend will run on `http://localhost:3000`
API docs available at `http://localhost:3000/api-docs`

### 3. Frontend Setup
```bash
cd ../frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:3000/api" > .env

# Start development server
npm run dev
```

Frontend will run on `http://localhost:5173`

## 🔗 API Endpoints

### Authentication
```
POST /api/auth/register  - Register new user
POST /api/auth/login     - Login user
GET  /api/auth/profile   - Get user profile (protected)
```

### Tasks (Protected Routes)
```
GET    /api/tasks        - Get all tasks
GET    /api/tasks/:id    - Get task by ID
POST   /api/tasks        - Create new task
PUT    /api/tasks/:id    - Update task
DELETE /api/tasks/:id    - Delete task
```

### Documentation
```
GET /api-docs           - Swagger API documentation
GET /                   - API health check
```

## 🔐 Authentication & Authorization

### User Roles
- **USER**: Can manage their own tasks
- **ADMIN**: Can view and manage all tasks

### JWT Security
- 24-hour token expiration
- Secure password hashing with bcrypt
- Token-based authentication for all protected routes

## 📝 Database Schema

### Users Table
```sql
- id (String, Primary Key)
- email (String, Unique)
- password (String, Hashed)
- name (String)
- role (Enum: USER, ADMIN)
- createdAt (DateTime)
- updatedAt (DateTime)
```

### Tasks Table
```sql
- id (String, Primary Key)
- title (String)
- description (String, Optional)
- status (Enum: PENDING, IN_PROGRESS, COMPLETED)
- priority (Enum: LOW, MEDIUM, HIGH)
- userId (String, Foreign Key)
- createdAt (DateTime)
- updatedAt (DateTime)
```

## 🐳 Docker Deployment

### Build and Run
```bash
# Backend
cd backend
docker build -t scalable-api-backend .
docker run -p 3000:3000 --env-file .env scalable-api-backend

# Frontend
cd frontend
docker build -t scalable-api-frontend .
docker run -p 3000:3000 scalable-api-frontend
```

## 🚀 Production Deployment

### Backend (Render)
1. Connect GitHub repository
2. Build Command: `npm install && npx prisma generate && npx prisma migrate deploy`
3. Start Command: `npm start`
4. Add environment variables in dashboard

### Frontend (Vercel)
1. Connect GitHub repository
2. Build Command: `npm run build`
3. Output Directory: `dist`
4. Environment Variable: `VITE_API_URL=your-backend-url`

## 🧪 Testing the API

### Sample Test Data
```javascript
// Register Admin User
{
  "email": "admin@example.com",
  "password": "Admin123!",
  "name": "Admin User",
  "role": "ADMIN"
}

// Register Regular User
{
  "email": "user@example.com", 
  "password": "User123!",
  "name": "Regular User",
  "role": "USER"
}

// Create Task
{
  "title": "Complete Backend Assignment",
  "description": "Build scalable REST API with authentication",
  "priority": "HIGH"
}
```

## 📈 Scalability Considerations

### Current Implementation
- **Modular Architecture**: Clean separation of concerns
- **Database Indexing**: Optimized queries with proper indexes
- **JWT Stateless Auth**: Horizontal scaling friendly
- **Error Handling**: Centralized error management
- **Input Validation**: Comprehensive request validation

### Future Enhancements
1. **Caching Layer**
   - Redis for session management
   - Query result caching
   - Rate limiting with Redis

2. **Microservices Architecture**
   - Split auth and task services
   - API Gateway for routing
   - Service discovery

3. **Load Balancing**
   - Nginx reverse proxy
   - PM2 cluster mode
   - Database read replicas

4. **Monitoring & Logging**
   - Application Performance Monitoring
   - Structured logging with Winston
   - Health check endpoints

## 🔧 Development Scripts

### Backend
```bash
npm start       # Start production server
npm run dev     # Start with nodemon
npm run db:generate  # Generate Prisma client
npm run db:migrate   # Run database migrations
npm run db:studio    # Open Prisma Studio
```

### Frontend
```bash
npm run dev     # Start development server
npm run build   # Build for production
npm run preview # Preview production build
```

## 🛡️ Security Features
- Password hashing with bcrypt (12 salt rounds)
- JWT secret key protection
- Input sanitization and validation
- Rate limiting (100 requests per 15 minutes)
- CORS configuration
- Security headers with Helmet
- SQL injection prevention with Prisma

## 📊 Performance Optimizations
- Database connection pooling
- Efficient database queries with Prisma
- Pagination for large datasets
- Proper HTTP status codes
- Optimized frontend bundle size

## 🎯 Assignment Completion Checklist
- [x] Backend API with authentication
- [x] Role-based access control
- [x] CRUD operations for tasks
- [x] Input validation and error handling
- [x] Swagger API documentation
- [x] PostgreSQL database with Prisma
- [x] React frontend with authentication
- [x] Responsive UI with Tailwind CSS
- [x] Docker configuration
- [x] Deployment ready (Render + Vercel)
- [x] README with setup instructions
- [x] Scalability considerations documented

## 👨‍💻 Developer Notes
This project demonstrates clean, maintainable code suitable for an intern-level backend developer. The architecture is simple yet scalable, following industry best practices while remaining easy to understand and extend.

---

**Built with ❤️ for Backend Developer Intern Assignment**# Backend-intern-Assignment
