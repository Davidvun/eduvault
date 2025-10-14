# E-Learning Platform

## Overview
A comprehensive e-learning platform built with Django backend and HTML + Tailwind CSS frontend. The platform supports three user roles: Admin, Tutor, and Student, with complete course management, video streaming, quizzes, attendance tracking, and payment integration.

## Tech Stack
- **Backend**: Django 5.2.7, PostgreSQL
- **Frontend**: HTML, Tailwind CSS, Vanilla JavaScript
- **Payment**: Stripe (configured but not yet implemented)
- **Authentication**: Django built-in with custom User model

## Project Structure
```
elearning/
├── accounts/          # User authentication and management
├── courses/           # Course, Unit, Video, Material models
├── quizzes/           # Quiz system with questions and leaderboard
├── payments/          # Stripe payment integration
├── settings.py        # Django settings
└── urls.py           # URL routing

templates/            # HTML templates with Tailwind CSS
├── base.html         # Base template
├── home.html         # Landing page
├── accounts/         # Login, Register templates
└── dashboards/       # Role-specific dashboards

static/               # Static files (CSS, JS)
media/                # User uploaded files
```

## User Roles

### Admin
- Full platform management
- User management (create, edit, suspend)
- Content moderation and approval
- Analytics and reporting
- Payment transaction monitoring

### Tutor
- Create and manage courses
- Upload videos and materials
- Create quizzes for videos
- View student performance
- Track engagement metrics

### Student
- Browse and purchase courses
- Watch videos with attendance tracking
- Take quizzes with instant grading
- Track progress and achievements
- View leaderboards

## Database Models

### Accounts App
- **User**: Custom user with roles (admin, tutor, student)
- **UserSession**: Single device login enforcement
- **ActivityLog**: User activity tracking

### Courses App
- **Category**: Course categories
- **Course**: Main course model with pricing
- **Unit**: Course units/modules
- **Video**: Video content with streaming
- **Material**: PDF, documents, slides
- **VideoWatch**: Watch tracking and progress
- **Attendance**: Active viewing detection
- **CourseEnrollment**: Student course enrollment

### Quizzes App
- **Question**: Quiz questions per video
- **Answer**: Multiple choice answers
- **Quiz**: Quiz configuration per video
- **QuizAttempt**: Student quiz attempts
- **StudentAnswer**: Individual answers
- **Leaderboard**: Unit-wise rankings

### Payments App
- **Purchase**: Course purchases
- **Transaction**: Payment transactions
- **PaymentMethod**: Saved payment methods

## Key Features Implemented

✅ **Authentication System**
- Role-based login (Admin, Tutor, Student)
- 3-month session duration (90 days)
- Secure registration (students and tutors only, no admin self-registration)
- Role-based access control with decorators
- Single device login enforcement via middleware
- UserSession tracking for security

✅ **Database Structure**
- Complete models for all features
- PostgreSQL database configured
- Migrations applied successfully

✅ **Admin Interface**
- Django admin configured for all models
- Custom admin panels with filters and search

✅ **Basic Templates**
- Responsive design with Tailwind CSS
- Role-based navigation
- Login/Register forms
- Dashboard placeholders

## Features In Progress

🔄 **Course Management**
- Course creation and editing
- Unit and video management
- Material upload and access control

🔄 **Video Streaming**
- Active viewing detection
- Attendance tracking
- Progress monitoring

🔄 **Quiz System**
- Auto-generated quizzes after videos
- Instant grading and feedback
- Leaderboard calculations

🔄 **Payment Integration**
- Stripe checkout
- Purchase tracking
- Transaction management

## Default Admin Credentials
- **Username**: admin
- **Password**: admin123
- **Role**: Admin

## Session Configuration
- Session expires after 90 days (3 months)
- Auto-save on every request
- Login required for protected routes

## Environment Variables
- `DATABASE_URL`: PostgreSQL connection
- `STRIPE_PUBLIC_KEY`: Stripe public key (to be set)
- `STRIPE_SECRET_KEY`: Stripe secret key (to be set)
- `STRIPE_WEBHOOK_SECRET`: Stripe webhook secret (to be set)

## Next Steps
1. Implement course browsing and filtering for students
2. Build tutor course creation interface
3. Add video upload and streaming functionality
4. Implement quiz creation and taking system
5. Integrate Stripe payment processing
6. Add attendance tracking JavaScript
7. Build leaderboard display
8. Implement email notifications

## Recent Changes (October 14, 2025)
- ✅ Set up Django project with PostgreSQL
- ✅ Created custom User model with role system
- ✅ Configured all database models
- ✅ Set up Django admin for all apps
- ✅ Created authentication views and templates
- ✅ Configured workflow for Django server
- ✅ Added Tailwind CSS for styling
- ✅ Implemented role-based access control decorators
- ✅ Added single device login middleware
- ✅ Fixed security: prevented admin self-registration
- ✅ Protected dashboard routes with role verification

## Development Server
The Django development server runs on port 5000.
Access the application at the provided Replit URL.
