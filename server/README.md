# 🚀 EcoQuestAI Server

Express.js backend API with Prisma ORM, JWT authentication, and real-time WebSocket support.

## 📋 Overview

RESTful API server providing authentication, institution management, game services, and real-time multiplayer features for the EcoQuestAI platform.

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL 14+
- npm or bun

### Installation

```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Configure database
# Edit .env with your database credentials

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev

# Start development server
npm run dev
```

Server runs at `http://localhost:6900`

## 📁 Project Structure

```
server/
├── src/
│   ├── controllers/          # Request handlers
│   │   ├── auth.controllers.ts
│   │   ├── institutions.controllers.ts
│   │   ├── classes.controllers.ts
│   │   ├── lessons.controllers.ts
│   │   ├── quizzes.controllers.ts
│   │   └── articles.controllers.ts
│   ├── routes/              # API routes
│   │   ├── auth.routes.ts
│   │   ├── institutions.routes.ts
│   │   ├── classes.routes.ts
│   │   ├── lessons.routes.ts
│   │   ├── quizzes.routes.ts
│   │   ├── articles.routes.ts
│   │   └── game.routes.ts
│   ├── middlewares/         # Custom middleware
│   │   └── validToken.ts
│   ├── utils/               # Utilities
│   │   ├── auth.ts
│   │   ├── sendMail.ts
│   │   ├── googleClient.ts
│   │   └── ResponseHelpers.ts
│   ├── prisma/              # Database
│   │   ├── schema.prisma
│   │   ├── client.ts
│   │   └── migrations/
│   ├── game/                # Game server
│   │   └── gameServer.ts
│   ├── types/               # TypeScript types
│   │   ├── api.ts
│   │   └── auth.ts
│   └── server.ts            # Entry point
├── docker-compose.yml       # Development setup
├── docker-compose.prod.yml  # Production setup
└── Dockerfile              # Container image
```

## 🛠️ Tech Stack

- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js 5
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT + bcrypt
- **Real-time**: Socket.io
- **Email**: Nodemailer
- **Validation**: Zod
- **Security**: Helmet, CORS
- **Logging**: Morgan

## 📜 Available Scripts

```bash
npm run dev       # Start development server with watch
npm run build     # Compile TypeScript to JavaScript
npm run start     # Start production server
npm run lint      # Type check with TypeScript
npm run clean     # Remove build directory
```

## 🔐 Environment Variables

Create `.env` file:

```env
# Server
PORT=6900
NODE_ENV=development

# Database
DATABASE_URL="postgresql://user:password@localhost:5432/ecoquest"

# JWT
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=7d

# Email (Nodemailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret

# Frontend URL
CLIENT_URL=http://localhost:3000

# File Upload
MAX_FILE_SIZE=10485760
```

## 🔌 API Endpoints

### Authentication

```
POST   /auth/register          # Register new user
POST   /auth/login             # Login user
POST   /auth/logout            # Logout user
GET    /auth/me                # Get current user
POST   /auth/forgot-password   # Request password reset
POST   /auth/reset-password    # Reset password
POST   /auth/verify-email      # Verify email
```

### Institutions

```
POST   /institutions                # Create institution
GET    /institutions                # List all institutions
GET    /institutions/:id            # Get institution details
PUT    /institutions/:id            # Update institution
DELETE /institutions/:id            # Delete institution
GET    /institutions/:id/statistics # Get statistics
GET    /institutions/:id/students   # List students
GET    /institutions/:id/teachers   # List teachers
GET    /institutions/:id/classes    # List classes
```

### Classes

```
POST   /classes           # Create class
GET    /classes           # List classes
GET    /classes/:id       # Get class details
PUT    /classes/:id       # Update class
DELETE /classes/:id       # Delete class
POST   /classes/:id/join  # Join class
```

### Lessons

```
POST   /lessons           # Create lesson
GET    /lessons           # List lessons
GET    /lessons/:id       # Get lesson details
PUT    /lessons/:id       # Update lesson
DELETE /lessons/:id       # Delete lesson
```

