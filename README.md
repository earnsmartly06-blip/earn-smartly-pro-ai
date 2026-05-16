# 🚀 EARN SMARTLY PRO AI
**Link to Content in Seconds**

An enterprise-grade AI-powered Voice Calling & Communication Platform that enables businesses, agencies, schools, and marketers to conduct automated voice campaigns at scale with intelligent features.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

**EARN SMARTLY PRO AI** is not just a bulk calling tool—it's a complete **AI Smart Communication & Marketing Platform**.

### Who Can Use It?
- 🏪 Retail Store Owners
- 🎓 Educational Institutions
- 🏥 Healthcare Providers
- 🗳️ Political Campaigns
- 💼 Marketing Agencies
- 🏘️ Real Estate Companies
- 🛍️ E-commerce Businesses
- 📱 MLM Companies

### What Problems Does It Solve?
✅ Reach thousands of people instantly  
✅ Reduce marketing costs dramatically  
✅ Automate repetitive calling tasks  
✅ Integrate WhatsApp follow-ups  
✅ Use human-like AI voices  
✅ Get detailed campaign analytics  

---

## ✨ Key Features

### 🔐 Authentication & Access
- Mobile OTP Login
- Google OAuth Integration
- WhatsApp Login
- Role-based access control (Admin, User, Manager)

### 📞 Voice Campaign Management
- **Create Campaigns** - Offer promotions, notices, reminders, announcements
- **Upload Contacts** - CSV, Excel, Manual add, CRM import, WhatsApp sync
- **AI Voice Creation**:
  - Text-to-Speech conversion
  - Voice cloning technology
  - Multiple language support
  - AI noise cleaning
  - Emotion-aware voices

### 🤖 Intelligent Calling Engine
- Auto-dialing to thousands of numbers simultaneously
- Retry mechanism for failed calls
- Busy line handling with smart scheduling
- IVR (Interactive Voice Response) system
- Press-key actions (1=Interested, 2=Callback, 3=Stop)
- Call scheduling with timezone detection
- Human-like pauses and intonation

### 📲 WhatsApp Integration
- Post-call automated follow-ups
- Offer delivery via WhatsApp
- Catalog sharing
- Payment link distribution
- Click tracking and analytics

### 📊 Advanced Analytics & CRM
- Real-time call metrics and dashboards
- Answered/missed/failed calls tracking
- Interested leads identification
- Geographic analytics and heatmaps
- Call duration analysis
- AI-powered lead scoring
- Smart CRM with tags, notes, and follow-ups
- Export reports (PDF, Excel)

### 🧠 AI Intelligence Features
- Call analysis (who listens, who converts)
- Optimal calling time prediction
- Smart geographic targeting
- Emotion-aware voice synthesis
- Auto-script generation from keywords
- Spam risk detection
- Lead scoring algorithm

### 🔒 Compliance & Security
- Consent-based calling only
- DND (Do Not Disturb) filter
- Opt-out option for recipients
- Legal compliance rules
- Data encryption (AES-256)
- Campaign approval workflow
- Anti-spam protection
- Audit logging

---

## 💻 Tech Stack

### Frontend
- **Framework**: React.js 18+ / Next.js 14+
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit / Zustand
- **UI Components**: Shadcn/ui
- **Mobile**: React Native / PWA
- **Charts**: Chart.js / Recharts
- **Forms**: React Hook Form / Formik

### Backend
- **Runtime**: Node.js 18+ (Express.js 4.x)
- **AI Engine**: Python 3.9+ (FastAPI)
- **Database**: PostgreSQL 14+ (primary), MongoDB 6+ (analytics)
- **Cache**: Redis 7+
- **Message Queue**: RabbitMQ / Bull
- **Authentication**: JWT + OAuth 2.0
- **API Documentation**: Swagger/OpenAPI

### Voice & Communication
- **VoIP Provider**: Twilio / Exotel / Plivo
- **Call Server**: Asterisk / Freeswitch
- **SIP Protocol**: OpenSIPS
- **Call Recording**: encrypted storage

### AI & ML
- **Text-to-Speech**: ElevenLabs API
- **Voice Cloning**: Resemble AI / PlayHT
- **Language Translation**: Google Translate API / DeepL
- **LLM**: OpenAI GPT-4 / Claude
- **Speech Recognition**: Whisper AI
- **Audio Enhancement**: Krisp AI
- **Analytics ML**: Scikit-learn / TensorFlow

### Infrastructure
- **Cloud**: AWS / Google Cloud / Azure
- **Container**: Docker / Docker Compose
- **Orchestration**: Kubernetes
- **CI/CD**: GitHub Actions / GitLab CI
- **Monitoring**: Datadog / New Relic / Prometheus
- **CDN**: Cloudflare
- **IaC**: Terraform

---

## 📁 Project Structure

