# AI Placement Preparation Portal

A comprehensive AI-powered platform for campus placement preparation with coding practice, resume analysis, mock interviews, and personalized learning paths.

## 🌟 Features

### Core Features
- **Coding Practice** - Interactive coding challenges with auto-evaluation
- **Resume Analysis** - AI-powered resume feedback and optimization suggestions
- **Mock Interviews** - Simulated interviews with speech recognition and AI evaluation
- **Mock Tests** - Adaptive tests covering aptitude, technical, and domain-specific topics
- **Progress Dashboard** - Real-time analytics and performance tracking
- **Personalized Learning Roadmap** - AI-generated study plans based on performance

### Advanced Features
- 🤖 Machine Learning-powered feedback
- 📊 Performance analytics and insights
- 🎯 Adaptive difficulty levels
- 📱 Responsive design
- 🔐 Secure authentication
- 💾 Progress tracking and history
- 🌐 Multi-language support
- 🎨 Interactive UI/UX

## 🛠️ Tech Stack

### Frontend
- **Framework:** React 18.x / Vue 3
- **State Management:** Redux / Pinia
- **UI Library:** Material-UI / Tailwind CSS
- **Build Tool:** Vite / Webpack
- **Testing:** Jest, React Testing Library

### Backend
- **Language:** Python / Node.js
- **Framework:** FastAPI / Express.js
- **Database:** PostgreSQL / MongoDB
- **ORM:** SQLAlchemy / Mongoose
- **Authentication:** JWT, OAuth 2.0

### AI/ML
- **NLP:** spaCy, NLTK
- **ML Models:** scikit-learn, TensorFlow
- **Resume Parser:** pdfplumber, PyPDF2
- **Speech Recognition:** AssemblyAI / Google Cloud Speech-to-Text

### DevOps
- **Containerization:** Docker
- **Orchestration:** Docker Compose
- **CI/CD:** GitHub Actions
- **Deployment:** AWS / Heroku / Railway

## 📁 Project Structure

```
ai-placement-portal/
├── frontend/                    # React/Vue frontend
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   ├── pages/              # Page components
│   │   ├── store/              # State management
│   │   ├── services/           # API services
│   │   ├── utils/              # Utility functions
│   │   └── App.tsx
│   ├── public/
│   └── package.json
│
├── backend/                     # Python/Node backend
│   ├── app/
│   │   ├── api/                # API endpoints
│   │   ├── models/             # Database models
│   │   ├── services/           # Business logic
│   │   ├── auth/               # Authentication
│   │   ├── middleware/         # Middleware
│   │   └── config.py           # Configuration
│   ├── ml/                      # ML models
│   │   ├── resume_analyzer/    # Resume analysis
│   │   ├── interview_evaluator/# Interview evaluation
│   │   └── code_evaluator/     # Code evaluation
│   ├── tests/
│   ├── requirements.txt
│   └── main.py
│
├── docker-compose.yml
├── Dockerfile.backend
├── Dockerfile.frontend
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+
- Python 3.9+
- PostgreSQL 12+
- Docker (optional)

### Installation

1. **Clone Repository**
```bash
git clone https://github.com/Meghamala-13/ai-placement-portal.git
cd ai-placement-portal
```

2. **Setup Backend**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

3. **Setup Frontend**
```bash
cd frontend
npm install
npm run dev
```

### Using Docker

```bash
docker-compose up -d
```

Access:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh token

### Coding Practice
- `GET /api/coding/problems` - Get coding problems
- `POST /api/coding/submit` - Submit solution
- `GET /api/coding/leaderboard` - Leaderboard

### Resume Analysis
- `POST /api/resume/upload` - Upload resume
- `GET /api/resume/analysis` - Get analysis results
- `POST /api/resume/improve` - Get improvement suggestions

### Mock Interviews
- `POST /api/interviews/start` - Start mock interview
- `POST /api/interviews/submit-answer` - Submit interview answer
- `GET /api/interviews/feedback` - Get interview feedback

### Progress Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics
- `GET /api/dashboard/progress` - Get progress data
- `GET /api/dashboard/roadmap` - Get learning roadmap

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

## 📊 Database Schema

### Core Tables
- Users
- CodingProblems
- Submissions
- Resumes
- InterviewSessions
- UserProgress
- LearningRoadmap
- TestResults

## 🔐 Security

- JWT-based authentication
- Password hashing (bcrypt)
- SQL injection prevention
- CORS configuration
- Rate limiting
- Input validation

## 📈 Features Roadmap

- [ ] Video interview recordings
- [ ] Live coding sessions
- [ ] Company-specific prep modules
- [ ] Peer-to-peer learning groups
- [ ] Gamification (badges, rewards)
- [ ] Mobile app (React Native)
- [ ] Advanced analytics
- [ ] Real-time collaboration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

MIT License - See LICENSE file for details

## 👨‍💼 Author

**Mallavarpu.Meghamala**

## 📞 Support

For support, email support@placementportal.com or create an issue in the repository.

---

**Last Updated:** July 2026
