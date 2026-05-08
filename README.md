# GSD - Get Stuff Done

A professional task management application built for the FirstStep Team. Manage tasks, collaborate with your team, and track progress with our beautiful Kanban board.

![GSD Screenshot](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38bdf8?style=for-the-badge&logo=tailwind-css)

## 🚀 Features

### ✅ Complete Frontend
- **Dashboard** - Overview with stats, my tasks, and recent activity
- **Kanban Board** - Drag-drop task management with 4 columns (To Do, In Progress, Review, Done)
- **Team Directory** - Team members with load balancing and top contributors
- **Activity Timeline** - Complete activity feed with comments and system logs
- **Settings** - User management, project config, automation, and security
- **Authentication** - Login and signup pages with social auth UI

### 🎨 Design
- **FirstStep Brand Colors** - Custom color palette matching brand guidelines
- **Responsive Layout** - Works on desktop and tablet
- **Professional UI** - Built with Radix UI primitives
- **Inter Font** - Clean, modern typography

### 🏗️ Technical Stack
- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Database:** SQLite (Prisma ORM)
- **State Management:** Zustand (ready for integration)
- **UI Components:** Radix UI
- **Authentication:** NextAuth.js (setup ready)
- **Icons:** Lucide React

## 📋 Prerequisites

- Node.js 18+ and npm
- Git

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd gsd
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   
   Create a `.env.local` file with:
   ```
   DATABASE_URL="file:./prisma/dev.db"
   NEXTAUTH_URL="http://localhost:3000"
   NEXTAUTH_SECRET="supersecretkey123456789"
   ```

4. **Initialize database**
   ```bash
   npx prisma generate
   npx prisma migrate dev
   npx tsx prisma/seed.ts
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

6. **Open in browser**
   ```
   http://localhost:3000
   ```

## 👥 Test Credentials

The database is pre-seeded with test accounts:

- **Admin Account**
  - Email: `admin@gsd.com`
  - Password: `password123`

- **Member Account**
  - Email: `member@gsd.com`
  - Password: `password123`

## 📁 Project Structure

```
gsd/
├── app/                      # Next.js App Router
│   ├── (app)/               # Protected app routes
│   │   ├── dashboard/       # Dashboard page
│   │   ├── board/           # Kanban board
│   │   ├── team/            # Team directory
│   │   ├── activity/        # Activity feed
│   │   └── settings/        # Settings panel
│   ├── (auth)/              # Auth pages
│   │   ├── login/           # Login page
│   │   └── signup/          # Signup page
│   └── api/                 # API routes (ready for implementation)
├── components/
│   ├── ui/                  # Reusable UI components
│   ├── layout/              # Layout components (Sidebar, Header)
│   ├── board/               # Kanban board components
│   ├── task/                # Task components
│   ├── team/                # Team components
│   └── settings/            # Settings components
├── lib/                     # Utility functions
├── store/                   # Zustand stores
├── prisma/                  # Database schema and migrations
└── public/                  # Static assets
```

## 🎨 Design System

### FirstStep Brand Colors

```css
Primary (Deep Blue):     #0039A6
Secondary (Blue):        #007BFF
Heading (Navy):          #1B2559
Background (Grey):       #F4F7FE
Border (Grey):           #E2E8F0
Text:                    #4A5568
Muted Text:              #A3AED0
Success (Green):         #05CD99
Warning (Amber):         #FFB547
Error (Red):             #EE5D50
```

### Typography
- **Font Family:** Inter
- **Headings:** Navy (#1B2559), Semi-bold
- **Body:** Grey (#4A5568)

## 📱 Available Pages

| Route | Description |
|-------|-------------|
| `/` | Homepage with branding |
| `/login` | Sign in page |
| `/signup` | User registration |
| `/dashboard` | Overview with stats |
| `/board` | Kanban board |
| `/team` | Team directory |
| `/activity` | Activity timeline |
| `/settings` | Settings panel |

## 🗃️ Database Schema

Includes these models:
- **User** - Authentication and roles
- **Task** - Tasks with status, priority, position
- **Project** - Task categorization
- **Comment** - Task comments
- **Attachment** - File attachments
- **ActivityLog** - Audit trail
- **AutomationRule** - Email triggers

## 📊 Current Status

### ✅ Completed
- Complete frontend UI for all pages
- FirstStep brand colors applied
- Database schema and migrations
- Seed data with test accounts
- UI component library
- Navigation structure

### ⏳ Ready for Implementation
- API route implementations
- NextAuth integration
- Drag-drop functionality
- Task CRUD operations
- Real-time updates
- File uploads
- Email notifications

## 🧪 Scripts

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build for production

# Database
npx prisma studio        # Database GUI
npx prisma migrate dev   # Create migration
npx tsx prisma/seed.ts   # Seed database
```

## 📚 Documentation

- [Navigation Guide](./NAVIGATION.md) - Complete page guide
- [Implementation Plan](./.claude/plans/) - Development plan

## 🤝 Contributing

Private project for FirstStep Team.

## 📝 License

Copyright © 2026 FirstStep Team. All rights reserved.

---

**Built with ❤️ for the FirstStep Team**
