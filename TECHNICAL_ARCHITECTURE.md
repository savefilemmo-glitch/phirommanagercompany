# Phirom Manager - Technical Architecture Document

## Project Overview

Enterprise-level bilingual (Khmer/English) online learning platform built with PHP/MySQL, featuring advanced user management, course delivery, analytics, and mobile API support.

## System Architecture

### Technology Stack

- **Backend**: PHP 8.1+ with custom MVC framework
- **Database**: MySQL 8.0+ with InnoDB engine
- **Frontend**: HTML5, CSS3, JavaScript (ES6+), Bootstrap 5
- **Server**: Apache (XAMPP compatible)
- **Additional**: PHPMailer, Chart.js, PDF generation libraries

### Database Schema Design

```mermaid
erDiagram
    USERS ||--o{ USER_COURSES : enrolls
    USERS ||--o{ USER_PROGRESS : tracks
    USERS ||--o{ QUIZ_ATTEMPTS : attempts
    COURSES ||--o{ USER_COURSES : contains
    COURSES ||--o{ COURSE_MODULES : has
    COURSE_MODULES ||--o{ MODULE_CONTENT : contains
    COURSES ||--o{ QUIZZES : includes
    QUIZZES ||--o{ QUIZ_QUESTIONS : has
    QUIZ_QUESTIONS ||--o{ QUIZ_ATTEMPTS : answered

    USERS {
        int user_id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        string phone
        enum role
        string preferred_language
        datetime created_at
        datetime last_login
        boolean is_active
    }

    COURSES {
        int course_id PK
        string title_en
        string title_kh
        text description_en
        text description_kh
        decimal price
        string thumbnail
        enum difficulty_level
        boolean is_published
        datetime created_at
    }

    USER_COURSES {
        int enrollment_id PK
        int user_id FK
        int course_id FK
        datetime enrolled_at
        decimal progress_percentage
        enum status
        datetime completed_at
    }
```

### Directory Structure

```
phirommanagercompany/
├── config/
│   ├── database.php
│   ├── app.php
│   └── languages.php
├── core/
│   ├── Database.php
│   ├── Router.php
│   ├── Controller.php
│   ├── Model.php
│   └── Language.php
├── controllers/
│   ├── HomeController.php
│   ├── AuthController.php
│   ├── CourseController.php
│   ├── DashboardController.php
│   └── AdminController.php
├── models/
│   ├── User.php
│   ├── Course.php
│   ├── Enrollment.php
│   └── Analytics.php
├── views/
│   ├── layouts/
│   ├── pages/
│   ├── components/
│   └── admin/
├── public/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   ├── uploads/
│   └── index.php
├── languages/
│   ├── en.php
│   └── kh.php
├── api/
│   ├── v1/
│   │   ├── auth.php
│   │   ├── courses.php
│   │   └── users.php
└── admin/
    ├── dashboard.php
    ├── courses.php
    ├── users.php
    └── analytics.php
```

## Key Features Implementation

### 1. Bilingual System

- Session-based language preference storage
- Dynamic content switching without page reload
- Separate language files for system text
- Database fields for both languages (title_en, title_kh)
- URL structure: `/en/courses` and `/kh/courses`

### 2. User Authentication & Authorization

- Role-based access control (Student, Instructor, Admin, Super Admin)
- JWT tokens for API authentication
- Password hashing with PHP password_hash()
- Email verification system
- Two-factor authentication option

### 3. Course Management

- Multimedia content support (video, audio, PDF, images)
- Module-based course structure
- Progress tracking with completion percentages
- Certificate generation upon completion
- Course prerequisites and dependencies

### 4. Assessment System

- Multiple question types (MCQ, True/False, Essay)
- Timed quizzes with auto-submission
- Instant feedback and explanations
- Grade calculation and reporting
- Retake policies and attempt limits

### 5. Analytics Dashboard

- User engagement metrics
- Course completion rates
- Revenue tracking
- Geographic user distribution
- Learning path analysis

### 6. API Integration

- RESTful API endpoints
- Mobile app authentication
- Course content delivery
- Progress synchronization
- Push notification support

## Security Measures

### Data Protection

- Input validation and sanitization
- SQL injection prevention (prepared statements)
- XSS protection with htmlspecialchars()
- CSRF token implementation
- File upload security

### User Privacy

- GDPR compliance features
- Data encryption for sensitive information
- Secure session management
- Password policy enforcement
- Account lockout after failed attempts

## Performance Optimization

### Database

- Proper indexing strategy
- Query optimization
- Connection pooling
- Caching frequently accessed data

### Frontend

- Minified CSS/JS files
- Image optimization
- Lazy loading for course content
- CDN integration for static assets

## Deployment Configuration

### XAMPP Setup

- Virtual host configuration
- PHP extensions required
- MySQL database setup
- Email server configuration

### Production Considerations

- SSL certificate implementation
- Database backup automation
- Error logging and monitoring
- Load balancing preparation

## Mobile API Specifications

### Authentication Endpoints

- POST `/api/v1/auth/login`
- POST `/api/v1/auth/register`
- POST `/api/v1/auth/refresh`
- POST `/api/v1/auth/logout`

### Course Endpoints

- GET `/api/v1/courses`
- GET `/api/v1/courses/{id}`
- POST `/api/v1/courses/{id}/enroll`
- GET `/api/v1/courses/{id}/progress`

### User Endpoints

- GET `/api/v1/user/profile`
- PUT `/api/v1/user/profile`
- GET `/api/v1/user/courses`
- GET `/api/v1/user/certificates`

## Internationalization (i18n) Strategy

### Content Management

- Side-by-side editing interface in admin panel
- Translation status tracking
- Fallback to English if Khmer translation missing
- RTL support consideration for future languages

### SEO Optimization

- Separate meta tags for each language
- Hreflang implementation
- Language-specific sitemaps
- Structured data markup in both languages

This architecture provides a solid foundation for building a scalable, secure, and feature-rich bilingual learning platform that can grow with your business needs.
