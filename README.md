# Liberated Mobility

A comprehensive web platform that enables users to access car-free transportation options including public transit planning and ticketing, bicycle route optimization with health benefits tracking, and car-sharing cost analysis.

## Architecture

- **Frontend**: React SPA with TypeScript and Vite
- **Backend**: Spring Boot application with Java 17
- **Database**: MongoDB for data persistence
- **Cache**: Redis for caching and API response optimization
- **Deployment**: Docker containers orchestrated with Kubernetes

## Technology Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development and optimized builds
- **Vitest** for unit testing
- **fast-check** for property-based testing
- **React Router** for navigation
- **React Testing Library** for component testing

### Backend
- **Spring Boot 3.2** with Java 17
- **Spring Data MongoDB** for database operations
- **Spring Data Redis** for caching
- **Spring Boot Actuator** for health checks and monitoring
- **JUnit 5** for unit testing
- **jqwik** for property-based testing
- **Testcontainers** for integration testing

### Infrastructure
- **Docker** for containerization
- **Kubernetes** for orchestration and scaling
- **MongoDB 7.0** for document storage
- **Redis 7.2** for caching
- **Nginx** for frontend serving and reverse proxy

## Development Setup

### Prerequisites
- Docker and Docker Compose
- Node.js 18+ (for local frontend development)
- Java 17+ (for local backend development)

### Quick Start with Docker
```bash
# Start all services
make dev-up

# Or manually
docker-compose up -d
```

Services will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- MongoDB: localhost:27017
- Redis: localhost:6379

### Local Development

#### Frontend Development
```bash
# Install dependencies
cd frontend && npm install

# Start development server with hot reload
npm run dev

# Run tests
npm test

# Run tests in watch mode
npm run test:watch
```

#### Backend Development
```bash
# Install dependencies
cd backend && ./mvnw.cmd dependency:resolve

# Start development server
./mvnw.cmd spring-boot:run

# Run tests
./mvnw.cmd test
```

### Available Make Commands
```bash
make help              # Show all available commands
make setup             # Install all dependencies
make dev-up            # Start Docker development environment
make dev-down          # Stop Docker development environment
make dev-frontend      # Start frontend development server
make dev-backend       # Start backend development server
make test              # Run all tests
make test-frontend     # Run frontend tests only
make test-backend      # Run backend tests only
make build             # Build Docker images
make deploy            # Deploy to Kubernetes
make clean             # Clean up Docker resources
```

## Testing Strategy

### Unit Testing
- **Frontend**: Vitest with React Testing Library for component testing
- **Backend**: JUnit 5 for service and controller testing

### Property-Based Testing
- **Frontend**: fast-check with Vitest for universal property validation
- **Backend**: jqwik for comprehensive property-based testing
- Each property test runs 100+ iterations with random data generation

### Integration Testing
- **Backend**: Testcontainers for database integration tests
- **API Testing**: End-to-end API testing with real database instances

## Build and Deployment

### Docker Images
```bash
# Build all images
make build

# Build individually
docker build -t liberated-mobility-frontend:latest ./frontend
docker build -t liberated-mobility-backend:latest ./backend
```

### Kubernetes Deployment
```bash
# Deploy to Kubernetes
kubectl apply -f k8s/

# Or use make command
make deploy
```

The Kubernetes deployment includes:
- Horizontal Pod Autoscaling (HPA)
- Rolling update strategy
- Health checks and readiness probes
- Resource limits and requests
- Persistent storage for MongoDB and Redis

### Health Checks
- **Frontend**: `/health` endpoint returns HTTP 200
- **Backend**: `/actuator/health` with detailed health information
- **Database**: MongoDB and Redis connectivity checks

## Development Features

### Vite Configuration
- Hot Module Replacement (HMR) for fast development
- Code splitting and tree shaking for optimized builds
- TypeScript support with strict type checking
- Proxy configuration for API calls during development

### Spring Boot Configuration
- Development profiles with auto-restart
- Actuator endpoints for monitoring
- MongoDB and Redis auto-configuration
- CORS configuration for frontend integration

### Docker Development
- Multi-stage builds for optimized production images
- Development overrides with volume mounting
- Health checks for all services
- Automatic dependency management