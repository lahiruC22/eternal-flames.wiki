# Eternal Flames Documentation

> Technical documentation for the Eternal Flames timeline application.

---

## Quick Links

### Getting Started
- **[README](../eternal-flames/README.md)** - Project overview and setup
- **[Installation Guide](../eternal-flames/README.md#getting-started)** - Installation steps
- **[Deployment Guide](Deployment)** - Deployment instructions

### Architecture & Design
- **[Architecture Overview](Architecture)** - System design and components
- ** [Database Schema](Database-Schema)** - PostgreSQL tables and queries
- **[API Documentation](API-Documentation)** - REST endpoint reference

### Additional Topics
- **[Performance Optimizations](Performance-Optimizations)** - Performance techniques
- **[Face Detection Guide](Face-Detection)** - MediaPipe integration
- **[Security Implementation](Security)** - Authentication and security
- **[3D Particle System](3D-Particles)** - Three.js implementation

---

## Documentation Organization

Documentation is organized into these sections:

### Fundamentals
Core technologies used:
- Next.js 16 App Router
- React Server Components and Client Components
- TypeScript strict mode
- Tailwind CSS

### Features
Main features:
- Face detection with MediaPipe
- 3D particle system
- Database pagination and caching
- Image upload and storage
- Authentication

### Operations
Deployment and maintenance:
- Vercel deployment
- Environment configuration
- Database setup

### Development
Development practices:
- Code quality standards
- Git workflow
- TypeScript patterns

---

## Technology Stack

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Framework** | [Next.js 16.1.6](https://nextjs.org/) | Server-first rendering, API routes |
| **UI Library** | [React 19.2.3](https://react.dev/) | Component architecture |
| **Language** | [TypeScript 5](https://www.typescriptlang.org/) | Type safety, developer experience |
| **Styling** | [Tailwind CSS 3.4](https://tailwindcss.com/) | Utility-first CSS framework |
| **Animation** | [Framer Motion 12](https://www.framer.com/motion/) | Declarative animations |
| **3D Graphics** | [Three.js](https://threejs.org/) + [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber) | WebGL rendering |
| **Database** | [Neon PostgreSQL](https://neon.tech/) | Serverless Postgres |
| **Storage** | [Vercel Blob](https://vercel.com/docs/storage/vercel-blob) | Image CDN |
| **Auth** | [NextAuth 5.0](https://authjs.dev/) | JWT session management |
| **AI/ML** | [MediaPipe](https://developers.google.com/mediapipe) | Face detection |
| **Hosting** | [Vercel](https://vercel.com/) | Edge deployment platform |

---

## Key Features

### Face Detection
MediaPipe face detection in the browser:
- Client-side WebAssembly execution
- No server uploads (privacy-focused)
- Results cached in database

**Learn more**: [Face Detection Guide](Face-Detection)

### Performance Optimizations
Techniques used:
- Server Components reduce client-side JavaScript
- Cursor-based pagination for consistent query performance
- Dynamic imports reduce initial bundle
- Adjacent images prefetched

**Learn more**: [Performance Optimizations](Performance-Optimizations)

### 3D Particle System
Three.js particle animation:
- Particle count adapts to device (20-80 particles)
- Pauses when page hidden (battery saving)
- Targets 60 FPS

**Learn more**: [3D Particle System](3D-Particles)

### Security
Security implementation:
- NextAuth v5 for sessions
- Bcrypt password hashing
- Parameterized database queries
- User-isolated data access

**Learn more**: [Security Implementation](Security)

---

## Common Tasks

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone https://github.com/YOUR_USERNAME/eternal-flames.git
cd eternal-flames

# 2. Install dependencies
pnpm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your database and storage credentials

# 4. Initialize database
psql $DATABASE_URL -f lib/schema.sql

# 5. Create a user
pnpm tsx scripts/create-user.ts

# 6. Start development server
pnpm dev
```

### Adding a New Memory

```typescript
// Example: Create memory via API
const response = await fetch("/api/memories", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    title: "Beach Sunset",
    date: "July 20, 2025",
    caption: "Golden hour by the ocean",
    description: "We watched the sun dip below the horizon...",
    imageUrl: "https://blob.vercel-storage.com/sunset.jpg",
  }),
});

const memory = await response.json();
```

**Learn more**: [API Documentation](API-Documentation)

### Deploying to Production

```bash
# 1. Push to GitHub
git push origin main

# 2. Vercel automatically deploys from main branch
# 3. Set environment variables in Vercel dashboard
# 4. Run database migrations if needed
```

**Learn more**: [Deployment Guide](Deployment)

---

## Navigation

### Using This Wiki

- **Sidebar**: Browse pages by category
- **Search**: Use GitHub wiki search
- **Links**: Pages are cross-referenced

### Reading Order

**For Developers**:
1. [Architecture Overview](Architecture) - System design
2. [Database Schema](Database-Schema) - Data models
3. [API Documentation](API-Documentation) - API endpoints
4. [Performance Optimizations](Performance-Optimizations) - Optimization techniques

**For Deployment**: 
1. [Deployment Guide](Deployment) - Deployment steps
2. [Security Implementation](Security) - Security configuration
3. [Database Schema](Database-Schema) - Database setup

---

## Contributing

Contributions are welcome:

1. **Read the guides**:
   - [Architecture Overview](Architecture) - Codebase structure
   - [Performance Optimizations](Performance-Optimizations) - Best practices

2. **Fork and clone**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/eternal-flames.git
   ```

3. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature
   ```

4. **Make your changes**:
   - Follow TypeScript strict mode
   - Use Server Components by default

5. **Submit a Pull Request**:
   - Describe your changes
   - Link related issues
   - Ensure linting passes

---

## Project Information

### Code Quality
- **TypeScript Coverage**: 100% (strict mode enabled)
- **ESLint**: Zero warnings with flat config
- **Build System**: Next.js with Turbopack
- **Bundle Optimization**: Code splitting and lazy loading

### Performance Goals
- **Lighthouse**: Targeting high performance scores
- **Interactivity**: Fast time-to-interactive on mobile
- **Paint Metrics**: Minimized First Contentful Paint
- **Layout Stability**: Zero cumulative layout shift

*Use Chrome DevTools Lighthouse to measure actual performance metrics.*

### Security
- **Dependencies**: Regular vulnerability scanning
- **HTTPS**: SSL/TLS encryption enforced
- **Security Headers**: Content Security Policy and other protections

---

## 🔍 Finding What You Need

### By Topic

**Authentication & Security**:
- [Security Implementation](Security)
- [API Documentation](API-Documentation#authentication)
- [Database Schema](Database-Schema#users)

**Performance**:
- [Performance Optimizations](Performance-Optimizations)
- [Architecture Overview](Architecture#performance-architecture)
- [3D Particle System](3D-Particles#performance)

**Database**:
- [Database Schema](Database-Schema)
- [API Documentation](API-Documentation)
- [Architecture Overview](Architecture#data-flow-architecture)

**Deployment**:
- [Deployment Guide](Deployment)
- [Architecture Overview](Architecture#deployment-architecture)

### By Role

**Backend Developer**:
- [API Documentation](API-Documentation)
- [Database Schema](Database-Schema)
- [Security Implementation](Security)

**Frontend Developer**:
- [Architecture Overview](Architecture#component-hierarchy)
- [3D Particle System](3D-Particles)
- [Face Detection Guide](Face-Detection)

**Full-Stack Developer**:
- [Architecture Overview](Architecture)
- [Performance Optimizations](Performance-Optimizations)
- [Deployment Guide](Deployment)

---

## 💡 Tips & Tricks

### Quick Commands

```bash
# Development
pnpm dev           # Start dev server
pnpm build         # Production build
pnpm lint          # Run ESLint
pnpm type-check    # TypeScript check

# Database
psql $DATABASE_URL                    # Connect to DB
psql $DATABASE_URL -f lib/schema.sql  # Run schema

# Deployment
git push origin main  # Auto-deploy to Vercel
```

### Environment Variables

```env
# Required
DATABASE_URL          # Neon PostgreSQL
AUTH_SECRET          # 32-byte random string
BLOB_READ_WRITE_TOKEN  # Vercel Blob

# Optional
NEXTAUTH_URL         # Override base URL
NODE_ENV            # production/development
```

### Common Pitfalls

❌ **Avoid**: Using Client Components everywhere  
✅ **Do**: Default to Server Components, opt-in to client

❌ **Avoid**: Fetching data in useEffect  
✅ **Do**: Fetch in Server Components or API routes

❌ **Avoid**: Manual query construction  
✅ **Do**: Use parameterized queries (SQL injection prevention)

---

## 📞 Support & Resources

### Getting Help

- **GitHub Issues**: [Report bugs](../../issues)
- **Discussions**: [Ask questions](../../discussions)
- **Email**: Contact maintainers via GitHub profile

### External Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Neon Documentation](https://neon.tech/docs)
- [MediaPipe Guides](https://developers.google.com/mediapipe)

---

## 🗺️ Roadmap

### Completed ✅
- Server-first architecture with React Server Components
- AI-powered face detection
- Cursor-based pagination
- 3D particle system with adaptive performance
- Production deployment on Vercel

### In Progress 🚧
- Comprehensive wiki documentation
- Performance monitoring dashboard
- Automated testing suite

### Planned 🔮
- Multi-user shared timelines
- Export/import data (JSON)
- Public sharing links
- Full-text search
- Mobile app (React Native)

---

## 📝 License

This is a personal portfolio project. All rights reserved.

For commercial use or licensing inquiries, please [open an issue](../../issues).

---

**Last Updated**: February 13, 2026  
**Version**: 1.0.0  
**Maintainer**: [Your Name](https://github.com/lahiruC22)