### Quizzes

```
POST   /quizzes              # Create quiz
GET    /quizzes              # List quizzes
GET    /quizzes/:id          # Get quiz details
POST   /quizzes/:id/submit   # Submit quiz answers
GET    /quizzes/:id/results  # Get quiz results
```

### Articles

```
GET    /articles           # List articles
GET    /articles/:id       # Get article details
POST   /articles           # Create article (admin)
PUT    /articles/:id       # Update article (admin)
DELETE /articles/:id       # Delete article (admin)
```

### Games

```
GET    /games              # List available games
POST   /games/score        # Submit game score
GET    /games/leaderboard  # Get leaderboard
```

See [INSTITUTION_API.md](./INSTITUTION_API.md) for detailed API documentation.

## 🎮 WebSocket Events

### Game Events

```javascript
// Client -> Server
socket.emit('join-game', { gameId, playerId })
socket.emit('game-action', { action, data })
socket.emit('leave-game', { gameId })

// Server -> Client
socket.on('game-started', (data) => {})
socket.on('game-update', (state) => {})
socket.on('game-ended', (results) => {})
socket.on('player-joined', (player) => {})
socket.on('player-left', (playerId) => {})
```

## 🗄️ Database Schema

Key models:

- **User**: Students, teachers, admins
- **Institution**: Schools, colleges, universities
- **Class**: Learning groups
- **Lesson**: Educational content
- **Quiz**: Assessments
- **Article**: Learning materials
- **GameScore**: Player achievements
- **Progress**: Learning progress tracking

Run migrations:

```bash
# Create migration
npx prisma migrate dev --name migration_name

# Apply migrations
npx prisma migrate deploy

# Reset database
npx prisma migrate reset

# Open Prisma Studio
npx prisma studio
```

## 🔒 Authentication Flow

1. User registers/logs in
2. Server generates JWT token
3. Token stored in HTTP-only cookie
4. Client includes token in requests
5. Middleware validates token
6. Protected routes accessible

## 🐳 Docker Deployment

### Development

```bash
docker-compose up -d
```

### Production

```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Build Image

```bash
docker build -t ecoquest-server .
docker run -p 6900:6900 --env-file .env ecoquest-server
```

## 🧪 Testing

```bash
# Run tests (when implemented)
npm test

# Test build
./test-build.sh
```

## 📊 Monitoring

- **Logs**: Morgan HTTP request logging
- **Errors**: Centralized error handling
- **Health Check**: `GET /health`

## 🔧 Development Tips

### Hot Reload

Uses `tsx watch` for automatic restart on file changes.

### Database GUI

```bash
npx prisma studio
```

### Type Safety

Run type checking:

```bash
npm run lint
```

### API Testing

Use tools like:
- Postman
- Thunder Client
- curl
- REST Client (VS Code)

## 🚀 Production Deployment

1. Set `NODE_ENV=production`
2. Configure production database
3. Set secure JWT secret
4. Enable HTTPS
5. Configure CORS for production domain
6. Set up process manager (PM2)
7. Configure reverse proxy (Nginx)
8. Enable rate limiting
9. Set up monitoring
10. Configure backups

### PM2 Deployment

```bash
npm install -g pm2
npm run build
pm2 start build/server.js --name ecoquest-api
pm2 save
pm2 startup
```

## 🐛 Troubleshooting

**Database connection failed:**
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Test connection
psql -U user -d ecoquest
```

**Port already in use:**
```bash
# Find process
lsof -i :6900

# Kill process
kill -9 <PID>
```

**Prisma errors:**
```bash
# Regenerate client
npx prisma generate

# Reset database
npx prisma migrate reset
```

## 📚 Learn More

- [Express.js Documentation](https://expressjs.com/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Socket.io Documentation](https://socket.io/docs/)
- [JWT Best Practices](https://jwt.io/introduction)

## 🤝 Contributing

1. Follow TypeScript best practices
2. Use Prisma for database operations
3. Implement proper error handling
4. Add input validation with Zod
5. Write meaningful commit messages
6. Update API documentation
