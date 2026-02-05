# 🎨 EcoQuestAI Client

Modern Next.js frontend application for the EcoQuestAI platform with interactive games, animations, and real-time features.

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- npm, yarn, pnpm, or bun

### Installation

```bash
# Install dependencies
npm install

# Copy environment variables
cp .example.env .env

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
client/
├── app/                      # Next.js App Router
│   ├── home/                # Landing page
│   ├── auth-model/          # Authentication
│   ├── games/               # Game pages
│   │   ├── eco-strike/
│   │   ├── recycle-rush/
│   │   └── eco-sprint/
│   ├── articles/            # Educational content
│   ├── student-dashboard/   # Student interface
│   ├── teacher-dashboard/   # Teacher interface
│   └── course-detail/       # Course information
├── components/              # Reusable components
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── Footer.tsx
│   └── games/              # Game components
├── lib/                    # Utilities
│   └── animations.ts       # Framer Motion configs
└── public/                 # Static assets
    ├── eco-strike/
    ├── recycle-rush/
    └── eco-sprint/
```

## 🛠️ Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **Animations**: Framer Motion 12
- **Icons**: Lucide React, React Icons
- **Real-time**: Socket.io Client
- **Linting**: ESLint 9

## 📜 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 🎮 Features

### Pages

- **Home**: Landing page with hero section and features
- **Games**: Interactive environmental games
  - Eco Strike: Action-based pollution defense
  - Recycle Rush: Waste sorting challenge
  - Eco Sprint: Environmental racing game
- **Articles**: Educational content browser
- **Dashboards**: Role-based interfaces for students and teachers
- **Authentication**: Login/signup modal

### Components

- **Navbar**: Responsive navigation with user menu
- **Hero**: Animated landing section
- **Footer**: Site-wide footer with links
- **PageTransition**: Smooth page transitions
- **LogoLoop**: Animated partner logos
- **UserButton**: User profile dropdown
- **Game Components**: Reusable game UI elements

### Animations

Custom Framer Motion animations for:
- Page transitions
- Component reveals
- Scroll-based effects
- Interactive elements

## 🔧 Configuration

### Environment Variables

Create `.env` file:

```env
NEXT_PUBLIC_API_URL=http://localhost:6900
NEXT_PUBLIC_SOCKET_URL=http://localhost:6900
```

### Tailwind CSS

Configured with custom colors, animations, and responsive breakpoints. See `postcss.config.mjs` for PostCSS setup.

### TypeScript

Strict mode enabled with path aliases configured in `tsconfig.json`.

## 🎨 Styling Guidelines

- Use Tailwind utility classes
- Follow mobile-first responsive design
- Implement dark mode support where applicable
- Use Framer Motion for animations
- Maintain consistent spacing and typography

## 🚢 Deployment

### Vercel (Recommended)

```bash
# Deploy to Vercel
vercel deploy
```

### Docker

```bash
# Build image
docker build -t ecoquest-client .

# Run container
docker run -p 3000:3000 ecoquest-client
```

### Manual Build

```bash
npm run build
npm run start
```

## 🔗 API Integration

The client connects to the backend API at `NEXT_PUBLIC_API_URL`. Ensure the server is running before starting the client.

## 📱 Responsive Design

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 🎯 Performance

- Server-side rendering with Next.js
- Image optimization with next/image
- Code splitting and lazy loading
- Optimized fonts with next/font

## 🐛 Troubleshooting

**Port already in use:**
```bash
# Kill process on port 3000
npx kill-port 3000
```

**Build errors:**
```bash
# Clear cache and reinstall
rm -rf .next node_modules
npm install
```

## 📚 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Framer Motion](https://www.framer.com/motion/)
- [Socket.io Client](https://socket.io/docs/v4/client-api/)
