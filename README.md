# ajay-portfolio

AI-powered personal portfolio using React, Java Spring Boot and GCP

# Ajay Kattimani — Personal Portfolio

A production-oriented, full-stack personal portfolio application
built using React, Java Spring Boot, PostgreSQL, Spring AI,
and Google Cloud Platform.

The application showcases professional experience, technical
skills, software projects, and career information through a
modern, responsive interface.

## Project Overview

This project is designed to demonstrate practical software
engineering skills, including:

- Full-stack application development
- RESTful API design
- Backend architecture using Spring Boot
- Relational database design using PostgreSQL
- Secure application development
- AI integration using Spring AI and Vertex AI
- Containerization using Docker
- CI/CD automation using GitHub Actions
- Cloud deployment using GCP

## Technology Stack

### Frontend

- React.js
- JavaScript
- Tailwind CSS
- React Router
- Axios

### Backend

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Bean Validation
- Maven

### Database

- PostgreSQL
- Flyway
- pgvector (planned for AI integration)

### AI

- Spring AI
- Vertex AI Gemini
- Retrieval-Augmented Generation (RAG)

### Cloud and DevOps

- Google Cloud Platform
- Docker
- GitHub Actions
- Terraform

## Architecture

The application follows a modular monolith architecture.

The React frontend communicates with the Spring Boot backend
through versioned REST APIs.

The backend manages business logic and persistence through
Spring Data JPA and PostgreSQL.

AI capabilities will be introduced as a separate backend
module using Spring AI.

Production deployment is planned using Google Cloud Platform.

See `docs/architecture/` for architecture documentation.

## Repository Structure

```text
ajay-portfolio/
├── frontend/
├── backend/
├── infrastructure/
│   ├── docker/
│   └── terraform/
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   └── design/
├── .github/
│   └── workflows/
├── .gitignore
└── README.md
```

## Development Environment

Required software:

- JDK 21
- Maven 3.9+
- Node.js
- npm
- PostgreSQL
- Git
- Docker

## Development Status

Current phase: Repository and development environment setup.

Implementation will proceed incrementally:

1. Architecture and documentation
2. GitHub and project initialization
3. Frontend development
4. Backend development
5. Database integration
6. Frontend and backend integration
7. Security and testing
8. AI integration
9. Docker and CI/CD
10. GCP deployment

## Engineering Practices

- Clean architecture and separation of concerns
- SOLID principles
- REST API conventions
- Input validation
- Centralized exception handling
- Automated testing
- Secure configuration management
- Meaningful Git commits
- Documentation of architectural decisions

## Author

**Ajay Kattimani**

- GitHub: https://github.com/aajaybk
- LinkedIn: https://www.linkedin.com/in/ajay-kattimani-9a4b53202

## License

License to be determined before public release.
