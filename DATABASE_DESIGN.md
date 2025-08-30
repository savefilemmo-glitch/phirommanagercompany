# Phirom Manager - Database Design Document

## Overview

This document outlines the complete database schema for the Phirom Manager bilingual learning platform, designed to support enterprise-level features including user management, course delivery, analytics, and mobile API integration.

## Database Configuration

- **Engine**: MySQL 8.0+
- **Storage Engine**: InnoDB
- **Character Set**: utf8mb4 (supports Khmer Unicode)
- **Collation**: utf8mb4_unicode_ci

## Core Tables

### 1. Users Table

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    role ENUM('student', 'instructor', 'admin', 'super_admin') DEFAULT 'student',
    preferred_language ENUM('en', 'kh') DEFAULT 'en',
    profile_image VARCHAR(255),
    date_of_birth DATE,
    gender ENUM('male', 'female', 'other'),
    country VARCHAR(100),
    city VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    email_verified BOOLEAN DEFAULT FALSE,
    email_verification_token VARCHAR(255),
    password_reset_token VARCHAR(255),
    password_reset_expires DATETIME,
    two_factor_enabled BOOLEAN DEFAULT FALSE,
    two_factor_secret VARCHAR(255),
    last_login DATETIME,
    login_attempts INT DEFAULT 0,
    locked_until DATETIME NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_email (email),
    INDEX idx_role (role),
    INDEX idx_active (is_active),
    INDEX idx_created (created_at)
);
```

### 2. Categories Table

```sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    name_en VARCHAR(255) NOT NULL,
    name_kh VARCHAR(255) NOT NULL,
    description_en TEXT,
    description_kh TEXT,
    slug VARCHAR(255) UNIQUE NOT NULL,
    parent_id INT NULL,
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (parent_id) REFERENCES categories(category_id) ON DELETE SET NULL,
    INDEX idx_parent (parent_id),
    INDEX idx_active (is_active),
    INDEX idx_sort (sort_order)
);
```

### 3. Courses Table

```sql
CREATE TABLE courses (
    course_id INT PRIMARY KEY AUTO_INCREMENT,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    description_en TEXT NOT NULL,
    description_kh TEXT NOT NULL,
    short_description_en TEXT,
    short_description_kh TEXT,
    slug VARCHAR(255) UNIQUE NOT NULL,
    category_id INT NOT NULL,
    instructor_id INT NOT NULL,
    thumbnail VARCHAR(255),
    trailer_video VARCHAR(255),
    price DECIMAL(10,2) DEFAULT 0.00,
    discount_price DECIMAL(10,2) NULL,
    difficulty_level ENUM('beginner', 'intermediate', 'advanced') DEFAULT 'beginner',
    duration_hours INT DEFAULT 0,
    total_modules INT DEFAULT 0,
    total_lessons INT DEFAULT 0,
    language ENUM('en', 'kh', 'both') DEFAULT 'both',
    prerequisites_en TEXT,
    prerequisites_kh TEXT,
    learning_outcomes_en JSON,
    learning_outcomes_kh JSON,
    is_published BOOLEAN DEFAULT FALSE,
    is_featured BOOLEAN DEFAULT FALSE,
    enrollment_limit INT NULL,
    start_date DATE NULL,
    end_date DATE NULL,
    certificate_template VARCHAR(255),
    meta_title_en VARCHAR(255),
    meta_title_kh VARCHAR(255),
    meta_description_en TEXT,
    meta_description_kh TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (category_id) REFERENCES categories(category_id),
    FOREIGN KEY (instructor_id) REFERENCES users(user_id),
    INDEX idx_category (category_id),
    INDEX idx_instructor (instructor_id),
    INDEX idx_published (is_published),
    INDEX idx_featured (is_featured),
    INDEX idx_price (price),
    INDEX idx_created (created_at)
);
```

### 4. Course Modules Table

```sql
CREATE TABLE course_modules (
    module_id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    description_en TEXT,
    description_kh TEXT,
    sort_order INT DEFAULT 0,
    is_published BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (course_id) REFERENCES courses(course_id) ON DELETE CASCADE,
    INDEX idx_course (course_id),
    INDEX idx_sort (sort_order),
    INDEX idx_published (is_published)
);
```

### 5. Lessons Table

```sql
CREATE TABLE lessons (
    lesson_id INT PRIMARY KEY AUTO_INCREMENT,
    module_id INT NOT NULL,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    content_en LONGTEXT,
    content_kh LONGTEXT,
    content_type ENUM('video', 'text', 'audio', 'pdf', 'quiz', 'assignment') DEFAULT 'text',
    video_url VARCHAR(500),
    video_duration INT DEFAULT 0,
    audio_url VARCHAR(500),
    pdf_url VARCHAR(500),
    attachments JSON,
    sort_order INT DEFAULT 0,
    is_preview BOOLEAN DEFAULT FALSE,
    is_published BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (module_id) REFERENCES course_modules(module_id) ON DELETE CASCADE,
    INDEX idx_module (module_id),
    INDEX idx_sort (sort_order),
    INDEX idx_type (content_type),
    INDEX idx_published (is_published)
);
```

### 6. User Enrollments Table

```sql
CREATE TABLE user_enrollments (
    enrollment_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completion_date DATETIME NULL,
    progress_percentage DECIMAL(5,2) DEFAULT 0.00,
    status ENUM('active', 'completed', 'suspended', 'refunded') DEFAULT 'active',
    payment_status ENUM('pending', 'paid', 'failed', 'refunded') DEFAULT 'pending',
    payment_amount DECIMAL(10,2) DEFAULT 0.00,
    payment_method VARCHAR(50),
    transaction_id VARCHAR(255),
    certificate_issued BOOLEAN DEFAULT FALSE,
    certificate_url VARCHAR(255),
    last_accessed DATETIME,
    total_time_spent INT DEFAULT 0,

    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES courses(course_id) ON DELETE CASCADE,
    UNIQUE KEY unique_enrollment (user_id, course_id),
    INDEX idx_user (user_id),
    INDEX idx_course (course_id),
    INDEX idx_status (status),
    INDEX idx_completion (completion_date)
);
```

### 7. User Progress Table

```sql
CREATE TABLE user_progress (
    progress_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    lesson_id INT NOT NULL,
    status ENUM('not_started', 'in_progress', 'completed') DEFAULT 'not_started',
    completion_percentage DECIMAL(5,2) DEFAULT 0.00,
    time_spent INT DEFAULT 0,
    last_position INT DEFAULT 0,
    completed_at DATETIME NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (lesson_id) REFERENCES lessons(lesson_id) ON DELETE CASCADE,
    UNIQUE KEY unique_progress (user_id, lesson_id),
    INDEX idx_user (user_id),
    INDEX idx_lesson (lesson_id),
    INDEX idx_status (status)
);
```

### 8. Quizzes Table

```sql
CREATE TABLE quizzes (
    quiz_id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    lesson_id INT NULL,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    description_en TEXT,
    description_kh TEXT,
    instructions_en TEXT,
    instructions_kh TEXT,
    time_limit INT DEFAULT 0,
    max_attempts INT DEFAULT 1,
    passing_score DECIMAL(5,2) DEFAULT 70.00,
    randomize_questions BOOLEAN DEFAULT FALSE,
    show_results BOOLEAN DEFAULT TRUE,
    is_published BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (course_id) REFERENCES courses(course_id) ON DELETE CASCADE,
    FOREIGN KEY (lesson_id) REFERENCES lessons(lesson_id) ON DELETE CASCADE,
    INDEX idx_course (course_id),
    INDEX idx_lesson (lesson_id),
    INDEX idx_published (is_published)
);
```

### 9. Quiz Questions Table

```sql
CREATE TABLE quiz_questions (
    question_id INT PRIMARY KEY AUTO_INCREMENT,
    quiz_id INT NOT NULL,
    question_text_en TEXT NOT NULL,
    question_text_kh TEXT NOT NULL,
    question_type ENUM('multiple_choice', 'true_false', 'essay', 'fill_blank') DEFAULT 'multiple_choice',
    options_en JSON,
    options_kh JSON,
    correct_answer JSON,
    explanation_en TEXT,
    explanation_kh TEXT,
    points DECIMAL(5,2) DEFAULT 1.00,
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,

    FOREIGN KEY (quiz_id) REFERENCES quizzes(quiz_id) ON DELETE CASCADE,
    INDEX idx_quiz (quiz_id),
    INDEX idx_sort (sort_order),
    INDEX idx_active (is_active)
);
```

### 10. Quiz Attempts Table

```sql
CREATE TABLE quiz_attempts (
    attempt_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    quiz_id INT NOT NULL,
    attempt_number INT DEFAULT 1,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at DATETIME NULL,
    score DECIMAL(5,2) DEFAULT 0.00,
    total_points DECIMAL(5,2) DEFAULT 0.00,
    passed BOOLEAN DEFAULT FALSE,
    answers JSON,
    time_taken INT DEFAULT 0,

    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (quiz_id) REFERENCES quizzes(quiz_id) ON DELETE CASCADE,
    INDEX idx_user (user_id),
    INDEX idx_quiz (quiz_id),
    INDEX idx_score (score)
);
```

## Content Management Tables

### 11. Pages Table

```sql
CREATE TABLE pages (
    page_id INT PRIMARY KEY AUTO_INCREMENT,
    slug VARCHAR(255) UNIQUE NOT NULL,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    content_en LONGTEXT,
    content_kh LONGTEXT,
    meta_title_en VARCHAR(255),
    meta_title_kh VARCHAR(255),
    meta_description_en TEXT,
    meta_description_kh TEXT,
    is_published BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_slug (slug),
    INDEX idx_published (is_published)
);
```

### 12. Blog Posts Table

```sql
CREATE TABLE blog_posts (
    post_id INT PRIMARY KEY AUTO_INCREMENT,
    author_id INT NOT NULL,
    title_en VARCHAR(255) NOT NULL,
    title_kh VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    excerpt_en TEXT,
    excerpt_kh TEXT,
    content_en LONGTEXT,
    content_kh LONGTEXT,
    featured_image VARCHAR(255),
    category_id INT,
    tags JSON,
    is_published BOOLEAN DEFAULT FALSE,
    published_at DATETIME NULL,
    meta_title_en VARCHAR(255),
    meta_title_kh VARCHAR(255),
    meta_description_en TEXT,
    meta_description_kh TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (author_id) REFERENCES users(user_id),
    FOREIGN KEY (category_id) REFERENCES categories(category_id),
    INDEX idx_author (author_id),
    INDEX idx_category (category_id),
    INDEX idx_published (is_published),
    INDEX idx_published_date (published_at)
);
```

## System Tables

### 13. Settings Table

```sql
CREATE TABLE settings (
    setting_id INT PRIMARY KEY AUTO_INCREMENT,
    setting_key VARCHAR(255) UNIQUE NOT NULL,
    setting_value_en TEXT,
    setting_value_kh TEXT,
    setting_type ENUM('text', 'number', 'boolean', 'json') DEFAULT 'text',
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_key (setting_key),
    INDEX idx_public (is_public)
);
```

### 14. Email Templates Table

```sql
CREATE TABLE email_templates (
    template_id INT PRIMARY KEY AUTO_INCREMENT,
    template_key VARCHAR(255) UNIQUE NOT NULL,
    subject_en VARCHAR(255) NOT NULL,
    subject_kh VARCHAR(255) NOT NULL,
    body_en LONGTEXT NOT NULL,
    body_kh LONGTEXT NOT NULL,
    variables JSON,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_key (template_key),
    INDEX idx_active (is_active)
);
```

### 15. Activity Logs Table

```sql
CREATE TABLE activity_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NULL,
    action VARCHAR(255) NOT NULL,
    entity_type VARCHAR(100),
    entity_id INT,
    details JSON,
    ip_address VARCHAR(45),
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE SET NULL,
    INDEX idx_user (user_id),
    INDEX idx_action (action),
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_created (created_at)
);
```

## Analytics Tables

### 16. User Sessions Table

```sql
CREATE TABLE user_sessions (
    session_id VARCHAR(255) PRIMARY KEY,
    user_id INT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,

    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user (user_id),
    INDEX idx_active (is_active),
    INDEX idx_last_activity (last_activity)
);
```

### 17. Course Analytics Table

```sql
CREATE TABLE course_analytics (
    analytics_id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    date DATE NOT NULL,
    views INT DEFAULT 0,
    enrollments INT DEFAULT 0,
    completions INT DEFAULT 0,
    revenue DECIMAL(10,2) DEFAULT 0.00,
    avg_rating DECIMAL(3,2) DEFAULT 0.00,

    FOREIGN KEY (course_id) REFERENCES courses(course_id) ON DELETE CASCADE,
    UNIQUE KEY unique_course_date (course_id, date),
    INDEX idx_course (course_id),
    INDEX idx_date (date)
);
```

## Initial Data Setup

### Default Categories

```sql
INSERT INTO categories (name_en, name_kh, slug, sort_order) VALUES
('Digital Marketing', 'ទីផ្សារឌីជីថល', 'digital-marketing', 1),
('Business Skills', 'ជំនាញអាជីវកម្ម', 'business-skills', 2),
('Technology', 'បច្ចេកវិទ្យា', 'technology', 3),
('Personal Development', 'ការអភិវឌ្ឍន៍ផ្ទាល់ខ្លួន', 'personal-development', 4);
```

### Default Settings

```sql
INSERT INTO settings (setting_key, setting_value_en, setting_value_kh, setting_type, is_public) VALUES
('site_name', 'Phirom Manager', 'ភីរ៉ុម ម៉ាណាជឺរ', 'text', TRUE),
('site_description', 'Professional Online Learning Platform', 'វេទិកាសិក្សាអនឡាញប្រកបដោយវិជ្ជាជីវៈ', 'text', TRUE),
('default_language', 'en', 'en', 'text', TRUE),
('course_enrollment_limit', '1000', '1000', 'number', FALSE),
('email_verification_required', 'true', 'true', 'boolean', FALSE);
```

### Default Email Templates

```sql
INSERT INTO email_templates (template_key, subject_en, subject_kh, body_en, body_kh) VALUES
('welcome', 'Welcome to Phirom Manager', 'សូមស្វាគមន៍មកកាន់ភីរ៉ុម ម៉ាណាជឺរ',
'Welcome {{name}}! Thank you for joining our learning platform.',
'សូមស្វាគមន៍ {{name}}! សូមអរគុណសម្រាប់ការចូលរួមជាមួយវេទិកាសិក្សារបស់យើង។'),
('course_enrollment', 'Course Enrollment Confirmation', 'ការបញ្ជាក់ការចុះឈ្មោះវគ្គសិក្សា',
'You have successfully enrolled in {{course_name}}.',
'អ្នកបានចុះឈ្មោះចូលរៀនវគ្គសិក្សា {{course_name}} ដោយជោគជ័យ។');
```

## Database Indexes and Performance

### Composite Indexes

```sql
-- User enrollments by status and date
CREATE INDEX idx_enrollment_status_date ON user_enrollments(status, enrollment_date);

-- Course search optimization
CREATE INDEX idx_course_search ON courses(is_published, category_id, price);

-- Progress tracking optimization
CREATE INDEX idx_progress_tracking ON user_progress(user_id, status, updated_at);

-- Analytics queries
CREATE INDEX idx_analytics_date_range ON course_analytics(date, course_id);
```

### Full-Text Search Indexes

```sql
-- Course search in both languages
ALTER TABLE courses ADD FULLTEXT(title_en, description_en, title_kh, description_kh);

-- Blog post search
ALTER TABLE blog_posts ADD FULLTEXT(title_en, content_en, title_kh, content_kh);
```

This comprehensive database schema supports all enterprise features including bilingual content management, user analytics, course delivery, assessment systems, and mobile API integration while maintaining optimal performance and data integrity.
