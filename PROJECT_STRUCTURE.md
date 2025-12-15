# Liberated Mobility - Project Structure

## Overview
This project implements a microservices-based sustainable transport platform with containerized deployment.

## Directory Structure

```
/
├── README.md                          # Project documentation
├── PROJECT_STRUCTURE.md               # This file
├── Makefile                          # Cross-platform development commands
├── .gitignore                        # Git ignore rules
├── docker-compose.yml                # Production Docker Compose
├── docker-compose.dev.yml            # Development Docker Compose override
│
├── frontend/                         # React TypeScript frontend
│   ├── package.json                  # Node.js dependencies
│   ├── tsconfig.json                 # TypeScript configuration
│   ├── vite.config.ts                # Vite build configuration
│   ├── vitest.config.ts              # Vitest test configuration
│   ├── Dockerfile                    # Frontend container build
│   ├── nginx.conf                    # Nginx configuration for production
│   ├── public/
│   │   └── index.html               # HTML template
│   └── src/
│       ├── main.tsx                 # Application entry point (Vite convention)
│       ├── App.tsx                  # Main application component
│       ├── App.css                  # Application styles
│       ├── App.test.tsx             # Vitest unit tests
│       ├── setupTests.ts            # Test configuration
│       └── utils/
│           └── validation.test.ts   # Property-based tests with fast-check
│
├── backend/                          # Spring Boot Java backend
│   ├── pom.xml                      # Maven dependencies and build config
│   ├── Dockerfile                   # Backend container build
│   └── src/
│       ├── main/
│       │   ├── java/com/liberatedmobility/
│       │   │   ├── LiberatedMobilityApplication.java     # Main application
│       │   │   ├── config/
│       │   │   │   └── RedisConfig.java                  # Redis configuration
│       │   │   └── controller/
│       │   │       └── HealthController.java             # Health check endpoints
│       │   └── resources/
│       │       └── application.yml                       # Application configuration
│       └── test/
│           └── java/com/liberatedmobility/
│               ├── LiberatedMobilityApplicationTests.java     # Integration tests
│               └── util/
│                   └── ValidationUtilsProperties.java         # jqwik property tests
│
├── k8s/                             # Kubernetes deployment manifests
│   ├── namespace.yaml               # Kubernetes namespace
│   ├── mongodb-deployment.yaml      # MongoDB deployment and service
│   ├── redis-deployment.yaml        # Redis deployment and service
│   ├── backend-deployment.yaml      # Backend deployment, service, and HPA
│   └── frontend-deployment.yaml     # Frontend deployment, service, and HPA
│
└── scripts/                         # Deployment and setup scripts
    ├── deploy.sh                    # Kubernetes deployment script
    └── dev-setup.sh                 # Development environment setup
```

## Technology Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite with optimized bundling
- **Testing**: Vitest + React Testing Library
- **Property Testing**: fast-check with Vitest
- **Container**: Nginx for production serving

### Backend
- **Framework**: Spring Boot 3.2 with Java 17
- **Build Tool**: Maven
- **Testing**: JUnit 5 + Spring Boot Test
- **Property Testing**: jqwik
- **Container**: OpenJDK 17 runtime

### Infrastructure
- **Database**: MongoDB 7.0
- **Cache**: Redis 7.2
- **Containerization**: Docker with multi-stage builds
- **Orchestration**: Kubernetes with health checks and autoscaling
- **Development**: Docker Compose for local development

## Key Features Implemented

### Containerization ✅
- Multi-stage Docker builds for optimized production images
- Health checks for all services
- Non-root user security in containers
- Resource limits and requests defined

### Kubernetes Deployment ✅
- Namespace isolation
- Persistent volume claims for data storage
- Horizontal Pod Autoscaling (HPA)
- Rolling update strategy for zero-downtime deployments
- Service discovery and load balancing

### Testing Frameworks ✅
- **Frontend**: Vitest with fast-check for property-based testing
- **Backend**: JUnit 5 with jqwik for property-based testing
- Test configuration supports both unit and property-based tests
- Minimum 100 iterations configured for property tests

### Development Environment ✅
- Docker Compose for local development
- Hot reloading support for both frontend and backend
- Database and cache services included
- Cross-platform Makefile for common commands

### Health Monitoring ✅
- Spring Boot Actuator endpoints
- Custom health checks for MongoDB and Redis
- Kubernetes liveness and readiness probes
- Application metrics exposure

## Getting Started

1. **Prerequisites**: Docker, Docker Compose, Node.js (for local development)
2. **Development**: Run `make dev-up` or `docker-compose up -d`
3. **Testing**: Run `make test` for all tests
4. **Deployment**: Run `make deploy` for Kubernetes deployment

## Next Steps

This completes the project structure and containerization setup. The next tasks in the implementation plan will build upon this foundation to implement the core business logic for train journey planning, cycling route optimization, and car-sharing cost analysis.