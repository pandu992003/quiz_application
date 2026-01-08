# Django Quiz Application

A containerized Django web application for conducting interactive quizzes with leaderboard functionality. Built with Django, PostgreSQL, Docker, and includes CI/CD pipeline integration.

## 🎯 Features

- **Interactive Quiz Interface**: Clean, user-friendly quiz taking experience
- **Random Question Selection**: Each quiz session presents 5 randomly selected questions
- **Real-time Scoring**: Immediate feedback on quiz performance
- **Leaderboard**: Track top performers with a dynamic leaderboard
- **Session Management**: Quiz state persisted across requests
- **RESTful API**: JSON endpoints for programmatic access to quiz data
- **Dockerized Deployment**: Fully containerized with Docker Compose
- **CI/CD Pipeline**: Automated build and deployment with GitHub Actions

## 📋 Prerequisites

- **Docker** and **Docker Compose** (for containerized deployment)
- **Python 3.10+** (for local development)
- **PostgreSQL 15** (automatically provided via Docker)
- **Git** (for version control)

## 🚀 Quick Start

### Using Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd quiz_project
   ```

2. **Configure environment variables**
   
   Create a `.env` file in the project root:
   ```env
   DEBUG=1
   SECRET_KEY=your-secret-key-here
   ALLOWED_HOSTS=localhost 127.0.0.1 [::1] 0.0.0.0
   DATABASE_URL=postgres://postgres:postgres@db:5432/postgres
   ```

3. **Build and run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

4. **Run migrations**
   ```bash
   docker-compose exec web python manage.py migrate
   ```

5. **Create a superuser (optional)**
   ```bash
   docker-compose exec web python manage.py createsuperuser
   ```

6. **Seed the database with sample questions**
   ```bash
   docker-compose exec web python manage.py seed_questions
   ```

7. **Access the application**
   - Quiz Application: http://localhost:8000
   - Admin Panel: http://localhost:8000/admin

### Local Development (Without Docker)

1. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   
   Create a `.env` file with your local database settings.

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Seed the database**
   ```bash
   python manage.py seed_questions
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

## 📁 Project Structure

```
quiz_project/
├── .github/
│   └── workflows/
│       └── ci-cd.yml           # GitHub Actions CI/CD pipeline
├── quiz/                       # Main application
│   ├── management/
│   │   └── commands/
│   │       └── seed_questions.py  # Database seeding command
│   ├── migrations/             # Database migrations
│   ├── templates/              # HTML templates
│   │   ├── start.html         # Quiz start page
│   │   ├── quiz.html          # Quiz questions page
│   │   ├── result.html        # Results page
│   │   └── leaderboard.html   # Leaderboard page
│   ├── admin.py               # Django admin config
│   ├── models.py              # Database models
│   ├── urls.py                # URL routing
│   └── views.py               # View functions
├── quiz_project/              # Project settings
│   ├── settings.py            # Django settings
│   ├── urls.py                # Root URL config
│   └── wsgi.py                # WSGI config
├── .dockerignore              # Docker ignore patterns
├── Dockerfile                 # Docker image definition
├── docker-compose.yml         # Multi-container setup
├── requirements.txt           # Python dependencies
├── manage.py                  # Django management script
└── README.md                  # This file
```

## 🗄️ Database Models

### Question
- `question_text` (CharField): The quiz question text

### Choice
- `question` (ForeignKey): Reference to Question
- `choice_text` (CharField): The choice text
- `is_correct` (BooleanField): Whether this choice is correct

### QuizResult
- `username` (CharField): User's name
- `score` (IntegerField): Number of correct answers
- `total_questions` (IntegerField): Total questions in the quiz
- `created_at` (DateTimeField): Timestamp of quiz completion

## 🔌 API Endpoints

### Web Routes
- `GET /` - Start quiz page
- `POST /` - Submit username and start quiz
- `GET /quiz/` - Current quiz question
- `POST /submit/` - Submit answer
- `GET /result/` - View quiz results
- `GET /leaderboard/` - View leaderboard

### API Routes
- `GET /api/questions/` - JSON list of all questions and choices

## 🛠️ Management Commands

### Seed Questions
```bash
python manage.py seed_questions
```
Populates the database with sample quiz questions.

### Create Superuser
```bash
python manage.py createsuperuser
```
Creates an admin user for accessing the Django admin panel.

### Run Migrations
```bash
python manage.py migrate
```
Applies database migrations.

## 🐳 Docker Configuration

### Services

**web** (Django Application)
- Built from local Dockerfile
- Runs on port 8000
- Uses Gunicorn as WSGI server
- Depends on PostgreSQL database

**db** (PostgreSQL Database)
- PostgreSQL 15 image
- Persistent data volume
- Default credentials: postgres/postgres

### Docker Commands

```bash
# Build and start services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Execute commands in container
docker-compose exec web python manage.py <command>
```

## 🔄 CI/CD Pipeline

The project includes a GitHub Actions workflow that:

1. **Triggers** on push/PR to `main` or `master` branch
2. **Builds** Docker image using Docker Buildx
3. **Pushes** image to Docker Hub (on push, not PR)
4. **Tags** with `latest` and commit SHA

### Setup CI/CD

1. Add GitHub Secrets:
   - `DOCKER_USERNAME`: Your Docker Hub username
   - `DOCKER_PASSWORD`: Your Docker Hub access token

2. Update `IMAGE_NAME` in `.github/workflows/ci-cd.yml`

3. Push to trigger the workflow

## 🔒 Security Considerations

> [!WARNING]
> **Production Deployment Checklist**

- [ ] Change `SECRET_KEY` to a strong, random value
- [ ] Set `DEBUG=0` in production
- [ ] Update `ALLOWED_HOSTS` with your domain
- [ ] Use strong database credentials
- [ ] Enable HTTPS/SSL
- [ ] Configure CORS settings if needed
- [ ] Set up proper logging
- [ ] Use environment variables for all sensitive data

## 🧪 Testing

Run tests with:
```bash
python manage.py test
```

Or with Docker:
```bash
docker-compose exec web python manage.py test
```

## 📝 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DEBUG` | Enable debug mode | `1` (development) |
| `SECRET_KEY` | Django secret key | `changeme` |
| `ALLOWED_HOSTS` | Allowed host headers | `localhost 127.0.0.1` |
| `DATABASE_URL` | PostgreSQL connection string | See docker-compose.yml |

## 🎨 Customization

### Adding Questions

1. **Via Admin Panel**
   - Navigate to http://localhost:8000/admin
   - Login with superuser credentials
   - Add questions and choices

2. **Via Management Command**
   - Edit `quiz/management/commands/seed_questions.py`
   - Run `python manage.py seed_questions`

### Modifying Quiz Logic

- **Number of questions**: Edit `views.py` line 16 (`questions[:5]`)
- **Scoring system**: Modify `submit_quiz` function in `views.py`
- **Leaderboard count**: Edit `views.py` line 89 (`.order_by('-score', 'created_at')[:10]`)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🐛 Troubleshooting

### Database Connection Issues
```bash
# Ensure database service is running
docker-compose ps

# Check database logs
docker-compose logs db

# Recreate database
docker-compose down -v
docker-compose up --build
```

### Port Already in Use
```bash
# Change port in docker-compose.yml
ports:
  - "8001:8000"  # Use 8001 instead of 8000
```

### Static Files Not Loading
```bash
# Collect static files
docker-compose exec web python manage.py collectstatic --noinput
```

## 📞 Support

For issues and questions:
- Open an issue on GitHub
- Check existing documentation
- Review Django documentation: https://docs.djangoproject.com/

---

**Built with ❤️ using Django and Docker**
