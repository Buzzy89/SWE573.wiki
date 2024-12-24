# Installation Guide

## Prerequisites
- Node.js 21+
- Java 17
- PostgreSQL 15
- Google Cloud Account
- Docker (optional)

## Local Development Setup

### 1. Clone Repositories
```bash
# Clone Frontend
git clone https://github.com/Buzzy89/client.git
cd MysticalObjectEmporium-Frontend

# Clone Backend
git clone https://github.com/Buzzy89/SWE573.git
cd MysticalObjectEmporium-Backend
```

### 2. Backend Setup

#### Configure Database
```bash
# Start PostgreSQL using Docker
docker-compose -f docker-compose.dev.yml up -d
```

#### Configure Environment
Create `application-dev.properties` in `src/main/resources`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/db
spring.datasource.username=your_username
spring.datasource.password=your_password
jwt.secret=your_secret_key
jwt.expiration=86400000
```

#### Run Backend
```bash
cd mystricalObject
./mvnw spring-boot:run -Dspring.profiles.active=dev
```

### 3. Frontend Setup

#### Configure Environment
Create `.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

#### Install Dependencies and Run
```bash
npm install
npm run dev
```

## Docker Deployment

### 1. Build Images
```bash
# Build backend
docker build -t mystical-object-backend ./mystricalObject

# Build frontend
docker build -t mystical-object-frontend ./client
```

### 2. Run with Docker Compose
```bash
docker-compose up -d
```

## Google Cloud Deployment

### 1. Configure GCP
```bash
# Set project
gcloud config set project mysticalobjectemporium-444521

# Configure Docker
gcloud auth configure-docker
```

### 2. Deploy
```bash
# Run deployment script
./deploy-to-gcr.sh
```

## Troubleshooting

### Common Issues

1. **Database Connection**
   - Verify PostgreSQL is running
   - Check connection credentials
   - Ensure database exists

2. **JWT Token**
   - Verify secret key is set
   - Check token expiration

3. **Image Upload**
   - Configure GCS credentials
   - Check bucket permissions

### Health Checks
```bash
# Backend
curl http://localhost:8080/actuator/health

# Frontend
curl http://localhost:3000/api/health
``` 