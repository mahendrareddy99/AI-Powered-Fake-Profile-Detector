# 🤖 AI-Powered Fake Profile Detection System

A comprehensive full-stack web application that uses advanced machine learning algorithms to detect fake profiles by analyzing both text content and profile images.

## ✨ Features

### 🔐 **Authentication & User Management**
- User registration and login with JWT tokens
- Password hashing with bcrypt
- User profile management
- Role-based access control (Admin/User)

### 📊 **Analysis Engine**
- **Text Analysis**: Sentiment analysis, language patterns, and content authenticity
- **Image Analysis**: Face detection, image manipulation detection, and authenticity verification
- **Risk Scoring**: Comprehensive risk assessment with confidence levels
- **Real-time Processing**: WebSocket support for live analysis updates

### 📈 **History & Analytics**
- Complete analysis history for each user
- Advanced filtering and search capabilities
- Statistical dashboard with insights
- Data export functionality (CSV/JSON)
- Pagination and sorting options

### 🛠️ **Technical Features**
- **RESTful API**: Well-documented with Swagger/OpenAPI
- **Database**: PostgreSQL with SQLAlchemy ORM
- **Caching**: Redis for performance optimization
- **Containerization**: Docker and Docker Compose
- **Testing**: Comprehensive test suite
- **CI/CD Ready**: Production deployment configuration

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   (React.js)    │◄──►│   (Flask)       │◄──►│   (PostgreSQL)  │
│                 │    │                 │    │                 │
│ • Modern UI     │    │ • REST API      │    │ • User Data     │
│ • Real-time     │    │ • ML Models     │    │ • Analysis      │
│ • Responsive    │    │ • Auth System   │    │ • History       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         └──────────────►│   Redis Cache   │◄─────────────┘
                        │                 │
                        │ • Session Store │
                        │ • Rate Limiting │
                        └─────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Node.js 16+ (for local development)
- Python 3.8+ (for local development)

### Option 1: Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fake-profile-detector
   ```

2. **Start all services**
   ```bash
   docker-compose up -d
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - API Documentation: http://localhost:5000/api/docs
   - Nginx (Production): http://localhost:80

### Option 2: Local Development

1. **Backend Setup**
   ```bash
   cd backend
   pip install -r requirements.txt
   
   # Set up PostgreSQL database
   # Update DATABASE_URL in .env file
   
   python app.py
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm start
   ```

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `POST /api/auth/change-password` - Change password

### Analysis Endpoints
- `POST /api/analyze-profile` - Analyze profile (text + image)
- `GET /api/health` - Health check

### History Endpoints
- `GET /api/history/analyses` - Get analysis history
- `GET /api/history/analyses/<id>` - Get specific analysis
- `DELETE /api/history/analyses/<id>` - Delete analysis
- `GET /api/history/analyses/stats` - Get statistics
- `GET /api/history/analyses/export` - Export data

## 🧪 Testing

### Backend Tests
```bash
cd backend
pytest tests/
```

### Frontend Tests
```bash
cd frontend
npm test
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```env
# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/fake_profile_detector

# Redis
REDIS_URL=redis://localhost:6379

# Security
JWT_SECRET_KEY=your-super-secret-jwt-key
SECRET_KEY=your-super-secret-flask-key

# API Keys (if using external services)
OPENAI_API_KEY=your-openai-key
```

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    username VARCHAR(80) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password_hash VARCHAR(128) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    is_active BOOLEAN DEFAULT TRUE,
    is_admin BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Analyses Table
```sql
CREATE TABLE analyses (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    text_content TEXT,
    image_url VARCHAR(500),
    image_filename VARCHAR(255),
    risk_score FLOAT NOT NULL,
    confidence_score FLOAT NOT NULL,
    is_fake BOOLEAN NOT NULL,
    text_analysis JSONB,
    image_analysis JSONB,
    overall_analysis JSONB,
    processing_time FLOAT,
    model_version VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🚀 Deployment

### Production Deployment

1. **Build production images**
   ```bash
   docker-compose -f docker-compose.prod.yml build
   ```

2. **Deploy to production**
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

3. **Set up SSL with Let's Encrypt**
   ```bash
   # Add SSL configuration to nginx
   # Update environment variables for production
   ```

### Cloud Deployment

The application is ready for deployment on:
- **AWS**: ECS, EKS, or EC2
- **Google Cloud**: GKE or Compute Engine
- **Azure**: AKS or App Service
- **Heroku**: With PostgreSQL add-on

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Flask and React.js communities
- Machine learning libraries (TensorFlow, PyTorch, scikit-learn)
- Open-source contributors

## 📞 Support

For support and questions:
- Create an issue in the repository
- Email: support@fake-profile-detector.com
- Documentation: [Wiki](https://github.com/your-repo/wiki)

---

**Made with ❤️ for a safer digital world** 