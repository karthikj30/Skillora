# Skillora - Django Learning Platform

A comprehensive learning platform that connects skill development with job opportunities. Built with Django framework.

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

**Live app:** [skillora-ojbz.onrender.com](https://skillora-ojbz.onrender.com) (Render free tier, may take ~30 s to wake)

### Architecture diagram

```mermaid
flowchart LR
    S["Students"] --> UI
    T["Teachers / instructors"] --> UI
    C["Companies"] --> UI
    UI["Django templates<br/>SCSS · JavaScript"] --> V["Django views + forms<br/>skillora_app"]
    V --> M["Models<br/>Course · Enrollment · Cart · Payment · Job<br/>Internship · Application · Notification"]
    M --> DB[("PostgreSQL (prod, dj-database-url)<br/>SQLite (dev)")]
    V --> MATCH["Internship match score<br/>skills · location · industry · type · placement"]
    V --> ADMIN["Django admin"]
    UI --> WN["WhiteNoise<br/>compressed static files"]
    V --> RD["Gunicorn on Render<br/>(build.sh, render.yaml)"]
```

### Basic workflow

1. Students sign up, browse **courses**, add them to the cart, pay and enroll. Course materials unlock after enrolment.
2. Instructors manage their courses and materials; the Django admin manages everything else.
3. Companies post **jobs and internships**. Students apply from their profile.
4. Each internship gets a **match score** for the student, so the best-fitting ones appear first. Notifications and feedback close the loop.
5. Static files are compressed by WhiteNoise and the app runs on Gunicorn on Render.

### Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, Django, Gunicorn, python-decouple |
| Database | PostgreSQL (`psycopg2`, `dj-database-url`), SQLite for development |
| Frontend | Django templates, SCSS, JavaScript |
| Media | Pillow |
| Static files | WhiteNoise (gzip and Brotli) |
| Hosting | Render (`render.yaml`, `build.sh`) |

### Algorithms

| Technique | Purpose |
|---|---|
| **Weighted match score (0–100)** | Skills overlap 40% (set intersection) + location 20% + industry 20% + internship type 10% + placement potential 10% |
| **Cart and payment totals** | Course checkout |

No machine-learning model is used.
<!-- ARCH-OVERVIEW:END -->

## Features

- **Course Management**: Browse and enroll in skill-based courses
- **Job Matching**: Find job opportunities that match your skills
- **User Authentication**: Secure login and registration system
- **Instructor Profiles**: Learn from industry experts
- **Testimonials**: Success stories from learners
- **Team Management**: Meet the Skillora team
- **Contact System**: Get in touch with support
- **Admin Panel**: Full administrative control

## Project Structure

```
Skillora/
├── assets/                   # Development assets
│   ├── media/videos/        # Source video files
│   └── scss/                # SCSS source files
├── docs/                    # Project documentation
├── scripts/                 # Utility scripts
│   └── setup.py            # Automated setup script
├── skillora_project/        # Django project settings
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py              # WSGI configuration
│   └── asgi.py              # ASGI configuration
├── skillora_app/            # Django application
│   ├── management/          # Custom Django commands
│   ├── migrations/          # Database migrations
│   ├── templatetags/        # Custom template tags
│   ├── admin.py             # Admin interface configuration
│   ├── apps.py              # App configuration
│   ├── forms.py             # Django forms
│   ├── models.py            # Database models
│   ├── urls.py              # App URL patterns
│   └── views.py             # View functions
├── static/                  # Static files (organized)
│   ├── css/                 # Compiled CSS files
│   ├── js/                  # JavaScript files
│   ├── lib/                 # Third-party libraries
│   ├── img/                 # Images (organized by category)
│   │   ├── banners/         # Banner and carousel images
│   │   ├── categories/      # Category images
│   │   ├── courses/         # Course images
│   │   ├── icons/           # Icon images
│   │   ├── team/            # Team member images
│   │   └── testimonials/    # Testimonial images
│   └── media/videos/        # Video files
├── templates/               # HTML templates
├── manage.py               # Django management script
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
└── .gitignore             # Git ignore rules
```

> 📁 **New Organized Structure**: The project has been reorganized for better maintainability with clear separation between development assets, static files, and organized media categories.

## Database Models

- **Course**: Course information, pricing, and details
- **Instructor**: Instructor profiles and expertise
- **Job**: Job listings and requirements
- **Testimonial**: Success stories and reviews
- **TeamMember**: Team member information
- **Contact**: Contact form submissions
- **UserProfile**: Extended user profile information

## Installation and Setup

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Quick Setup (Recommended)

```bash
# Clone the project
git clone <repository-url>
cd Skillora

# Run the automated setup script
python scripts/setup.py
```

### Manual Setup

#### Step 1: Clone or Download the Project

```bash
# If using git
git clone <repository-url>
cd Skillora

# Or download and extract the project files
```

#### Step 2: Create Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate

# On macOS/Linux:
source venv/bin/activate
```

#### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 4: Database Setup

```bash
# Create database migrations
python manage.py makemigrations

# Apply migrations to create database tables
python manage.py migrate
```

#### Step 5: Create Superuser (Admin)

```bash
python manage.py createsuperuser
```

#### Step 6: Run Development Server

```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## Usage

### Accessing the Application

- **Home Page**: `http://127.0.0.1:8000/`
- **Admin Panel**: `http://127.0.0.1:8000/admin/`
- **Courses**: `http://127.0.0.1:8000/courses/`
- **Jobs**: `http://127.0.0.1:8000/jobs/`
- **About**: `http://127.0.0.1:8000/about/`
- **Contact**: `http://127.0.0.1:8000/contact/`

### Admin Panel Features

1. **Course Management**: Add, edit, and manage courses
2. **Instructor Management**: Manage instructor profiles
3. **Job Listings**: Post and manage job opportunities
4. **User Management**: Manage user accounts and profiles
5. **Content Management**: Handle testimonials, team members, and contact submissions

### Adding Sample Data

You can add sample data through the Django admin panel or create a data migration:

```bash
python manage.py shell
```

```python
from skillora_app.models import Course, Instructor, Job, Testimonial

# Add sample courses
Course.objects.create(
    title="Python Programming Fundamentals",
    description="Learn Python from scratch",
    instructor="John Doe",
    price=99.99,
    category="Programming",
    duration="8 weeks",
    level="Beginner"
)

# Add more sample data as needed
```

## Configuration

### Environment Variables

Create a `.env` file in the project root for sensitive settings:

```
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

### Static Files

Static files are automatically served in development. For production:

```bash
python manage.py collectstatic
```

### Database

The project uses SQLite by default. For production, consider using PostgreSQL or MySQL by updating the database settings in `settings.py`.

## Features Overview

### For Learners
- Browse skill-based courses
- View course details and pricing
- Read instructor profiles
- Access job opportunities
- Submit contact inquiries

### For Instructors
- Profile management
- Course creation and management
- Student interaction

### For Employers
- Post job opportunities
- Browse candidate profiles
- Connect with skilled professionals

### For Administrators
- Full content management
- User administration
- Analytics and reporting
- System configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Email: info@skillora.com
- Phone: +012 345 67890
- Address: 123 Skill Street, Learning City, LC 12345

## Future Enhancements

- Payment integration
- Video streaming for courses
- Advanced job matching algorithms
- Mobile application
- API for third-party integrations
- Advanced analytics and reporting
- Multi-language support
- Course completion certificates
