# RAG SaaS Platform

<div align="center">
  <img alt="RAG-SaaS Logo" src="./assets/banner.png" width="80%">
</div>

<p align="center">
  <strong>A comprehensive SaaS solution for Retrieval-Augmented Generation (RAG) and AI-powered applications.</strong>
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#%EF%B8%8F-tech-stack">Tech Stack</a> ·
  <a href="#-getting-started">Getting Started</a> ·
  <a href="#-docker-compose-deployment">Deployment</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center">
  <a href="https://github.com/your-org/rag-saas-platform/stargazers">
    <img src="https://img.shields.io/github/stars/your-org/rag-saas-platform?style=social" alt="GitHub Stars">
  </a>
  <a href="https://github.com/your-org/rag-saas-platform/network/members">
    <img src="https://img.shields.io/github/forks/your-org/rag-saas-platform?style=social" alt="GitHub Forks">
  </a>
  <a href="https://github.com/your-org/rag-saas-platform/issues">
    <img src="https://img.shields.io/github/issues/your-org/rag-saas-platform" alt="GitHub Issues">
  </a>
  <a href="https://github.com/your-org/rag-saas-platform/pulls">
    <img src="https://img.shields.io/github/issues-pr/your-org/rag-saas-platform" alt="GitHub Pull Requests">
  </a>
</p>

## 🌟 Features

### Core Functionality
- 🔐 **Secure Authentication** - JWT-based user authentication with refresh tokens
- 💬 **Chat History Tracking** - Persistent conversation management
- 🧠 **Multiple RAG Configurations** - Flexible RAG pipeline options
- 📊 **Admin Dashboard** - Comprehensive management interface
- 🗄️ **Cloud Storage Integration** - AWS S3 support for document storage
- 🐳 **Containerized Deployment** - Docker and Docker Compose ready

### RAG Capabilities
- **Basic RAG** - Standard retrieval-augmented generation
- **Advanced RAG** - Enhanced retrieval strategies
- **Agentic RAG** - Autonomous agent-based interactions
- **Multi-modal Support** - Text, PDF, and document processing

### Admin Features
- 📥 **Data Ingestion** - Bulk document processing and indexing
- 📊 **Analytics Dashboard** - Usage metrics and performance monitoring
- 👁️ **Observability** - Real-time system monitoring with Arize Phoenix
- 🔄 **Configuration Management** - Dynamic RAG pipeline switching
- 👥 **User Management** - Admin controls for user access and permissions

## 🛠️ Tech Stack

### Backend
- **FastAPI** - High-performance Python web framework
- **LlamaIndex** - RAG pipeline orchestration and management
- **MongoDB** - Primary database and document storage
- **Qdrant** - Vector database for similarity search
- **Arize Phoenix** - Observability and monitoring platform

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **Radix UI** - Accessible component library
- **Framer Motion** - Smooth animations and transitions

### Infrastructure
- **Docker** - Containerization
- **AWS S3** - Cloud storage for documents
- **MongoDB Atlas** - Managed database service
- **Qdrant Cloud** - Managed vector database

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- Python 3.11+
- Docker and Docker Compose
- MongoDB instance
- Qdrant vector database
- OpenAI API key

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/derick-scottt/nexus-rag-platform.git
   cd rag-saas-platform
   ```

2. **Environment Setup:**
   
   Create environment files for both frontend and backend:

   **Frontend (.env.local):**
   ```env
   NEXT_PUBLIC_SERVER_URL=http://localhost:8000
   NEXT_PUBLIC_CHAT_API=http://localhost:8000/api/chat
   ```

   **Backend (.env):**
   ```env
   # Model Configuration
   MODEL_PROVIDER=openai
   MODEL=gpt-4o-mini
   EMBEDDING_MODEL=text-embedding-3-small
   EMBEDDING_DIM=1536
   
   # API Keys
   OPENAI_API_KEY=your_openai_api_key
   
   # Database Configuration
   MONGODB_URI=mongodb://localhost:27017
   MONGODB_NAME=ragsaas
   QDRANT_URL=http://localhost:6333
   QDRANT_COLLECTION=documents
   
   # Authentication
   JWT_SECRET_KEY=your_jwt_secret
   JWT_REFRESH_SECRET_KEY=your_refresh_secret
   ADMIN_EMAIL=admin@yourcompany.com
   ADMIN_PASSWORD=your_admin_password
   
   # Application Settings
   APP_HOST=0.0.0.0
   APP_PORT=8000
   SYSTEM_PROMPT=You are a helpful AI assistant.
   ```

3. **Docker Compose Deployment:**
   ```bash
   docker compose up -d
   ```

4. **Development Mode:**
   
   **Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   
   **Backend:**
   ```bash
   cd backend
   pip install -e .
   python main.py
   ```

## 🐳 Docker Deployment

### Using Docker Compose

The easiest way to deploy the entire platform:

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f
```