```
earn-smartly-pro-ai/
│
├── 📄 Root Files
│   ├── README.md                  # This file
│   ├── package.json               # Root monorepo config
│   ├── docker-compose.yml         # Local development setup
│   ├── .env.example               # Environment template
│   ├── .gitignore
│   └── LICENSE (MIT)
│
├── 📚 docs/                       # Documentation
│   ├── ARCHITECTURE.md            # System architecture
│   ├── API_SPECIFICATION.md       # REST API docs
│   ├── DATABASE_SCHEMA.md         # Database design
│   ├── DEPLOYMENT.md              # Deployment guide
│   ├── SECURITY.md                # Security guidelines
│   ├── VOICE_ENGINE.md            # Voice integration
│   ├── AI_FEATURES.md             # AI capabilities
│   └── TROUBLESHOOTING.md         # Common issues
│
├── 🖥️ backend/                    # Node.js Backend Service
│   ├── src/
│   │   ├── api/
│   │   │   ├── auth/              # Authentication routes
│   │   │   ├── campaigns/         # Campaign routes
│   │   │   ├── contacts/          # Contact management
│   │   │   ├── calls/             # Call tracking
│   │   │   ├── analytics/         # Analytics routes
│   │   │   ├── crm/               # CRM routes
│   │   │   └── whatsapp/          # WhatsApp integration
│   │   ├── services/              # Business logic
│   │   ├── models/                # Database models
│   │   ├── middleware/            # Express middleware
│   │   ├── utils/                 # Helper functions
│   │   ├── config/                # Configuration files
│   │   ├── constants/             # Constants
│   │   └── index.js               # Entry point
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   ├── Dockerfile
│   ├── .env.example
│   ├── package.json
│   └── jest.config.js
│
├── 🤖 ai-engine/                  # Python AI Service
│   ├── src/
│   │   ├── voice/
│   │   │   ├── tts.py             # Text-to-speech
│   │   │   ├── voice_clone.py     # Voice cloning
│   │   │   └── synthesis.py       # Voice synthesis
│   │   ├── analytics/
│   │   │   ├── call_analysis.py   # Call insights
│   │   │   ├── lead_scoring.py    # Lead scoring
│   │   │   └── predictions.py     # Predictions
│   │   ├── targeting/
│   │   │   └── smart_target.py    # Smart targeting
│   │   ├── models/                # ML models
│   │   ├── utils/                 # Helper functions
│   │   └── main.py                # Entry point
│   ├── tests/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
│
├── 🎨 frontend/                   # React/Next.js Dashboard
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Layout/            # Layout components
│   │   │   ├── Dashboard/         # Dashboard widgets
│   │   │   ├── Campaign/          # Campaign components
│   │   │   ├── Contacts/          # Contact management
│   │   │   ├── Analytics/         # Analytics charts
│   │   │   ├── CRM/               # CRM components
│   │   │   └── common/            # Reusable components
│   │   ├── pages/
│   │   │   ├── auth/              # Login, Register
│   │   │   ├── dashboard/         # Main dashboard
│   │   │   ├── campaigns/         # Campaigns page
│   │   │   ├── analytics/         # Analytics page
│   │   │   ├── crm/               # CRM page
│   │   │   └── settings/          # Settings page
│   │   ├── hooks/                 # Custom React hooks
│   │   ├── store/                 # Redux/Zustand state
│   │   ├── utils/                 # Helper functions
│   │   ├── styles/                # Global CSS
│   │   ├── services/              # API services
│   │   └── App.jsx                # Main app
│   ├── tests/
│   ├── .env.example
│   ├── package.json
│   └── tailwind.config.js
│
├── 📱 mobile/                     # React Native Mobile App
│   ├── src/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── navigation/
│   │   ├── hooks/
│   │   └── services/
│   ├── android/
│   ├── ios/
│   └── package.json
│
├── ⚙️ infrastructure/              # DevOps & Infrastructure
│   ├── docker-compose.yml         # Local dev setup
│   ├── docker-compose.prod.yml    # Production setup
│   ├── kubernetes/
│   │   ├── backend-deployment.yml
│   │   ├── ai-engine-deployment.yml
│   │   ├── frontend-deployment.yml
│   │   └── services.yml
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── scripts/
│   │   ├── setup.sh
│   │   ├── migrate.sh
│   │   └── deploy.sh
│   └── nginx/
│       └── nginx.conf
│
├── 🔄 .github/                    # GitHub Configuration
│   ├── workflows/
│   │   ├── ci.yml                 # CI pipeline
│   │   ├── deploy.yml             # Deployment pipeline
│   │   └── tests.yml              # Test pipeline
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml
│
└── 📋 Config Files
    ├── .gitignore
    ├── .dockerignore
    ├── .eslintrc.json             # ESLint config
    ├── .prettierrc                # Prettier config
    └── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** v18+ (https://nodejs.org/)
- **Python** 3.9+ (https://www.python.org/)
- **Docker** & **Docker Compose** (https://docker.com/)
- **PostgreSQL** 14+ or use Docker image
- **Redis** 7+ or use Docker image
- **Git** (https://git-scm.com/)

### Quick Start (5 minutes)

1. **Clone the repository**
   ```bash
   git clone https://github.com/earnsmartly06-blip/earn-smartly-pro-ai.git
   cd earn-smartly-pro-ai
   ```

2. **Setup environment**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your API keys and config
   ```

