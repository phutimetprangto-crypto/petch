# Athlenic - Fitness Booking Application

## Overview
Athlenic is a fitness class booking platform that allows users to sign up, browse available trainers and classes, and book sessions. The application features user authentication, trainer schedules, and booking management.

## Tech Stack
- **Backend**: Node.js with Express and TypeScript
- **Database**: PostgreSQL (Replit managed)
- **Frontend**: Static HTML with Tailwind CSS
- **Session Management**: express-session
- **Password Security**: bcryptjs

## Project Structure
```
├── server.ts           # Main Express server (port 5000)
├── db.ts               # Database schema, initialization, and queries
├── public/             # Static frontend files
│   ├── index.html      # Landing page
│   ├── login.html      # Login page
│   ├── signup.html     # Registration page
│   ├── trainers.html   # Trainer listing
│   ├── booking.html    # Booking interface
│   ├── me.html         # User profile/bookings
│   ├── success.html    # Booking confirmation
│   ├── styles.css      # Global styles
│   └── assets/         # Images and static assets
├── package.json        # Node dependencies and scripts
└── tsconfig.json       # TypeScript configuration

```

## Features

### User Management
- User registration with name, password, and phone number
- Secure password hashing with bcryptjs
- Session-based authentication
- User roles (user/admin)

### Class & Trainer Management
The application offers 5 types of fitness classes:
1. **Strength** (฿1,100) - Barbell technique and progressive overload
2. **Yoga & Flexibility** (฿1,300) - Posture alignment and breathwork
3. **Cardio Fitness** (฿1,800) - Zone-2 endurance and interval work
4. **CrossFit** (฿2,000) - Functional strength and conditioning
5. **Zumba & Dance** (฿1,500) - High-energy dance cardio

Each class has:
- Dedicated certified trainer
- Detailed syllabus and description
- Skill level requirements
- Session duration
- Group size limits
- Weekly schedule

### Booking System
- Browse available trainers and their schedules
- Book classes with specific time slots
- **Duplicate booking prevention** - Users cannot book the same class at the same time twice
- View booking history
- Cancel bookings
- Booking confirmation page
- Alert notification when attempting to book an already booked class

### Admin Features
- View all bookings across users
- Power BI integration for analytics
- Access control (admin role required)

## Database Schema

### Tables
1. **users** - User accounts with authentication
2. **classes** - Class types with pricing and details
3. **trainers** - Trainer profiles linked to classes
4. **bookings** - User bookings with timestamps
5. **links** - Power BI embed links (admin feature)

## Development

### Running Locally
The application runs on port 5000 in development:
```bash
npm run dev
```

### Building for Production
```bash
npm run build
npm start
```

## Environment Variables
- `DATABASE_URL` - PostgreSQL connection string (auto-configured by Replit)
- `PORT` - Server port (defaults to 5000)

## Recent Changes (2025-11-09)
- Configured server to run on port 5000 for Replit environment
- Fixed TypeScript configuration for proper module resolution
- Set up development workflow with hot-reload
- Configured deployment for production (autoscale)
- Installed all npm dependencies
- **Added duplicate booking prevention** - Users now receive a "You are booked" alert when attempting to book the same class at the same time twice
- Implemented `checkExistingBooking` function to validate bookings before creation

## API Endpoints

### Public Routes
- `POST /login` - User login
- `POST /signup` - User registration
- `GET /` - Redirects to login

### Protected Routes (require authentication)
- `GET /trainers.html` - Browse trainers
- `GET /booking.html` - Booking page
- `GET /me.html` - User profile
- `POST /book` - Create booking
- `POST /logout` - End session
- `GET /api/me` - Get current user info
- `GET /api/trainers` - List all trainers
- `GET /api/bookings/me` - Get user's bookings
- `DELETE /api/bookings/:id` - Cancel booking

### Admin Routes
- `GET /admin` - View all bookings and analytics
- `GET /api/bookings` - List all bookings

## Notes
- The application uses Tailwind CSS CDN for styling (should be replaced with PostCSS in production)
- Sessions are stored in memory (consider Redis for production)
- Database schema is automatically initialized on startup
- Sample data for classes and trainers is seeded automatically
