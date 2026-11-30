# Istiqlal Youth Academy Platform

Istiqlal Youth Academy is a full-stack community platform for managing academy members, events, committees, media, quizzes, polls, forms, messaging, and administrative workflows in one system.

The frontend in this folder is the public and authenticated web app. It connects to the backend API in the sibling backend workspace and presents the main academy experience for members, staff, and administrators.

## Overview

This project is built to support the daily operations of a youth academy community. It combines public-facing pages such as home, about, blog, events, gallery, podcasts, and contact pages with authenticated dashboards for users, staff, and admins.

The backend provides the API, database, file handling, notifications, and content management layer. The frontend consumes those APIs to render the academy portal, dashboards, forms, and moderation tools.

## Key Features

### Public Website
- Academy landing pages with editable home content
- About, contact, privacy policy, and terms pages
- Blog and article publishing
- Events listing, event details, past events, and organizer views
- Gallery pages, including specialized event galleries
- Podcast browsing and management views
- Women’s Day dedicated pages and galleries
- Committee and member presentation pages

### Authentication and Accounts
- Register, login, forgot password, and reset password flows
- JWT-based authentication with refresh tokens
- Role-based access for users, staff, and admins
- User and staff profile pages
- Public profile support with bio, skills, study details, and social links
- Password reset token handling

### Events and Registration
- Create and manage events from staff and admin dashboards
- Event registration and approval workflows
- QR-based check-in and registration validation
- Capacity tracking and eligibility rules
- Sub-events and event collaborator management
- Custom badge generation for attendees
- Registration export and review tooling

### Forms, Polls, and Quizzes
- Dynamic form builder for applications, surveys, and feedback
- Form submission and response management
- Poll creation, voting, and results views
- Quiz creation, quiz play, and leaderboard pages
- Admin moderation for forms, polls, and quizzes

### Messaging and Collaboration
- Internal messaging and send-message workflows
- Collaboration flows for events and staff coordination
- Notifications center for in-app updates
- FCM-based push notification support

### Admin and Staff Tools
- Admin dashboard and analytics views
- User management and role updates
- Committee management
- Contact message moderation
- Home page content editing
- Podcast, event, form, poll, and quiz management
- Settings page for application configuration

## Technology Stack

### Frontend
- React 18
- TypeScript
- Vite
- React Router DOM
- TanStack React Query
- Tailwind CSS
- shadcn/ui and Radix UI primitives
- Framer Motion
- React Hook Form
- Zod validation
- Axios
- Recharts
- Sonner notifications
- Firebase client SDK
- Cairo and Inter fonts

### Backend
- Node.js
- Express
- TypeScript
- Prisma ORM
- MySQL
- JWT authentication
- bcryptjs password hashing
- Multer file uploads
- Cloudinary storage support
- Nodemailer for email workflows
- QR code generation and scanning helpers
- PDFKit for badge or document generation
- XLSX export utilities
- Firebase Admin SDK for push notifications

### Security and Infrastructure
- Helmet security headers
- CORS configuration
- Rate limiting
- Input validation with express-validator
- Centralized error handling
- Role-based authorization middleware

## Data Model Highlights

The database schema supports the main academy workflows:

- Users, profiles, committees, and staff roles
- Events, sub-events, collaborators, and registrations
- Forms and form responses
- Polls and votes
- Notifications and refresh tokens
- Quizzes, quiz attempts, and quiz answers
- Posts, comments, and post likes
- Blog, contact, gallery, podcast, and settings-related content through the API layer

## Frontend Pages

The application includes dedicated pages for:

- Home and index pages
- About and contact pages
- Login, register, forgot password, and reset password pages
- Dashboard variants for users, staff, and admins
- Events, past events, event details, organizer events, and collaborations
- Members, profile, and staff profile pages
- Forms, polls, quizzes, quiz play, and leaderboard pages
- Notifications and messaging pages
- Blog, gallery, podcasts, and media pages
- Eid and Women’s Day special pages
- Admin management pages for users, settings, committees, content, and moderation

## Backend Modules

The backend workspace exposes route groups for:

- Authentication
- Admin operations
- Blog content
- Chat and messaging
- Collaboration
- Committees
- Contact messages
- Eid content
- Events
- Firebase Cloud Messaging
- Forms
- Gallery content
- Home page content
- Notifications
- Podcasts
- Polls
- Quizzes
- Settings
- User profiles
- Women’s Day content

## Local Development

### Prerequisites
- Node.js 18+
- MySQL 8+
- npm

### Backend Setup

```bash
cd backend
npm install
```

Create a backend/.env file similar to this:

```env
DATABASE_URL="mysql://root:password@localhost:3306/iya"
JWT_SECRET=replace-with-a-long-random-secret
JWT_REFRESH_SECRET=replace-with-a-different-long-random-secret
PORT=5000
CORS_ORIGIN=http://localhost:5173
NODE_ENV=development
```

Then prepare the database:

```bash
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
```

Start the API server:

```bash
npm run dev
```

### Frontend Setup

```bash
cd ../frontend
npm install
```

Create a frontend/.env file:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the web app:

```bash
npm run dev
```

## Available Scripts

### Frontend
- `npm run dev` - Start the Vite dev server
- `npm run build` - Build for production
- `npm run build:dev` - Build using development mode
- `npm run lint` - Run ESLint
- `npm run preview` - Preview the production build

### Backend
- `npm run dev` - Start the API in watch mode
- `npm run build` - Generate Prisma client and compile TypeScript
- `npm start` - Run the compiled server
- `npm run prisma:generate` - Generate the Prisma client
- `npm run prisma:migrate` - Run Prisma migrations
- `npm run prisma:studio` - Open Prisma Studio
- `npm run prisma:seed` - Seed the database

## Project Structure

```text
frontend/
├── public/               Static assets and utility pages
├── src/
│   ├── components/       Shared UI components
│   ├── context/          App-level providers
│   ├── pages/            Route pages and dashboards
│   ├── services/         API client and data services
│   ├── hooks/            Reusable hooks
│   ├── lib/              Utility helpers
│   └── i18n/             Localization resources
└── README.md

backend/
├── prisma/               Database schema, migrations, and seed data
├── src/
│   ├── controllers/      Request handlers
│   ├── routes/           API route definitions
│   ├── middleware/       Auth, validation, upload, and error handling
│   ├── services/         Business logic and integrations
│   └── server.ts         Express app entry point
└── uploads/              Local upload storage
```

## Environment Notes

- The backend expects a MySQL database and a valid Prisma schema connection string.
- File uploads can be handled locally or through Cloudinary depending on runtime configuration.
- Firebase credentials are used for push notifications and related messaging flows.
- The frontend expects the API base URL to point to the backend /api prefix.

## Default Accounts

Default seeded credentials depend on the backend seed data. If you change the seed script, update the login examples here to match the real seeded users.

## Deployment

Recommended deployment targets:

- Frontend: Vercel, Netlify, or Cloudflare Pages
- Backend: Render, Railway, or DigitalOcean App Platform
- Database: Managed MySQL on your hosting provider or a dedicated MySQL instance

## License

MIT
