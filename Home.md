# Welcome to FastAPI Template Wiki! 🚀

[![FastAPI](https://img.shields.io/badge/FastAPI-0.116+-00d8ff?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.12+-blue?style=flat&logo=python)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17+-blue?style=flat&logo=postgresql)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?style=flat&logo=docker)](https://www.docker.com/)
[![Clean Architecture](https://img.shields.io/badge/Clean-Architecture-green?style=flat)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

## 📖 About This Project

This FastAPI template is a **production-ready** web application starter built with **Clean Architecture** principles. It provides a solid foundation for building scalable, maintainable, and testable REST APIs.

### 🎯 Key Features

- **🏗️ Clean Architecture**: Proper separation of concerns with Domain, Application, and Infrastructure layers
- **⚡ FastAPI**: Modern, fast web framework with automatic API documentation
- **🗄️ PostgreSQL**: Robust relational database with SQLAlchemy ORM
- **🐳 Docker Ready**: Complete containerization with Docker Compose
- **📊 Observability**: Custom logging with trace IDs and request timing
- **🔒 Security**: Built-in authentication and authorization
- **🧪 Testing**: Unit and integration testing setup
- **📚 Documentation**: Auto-generated API docs with Swagger UI

---

## 🗺️ Wiki Navigation

### 🚀 Getting Started
- **[Quick Start Guide](Quick-Start-Guide)** - Get up and running in 5 minutes
- **[Installation](Installation)** - Detailed setup instructions
- **[Environment Setup](Environment-Setup)** - Configure your development environment
- **[Docker Setup](Docker-Setup)** - Run with Docker and Docker Compose

### 🏗️ Architecture & Design
- **[Clean Architecture Guide](Clean-Architecture-Guide)** - Understanding the project architecture
- **[Project Structure](Project-Structure)** - Directory layout and organization
- **[Design Patterns](Design-Patterns)** - Patterns used in the project
- **[Dependency Injection](Dependency-Injection)** - DI container and service registration

### 💻 Development
- **[API Development](API-Development)** - Creating new endpoints and routes
- **[Database Operations](Database-Operations)** - Working with SQLAlchemy and migrations
- **[Business Logic](Business-Logic)** - Implementing domain services and use cases
- **[Error Handling](Error-Handling)** - Exception handling and custom errors
- **[Validation](Validation)** - Request/response validation with Pydantic

### 🧪 Testing
- **[Testing Guide](Testing-Guide)** - Writing and running tests
- **[Unit Testing](Unit-Testing)** - Testing individual components
- **[Integration Testing](Integration-Testing)** - End-to-end testing
- **[Test Data](Test-Data)** - Fixtures and test database setup

### 🚀 Deployment
- **[Production Deployment](Production-Deployment)** - Deploy to production environments
- **[Docker Deployment](Docker-Deployment)** - Container-based deployment
- **[Environment Variables](Environment-Variables)** - Configuration management
- **[Monitoring](Monitoring)** - Logging, metrics, and health checks

### 📚 API Reference
- **[API Documentation](API-Documentation)** - Complete API reference
- **[Authentication](Authentication)** - JWT tokens and security
- **[Rate Limiting](Rate-Limiting)** - API rate limiting configuration
- **[CORS](CORS)** - Cross-Origin Resource Sharing setup

---

## ⚡ Quick Links

### 🔗 Essential Resources
- **[README.md](../README.md)** - Project overview and setup
- **[API Documentation](http://localhost:8000/docs)** - Live Swagger UI (when running)
- **[Contributing Guidelines](Contributing)** - How to contribute to the project
- **[Code of Conduct](Code-of-Conduct)** - Community guidelines

### 🛠️ Development Tools
- **[Code Quality](Code-Quality)** - Linting, formatting, and type checking
- **[Pre-commit Hooks](Pre-commit-Hooks)** - Automated code quality checks
- **[IDE Setup](IDE-Setup)** - Configure your development environment
- **[Debugging](Debugging)** - Debugging tips and techniques

### 📋 Reference
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Changelog](Changelog)** - Version history and changes
- **[Migration Guide](Migration-Guide)** - Upgrading between versions

---

## 🚀 Getting Started in 5 Minutes

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd fastapi-template
   ```

2. **Setup environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Run with Docker**
   ```bash
   docker-compose up -d
   ```

4. **Access the application**
   - API: http://localhost:8000
   - Docs: http://localhost:8000/docs
   - Health: http://localhost:8000/ping

**👉 [Full Setup Guide](Quick-Start-Guide)**

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────┐
│           Presentation Layer            │  ← FastAPI routes, middleware
│         (HTTP, REST API)                │
├─────────────────────────────────────────┤
│          Application Layer              │  ← Business logic, use cases
│       (Services, DTOs)                  │
├─────────────────────────────────────────┤
│            Domain Layer                 │  ← Core business rules
│    (Entities, Value Objects)           │
└─────────────────────────────────────────┘
         ↑
Infrastructure Layer (Database, External APIs)
```

**👉 [Learn more about Clean Architecture](Clean-Architecture-Guide)**

---

## 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| **Framework** | FastAPI 0.116+ |
| **Language** | Python 3.12+ |
| **Database** | PostgreSQL 17+ |
| **ORM** | SQLAlchemy 2.0 |
| **Migration** | Alembic |
| **Server** | Granian ASGI |
| **Container** | Docker & Docker Compose |
| **Validation** | Pydantic 2.0 |
| **Testing** | Pytest |
| **Code Quality** | Ruff, MyPy, Bandit |
| **Documentation** | Swagger UI, ReDoc |

---

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. **Read the guidelines**: [Contributing Guide](Contributing)
2. **Setup development environment**: [Development Setup](Development-Setup)
3. **Follow code standards**: [Code Quality Guide](Code-Quality)
4. **Write tests**: [Testing Guide](Testing-Guide)
5. **Submit a PR**: Follow our [PR Template](PR-Template)

---

## 📞 Support & Community

### 🆘 Need Help?
- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Discussions](../../discussions)** - Community discussions
- **[Issues](../../issues)** - Bug reports and feature requests

### 📬 Contact
- **Author**: Noloquideus
- **Email**: daniilmanukian@gmail.com
- **GitHub**: [@noloquideus](https://github.com/noloquideus)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](../LICENSE) file for details.

---

## ⭐ Show Your Support

If this project helped you, please consider:
- ⭐ **Starring the repository**
- 🐛 **Reporting bugs** in [Issues](../../issues)
- 💡 **Suggesting features** in [Discussions](../../discussions)
- 🤝 **Contributing** with [Pull Requests](../../pulls)
- 📢 **Sharing** with your network

---

<div align="center">

**Made with ❤️ by [Noloquideus](https://github.com/noloquideus)**

*Happy Coding! 🚀*

</div> 