3. **Start with Docker Compose**
   ```bash
   docker-compose up -d
   ```

4. **Access services**
   - **Frontend**: http://localhost:3000
   - **Backend API**: http://localhost:5000
   - **API Docs**: http://localhost:5000/api/docs
   - **AI Engine**: http://localhost:8000
   - **PostgreSQL**: localhost:5432
   - **Redis**: localhost:6379
   - **RabbitMQ**: http://localhost:15672

### Manual Setup (for development)

1. **Install dependencies**
   ```bash
   # Root
   npm install
   
   # Backend
   cd backend && npm install
   
   # Frontend
   cd ../frontend && npm install
   
   # AI Engine
   cd ../ai-engine && pip install -r requirements.txt
   ```

2. **Setup databases**
   ```bash
   # Run migrations
   cd backend
   npm run db:migrate
   npm run db:seed
   ```

3. **Start development servers**
   ```bash
   # In separate terminals
   npm run dev:backend   # Backend on :5000
   npm run dev:frontend  # Frontend on :3000
   npm run dev:ai       # AI Engine on :8000
   ```

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────┐
│         Client Layer (Web & Mobile)             │
│    React Dashboard | React Native Mobile       │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│    API Gateway (Express.js + Authentication)   │
│         Rate Limiting | CORS | Security        │
└────────────────────┬────────────────────────────┘
                     │
    ┌────────────────┼────────────────┐
    │                │                │
┌───▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
│ Backend  │  │ AI Engine   │  │ Voice Svc  │
│ Services │  │ (Python)    │  │ (Twilio)   │
└───┬─────┘  └──────┬──────┘  └─────┬──────┘
    │                │                │
┌───▼────┬──────┬───▼────────┬────┬──▼──────┐
│ PostgreSQL │ Redis │ MongoDB  │RabbitMQ│Twilio│
│ (Primary)  │(Cache)│(Analytics)       │(VoIP)│
└────────────┴──────┴──────────┴────┴───────┘
```

---

## 📚 Documentation

Complete documentation available in the `/docs` folder:

- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System design and components
- **[API_SPECIFICATION.md](docs/API_SPECIFICATION.md)** - REST API endpoints
- **[DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md)** - Database design
- **[DEPLOYMENT.md](docs/DEPLOYMENT.md)** - Deployment instructions
- **[SECURITY.md](docs/SECURITY.md)** - Security guidelines
- **[VOICE_ENGINE.md](docs/VOICE_ENGINE.md)** - Voice integration setup
- **[AI_FEATURES.md](docs/AI_FEATURES.md)** - AI capabilities

---

## 🔐 Security Features

✅ **Authentication**: JWT + OAuth 2.0 (Google, WhatsApp)  
✅ **Encryption**: AES-256 for sensitive data at rest  
✅ **TLS/SSL**: HTTPS for all communications  
✅ **Rate Limiting**: Protect against brute force attacks  
✅ **Input Validation**: Sanitization and schema validation  
✅ **CORS**: Properly configured for security  
✅ **Audit Logging**: Track all user actions  
✅ **GDPR Compliant**: Data privacy and deletion  
✅ **API Keys**: Secure API key management  
✅ **Role-Based Access**: Admin, User, Manager roles  

---

## 💰 Pricing Plans

### 🟢 Basic Plan
- 1,000 calls/month
- Basic voice options
- Basic reports
- Email support
- **$9/month**

### 🟡 Pro Plan
- 10,000 calls/month
- AI voice & cloning
- WhatsApp follow-up
- Advanced analytics
- CRM integration
- Priority email support
- **$49/month**

### 🔴 Enterprise Plan
- Unlimited calls
- Voice clone technology
- API access
- CRM integration
- Dedicated support 24/7
- Custom features
- **Contact sales**

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards
- Follow ESLint configuration for JavaScript/TypeScript
- Use Prettier for code formatting
- Write unit tests for new features
- Update documentation as needed

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support & Community

- **Documentation**: [/docs](docs/)
- **Issues**: [GitHub Issues](https://github.com/earnsmartly06-blip/earn-smartly-pro-ai/issues)
- **Discussions**: [GitHub Discussions](https://github.com/earnsmartly06-blip/earn-smartly-pro-ai/discussions)
- **Email**: support@earnsmartly.com
- **Discord**: [Join community](#)

---

## 🎯 Roadmap

- [ ] **v0.1** - Infrastructure & CI/CD setup
- [ ] **v0.2** - Authentication system
- [ ] **v0.3** - Campaign management
- [ ] **v0.4** - Voice calling engine
- [ ] **v0.5** - WhatsApp integration
- [ ] **v0.6** - Analytics dashboard
- [ ] **v0.7** - AI features & ML models
- [ ] **v0.8** - CRM system
- [ ] **v0.9** - Mobile app
- [ ] **v1.0** - Production release

---

## 🙏 Acknowledgments

Built with ❤️ for businesses and marketers who want to scale their communication.

---

**EARN SMARTLY PRO AI**  
*"Link to Content in Seconds"* 🚀

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-v18+-success)
![Python](https://img.shields.io/badge/python-3.9+-blue)
