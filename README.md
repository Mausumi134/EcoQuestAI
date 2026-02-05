# 🌍 EcoQuestAI

An AI-powered gamified learning platform that makes environmental education engaging and interactive through games, quizzes, and real-time collaboration.

## 📋 Overview

EcoQuestAI is a comprehensive educational platform designed to teach environmental awareness through interactive games, articles, and collaborative learning experiences. The platform features role-based dashboards for students and teachers, real-time multiplayer games, and institution management capabilities.

## ✨ Features

- 🎮 **Interactive Games**: Eco Strike, Recycle Rush, and Eco Sprint
- 📚 **Educational Content**: Curated articles and learning materials
- 👥 **Role-Based Dashboards**: Separate interfaces for students and teachers
- 🏫 **Institution Management**: Complete CRUD operations for schools/colleges
- 🏆 **Gamification**: Points, levels, and leaderboards
- 🔄 **Real-time Collaboration**: WebSocket-based multiplayer features
- 📊 **Analytics**: Track student progress and engagement
- 🎨 **Modern UI**: Smooth animations with Framer Motion

## 🏗️ Architecture

```
EcoQuestAI/
├── client/          # Next.js frontend application
├── server/          # Express.js backend API
└── python/          # Apache Airflow data pipelines
```

## 🚀 Quick Start

### Prerequisites

- Node.js 20+
- Python 3.8+
- PostgreSQL
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone https://github.com/Mausumi134/EcoQuestAI.git
cd EcoQuestAI
```

2. Setup Client
```bash
cd client
npm install
cp .example.env .env
npm run dev
```

3. Setup Server
```bash
cd server
npm install
cp .env.example .env
# Configure database and environment variables
npm run dev
```

4. Setup Python/Airflow (optional)
```bash
cd python
astro dev start
```

## 🛠️ Tech Stack

### Frontend
- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- Framer Motion
- Socket.io Client

### Backend
- Express.js
- Prisma ORM
- PostgreSQL
- JWT Authentication
- Socket.io
- Nodemailer

### Data Pipeline
- Apache Airflow
- Astronomer

## 📖 Documentation

- [Client Documentation](./client/README.md)
- [Server API Documentation](./server/INSTITUTION_API.md)
- [Python/Airflow Documentation](./python/README.md)

## 🎮 Games

### Eco Strike
A fast-paced action game where players defend the environment from pollution threats.

### Recycle Rush
Sort waste into correct bins in this time-based recycling challenge.

### Eco Sprint
Race through environmental challenges while learning sustainability concepts.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the ISC License.

## 👥 Team

Built with ❤️ by the EcoQuestAI team

## 📞 Contact

For questions or support, please open an issue on GitHub.
