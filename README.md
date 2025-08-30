# Phirom Manager - Bilingual Learning Platform

A comprehensive enterprise-level online learning platform built with PHP and MySQL, featuring full bilingual support (English/Khmer), advanced user management, course delivery, analytics, and mobile API integration.

## 🚀 Features

### Core Features

- **Bilingual Support**: Complete English and Khmer language support with seamless switching
- **User Management**: Role-based access control (Student, Instructor, Admin, Super Admin)
- **Course Management**: Multimedia content delivery with progress tracking
- **Assessment System**: Quizzes, auto-grading, and performance analytics
- **Student Dashboard**: Personalized learning experience
- **Admin Panel**: Comprehensive management interface
- **Mobile API**: RESTful endpoints for mobile app integration
- **Analytics**: Advanced reporting and user behavior tracking

### Technical Features

- **Custom MVC Framework**: Built from scratch for optimal performance
- **Security**: CSRF protection, input validation, role-based access
- **Performance**: Database optimization, caching, CDN ready
- **SEO Optimized**: Bilingual meta tags, structured data, sitemaps
- **Responsive Design**: Mobile-first approach
- **File Management**: Secure upload handling for multimedia content

## 📋 Requirements

- **PHP**: 8.1 or higher
- **MySQL**: 8.0 or higher
- **Apache**: 2.4 or higher (with mod_rewrite enabled)
- **Extensions**: PDO, mbstring, openssl, fileinfo, gd

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd phirommanagercompany
```

### 2. Configure Environment

```bash
# Copy environment file
cp .env.example .env

# Edit .env file with your database credentials
nano .env
```

### 3. Database Setup

```bash
# Import the database schema
mysql -u root -p < database/setup.sql

# Or use phpMyAdmin to import database/setup.sql
```

### 4. Set Permissions

```bash
# Make storage directories writable
chmod -R 755 storage/
chmod -R 755 public/uploads/

# Set proper ownership (adjust user/group as needed)
chown -R www-data:www-data storage/
chown -R www-data:www-data public/uploads/
```

### 5. Configure Virtual Host (Apache)

```apache
<VirtualHost *:80>
    ServerName phirommanager.local
    DocumentRoot /path/to/phirommanagercompany/public

    <Directory /path/to/phirommanagercompany/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/phirommanager_error.log
    CustomLog ${APACHE_LOG_DIR}/phirommanager_access.log combined
</VirtualHost>
```

### 6. Update Hosts File (Optional)

```bash
# Add to /etc/hosts (Linux/Mac) or C:\Windows\System32\drivers\etc\hosts (Windows)
127.0.0.1 phirommanager.local
```

## 🔧 Configuration

### Environment Variables (.env)

```env
# Application
APP_NAME="Phirom Manager"
APP_ENV=development
APP_DEBUG=true
APP_URL=http://localhost/phirommanagercompany

# Database
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=phirom_manager
DB_USERNAME=root
DB_PASSWORD=

# Mail Configuration
MAIL_DRIVER=smtp
MAIL_HOST=localhost
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls

# Payment Gateways
STRIPE_PUBLIC_KEY=
STRIPE_SECRET_KEY=
PAYPAL_CLIENT_ID=
PAYPAL_CLIENT_SECRET=
```

## 📁 Project Structure

```
phirommanagercompany/
├── config/                 # Configuration files
│   ├── app.php             # Application settings
│   └── database.php        # Database configuration
├── core/                   # Core framework classes
│   ├── Controller.php      # Base controller
│   ├── Database.php        # Database connection
│   ├── Language.php        # Bilingual system
│   ├── Model.php          # Base model
│   └── Router.php         # URL routing
├── controllers/           # Application controllers
├── models/               # Data models
├── views/                # View templates
│   ├── layouts/          # Layout templates
│   ├── pages/            # Page templates
│   └── components/       # Reusable components
├── languages/            # Language files
│   ├── en.php           # English translations
│   └── kh.php           # Khmer translations
├── public/               # Public web directory
│   ├── assets/          # CSS, JS, images
│   ├── uploads/         # User uploaded files
│   ├── .htaccess        # Apache rewrite rules
│   └── index.php        # Application entry point
├── storage/              # Storage directories
│   ├── cache/           # Application cache
│   ├── logs/            # Log files
│   └── sessions/        # Session files
├── database/             # Database files
│   └── setup.sql        # Database schema
└── api/                  # API endpoints
```

## 🎯 Default Login Credentials

**Super Admin Account:**

- Email: `admin@phirommanager.com`
- Password: `admin123`

> **Important**: Change the default admin password immediately after installation!

## 🌐 Language Support

The platform supports two languages:

- **English (en)**: Default language
- **Khmer (kh)**: Cambodian language

### Language Switching

- URL-based: `/en/courses` or `/kh/courses`
- Session-based: Language preference stored in user session
- Cookie-based: Language preference persisted across sessions

### Adding New Languages

1. Create new language file in `languages/` directory
2. Add language to supported languages in `config/app.php`
3. Update language switcher in templates

## 🔐 Security Features

- **CSRF Protection**: All forms protected with CSRF tokens
- **Input Validation**: Server-side validation for all inputs
- **SQL Injection Prevention**: Prepared statements used throughout
- **XSS Protection**: Output escaping and Content Security Policy
- **File Upload Security**: Type validation and secure storage
- **Password Hashing**: bcrypt with salt
- **Session Security**: Secure session handling
- **Role-Based Access**: Granular permission system

## 📱 API Endpoints

### Authentication

- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/refresh` - Refresh token

### Courses

- `GET /api/courses` - List all courses
- `GET /api/course/{id}` - Get course details
- `POST /api/courses/{id}/enroll` - Enroll in course

### User

- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile
- `GET /api/user/courses` - Get user's enrolled courses

## 🚀 Development

### Adding New Controllers

```php
<?php
class NewController extends Controller
{
    public function index()
    {
        $this->view('new/index', [
            'title' => __('common.page_title')
        ]);
    }
}
```

### Adding New Models

```php
<?php
class NewModel extends Model
{
    protected $table = 'new_table';
    protected $primaryKey = 'id';
    protected $fillable = ['name', 'description'];
}
```

### Adding New Routes

```php
// In public/index.php
$router->get('/new-page', 'NewController@index');
$router->post('/new-page', 'NewController@store');
```

## 🔧 Maintenance

### Database Backup

```bash
mysqldump -u username -p phirom_manager > backup_$(date +%Y%m%d_%H%M%S).sql
```

### Clear Cache

```bash
rm -rf storage/cache/*
```

### View Logs

```bash
tail -f storage/logs/app.log
```

## 📊 Performance Optimization

- **Database Indexing**: Optimized indexes for all queries
- **Query Optimization**: Efficient database queries
- **Caching**: File-based caching system
- **Image Optimization**: Automatic image compression
- **CDN Ready**: Static assets can be served from CDN
- **Gzip Compression**: Enabled via .htaccess

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is proprietary software developed for Phirom Manager.

## 📞 Support

For support and questions:

- Email: support@phirommanager.com
- Documentation: [Link to documentation]
- Issues: [Link to issue tracker]

---

**Built with ❤️ for empowering Cambodian and international learners**

# phirommanagercompany # phirommanagercompany
# phirommanagercompany