### Manual Docker Setup

1. **Build the backend image:**
   ```bash
   cd backend
   docker build -t rag-saas-backend .
   ```

2. **Run with environment variables:**
   ```bash
   docker run -p 8000:8000 --env-file .env rag-saas-backend
   ```

## 📋 Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API key for LLM access | `sk-...` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017` |
| `QDRANT_URL` | Qdrant vector database URL | `http://localhost:6333` |
| `JWT_SECRET_KEY` | Secret for JWT token signing | `your-secret-key` |
| `ADMIN_EMAIL` | Admin user email | `admin@yourcompany.com` |
| `ADMIN_PASSWORD` | Admin user password | `secure-password` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `AWS_ACCESS_KEY_ID` | AWS S3 access key | - |
| `AWS_SECRET_ACCESS_KEY` | AWS S3 secret key | - |
| `BUCKET_NAME` | S3 bucket name | - |
| `ARIZE_PHOENIX_ENDPOINT` | Phoenix observability endpoint | - |

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Next.js       │    │   FastAPI       │    │   MongoDB       │
│   Frontend      │◄──►│   Backend       │◄──►│   Database      │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │   Qdrant        │
                       │   Vector DB     │
                       └─────────────────┘
```

## 🔧 Configuration

### RAG Pipeline Configuration

The platform supports multiple RAG configurations through the admin dashboard:

1. **Basic RAG** - Standard retrieval and generation
2. **Advanced RAG** - Enhanced retrieval with reranking
3. **Agentic RAG** - Autonomous agent-based interactions

### Document Processing

Supported formats:
- PDF documents
- Text files (.txt)
- Word documents (.docx)
- Excel spreadsheets (.xlsx)

## 📊 Monitoring & Observability

- **Arize Phoenix Integration** - Real-time RAG performance monitoring
- **Usage Analytics** - User interaction tracking
- **Error Logging** - Comprehensive error tracking and reporting
- **Performance Metrics** - Response time and throughput monitoring

## 🛡️ Security

- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - bcrypt password encryption
- **CORS Configuration** - Configurable cross-origin policies
- **Input Validation** - Pydantic-based request validation
- **Rate Limiting** - API rate limiting for abuse prevention

## 🚀 Roadmap

### Completed ✅
- [x] Basic RAG implementation
- [x] User authentication system
- [x] Admin dashboard
- [x] Docker containerization
- [x] AWS S3 integration
- [x] Observability with Arize Phoenix

### In Progress 🚧
- [ ] Advanced RAG configurations
- [ ] Multi-tenant support
- [ ] API rate limiting
- [ ] Enhanced security features

### Planned 📋
- [ ] Agentic RAG implementation
- [ ] Multi-modal document support
- [ ] Advanced analytics dashboard
- [ ] Custom model integration
- [ ] Enterprise SSO support
- [ ] Advanced caching strategies

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests: `npm test` and `python -m pytest`
5. Commit your changes: `git commit -m 'Add amazing feature'`
6. Push to the branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

Built with the following amazing technologies:

- [LlamaIndex](https://www.llamaindex.ai/) - RAG orchestration framework
- [FastAPI](https://fastapi.tiangolo.com/) - Modern Python web framework
- [Next.js](https://nextjs.org/) - React framework
- [MongoDB](https://www.mongodb.com/) - Document database
- [Qdrant](https://qdrant.tech/) - Vector database
- [Arize Phoenix](https://docs.arize.com/phoenix) - Observability platform
