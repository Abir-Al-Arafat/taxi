# SwiftRide Taxi Backend

Backend server for the SwiftRide taxi application - a complete ride-sharing platform managing users, drivers, bookings, payments, and real-time tracking.

## Project Overview

SwiftRide is a comprehensive ride-sharing platform that connects passengers with verified drivers for safe, reliable transportation services. The backend provides robust APIs for mobile and web applications, supporting real-time tracking, payment processing, and comprehensive user/driver management.

### Core Features
- **Ride Booking & Management**: Request rides, track progress, complete trips
- **Driver Management**: Driver registration, verification, location tracking
- **User Accounts**: Customer authentication, profiles, payment methods
- **Payments & Billing**: Multiple payment methods, fare calculation, wallet management
- **Real-Time Tracking**: Live GPS tracking, ride status updates
- **Ratings & Reviews**: Driver and passenger feedback system
- **Promotions & Discounts**: Voucher and promo code management
- **Notifications**: Real-time updates via push/SMS/email

## Tech Stack

### Core Framework
- **Runtime**: Node.js with TypeScript (v6.0.2)
- **Framework**: Express.js 5.2.1
- **Database**: MongoDB with Mongoose ODM 9.4.1
- **Real-Time**: Socket.IO 4.8.3
- **Authentication**: JWT (JSON Web Tokens)
- **Caching**: Redis 6.0.0
- **Queue Processing**: BullMQ 6.3.4

### Development Tools
- **Build**: TypeScript Compiler (tsc)
- **Dev Server**: tsx (TypeScript executor with watch mode)
- **API Docs**: Postman collection
- **CI/CD**: GitHub Actions
- **Container**: Docker + Docker Compose

### Infrastructure
- **API Versioning**: RESTful `/api/v1/*` endpoints
- **Error Handling**: Centralized AppError with HTTP status codes
- **Response Format**: Standardized JSON responses via ResponseBuilder
- **Architecture**: Service-oriented with Repository Pattern
- **Security**: Environment-based configuration, input validation

## Architecture Overview

### Layered Architecture Pattern
```
Client (Mobile/Web)
        ↓
   API Routes (/api/v1/*)
        ↓
   Controllers (HTTP handling)
        ↓
   Services (Business Logic)
        ↓
   Repositories (Data Access)
        ↓
   MongoDB (Persistence)
        ↓
   Redis (Caching/Sessions)
```

### Module Structure
The backend is organized into focused modules, each handling a specific business domain:

#### Implemented Core Modules
- **Core Infrastructure**: Error handling, response building, async processing
- **Configuration**: Environment variables, database connections
- **API Layer**: All route definitions and middleware

#### Future Modules (To Be Implemented)
- **Users**: Customer authentication, profiles, payment methods
- **Drivers**: Driver registration, verification, vehicle management
- **Rides**: Booking, tracking, completion, fare calculation
- **Payments**: Transaction processing, wallet management, billing
- **Ratings**: Feedback system, driver ratings
- **Promotions**: Vouchers, discounts, offers
- **Notifications**: Push, SMS, email notifications
- **Support**: Help desk, ticket system
- **Dashboard**: Admin analytics and monitoring

## Installation & Setup

### Prerequisites
- Node.js 18+ (for local development)
- Docker and Docker Compose (recommended)
- MongoDB (local or cloud)
- Redis (optional but recommended)

### Standard Node.js Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd taxi-backend
   ```

2. **Install dependencies**
   ```bash
   npm ci
   ```

3. **Set up environment variables**
   Create `.env` file from `.env.example` or set manually:
   ```bash
   cp .env.example .env
   ```

4. **Environment Variables Required**:
   ```bash
   # Database
   DATABASE_URL=mongodb+srv://username:password@cluster.mongodb.net/taxi

   # JWT Authentication
   JWT_ACCESS_SECRET=your_secret_key
   JWT_REFRESH_SECRET=your_refresh_secret_key
   JWT_ACCESS_EXPIRES_IN=7d
   JWT_REFRESH_EXPIRES_IN=7d

   # Email Configuration
   EMAIL_HOST_USER=your_email@gmail.com
   EMAIL_HOST_PASS=your_password

   # OTP Delivery
   OTP_DELIVERY_METHOD=email  # or 'sms'

   # Resala API (for SMS OTP)
   RESALA_TOKEN=your_resala_token
   RESALA_TEST_MODE=true

   # Redis
   REDIS_HOST=127.0.0.1
   REDIS_PORT=6379
   REDIS_PASSWORD=your_redis_password

   # Wallet & Pricing
   MINIMUM_WALLET_BALANCE=50
   RIDE_EXPIRATION_MINUTES=1
   ```

5. **Run the application**
   ```bash
   # Development with auto-restart on changes
   npm run dev

   # Production build
   npm run build
   npm start
   ```

### Docker Installation

1. **Build and run with Docker Compose**
   ```bash
   docker compose up --build
   ```

2. **Development with Docker**
   ```bash
   # Build the image
   docker build -t taxi-backend .

   # Run with Docker Compose
   docker compose up -d

   # View logs
   docker compose logs -f

   # Stop and remove
   docker compose down
   ```

3. **Docker Compose Configuration**
   The `docker-compose.yml` includes:
   - MongoDB and Redis services
   - Application service with shared volumes
   - Port mapping (5000:5000)
   - Environment variable injection

## API Documentation

### Base URL
All API endpoints are under `http://localhost:5000/api/v1`

### API Response Format

#### Success Response (2xx)
```json
{
  "success": true,
  "status": 200,
  "message": "Operation successful",
  "data": { ... }
}
```

#### Error Response
```json
{
  "success": false,
  "status": 404,
  "message": "Resource not found"
}
```

### Authentication
- **JWT Token**: Used for session management
- **Token Type**: Bearer
- **Auth Endpoints**: `/api/v1/auth/login`, `/api/v1/auth/logout`

### Common HTTP Status Codes

| Code | Description | Example |
|------|-------------|---------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input format |
| 401 | Unauthorized | Missing/invalid auth token |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Unique constraint violation |
| 422 | Unprocessable | Validation failed |
| 500 | Server Error | Internal server error |

### API Versioning

**Current Version**: v1

**URL Pattern**: `/api/v1/<resource>/<action>`

**Example Endpoints**:
- `GET /api/v1/users` - Get all users
- `POST /api/v1/users` - Create new user
- `GET /api/v1/users/:userId` - Get user by ID
- `PUT /api/v1/users/:userId` - Update user
- `DELETE /api/v1/users/:userId` - Delete user

**Future**: Support for multiple API versions simultaneously if needed

## CI/CD & Deployment

### Continuous Integration
The project uses GitHub Actions for automated testing and deployment.

### GitHub Actions Workflow
**File**: `.github/workflows/ci.yaml`

**Pipeline Stages**:
1. **Build & Test**
   - Checkout code
   - Setup Node.js 18
   - Install dependencies
   - Build TypeScript
   - Run tests

2. **Deployment**
   - Deploy to production on `main` branch push
   - Execute remote SSH commands on EC2 instance
   - Pull latest code, rebuild, restart services

### Deployment Process

#### Manual Deployment
```bash
# SSH into EC2 instance
cd ~/taxily/taxi
git pull origin main
docker compose down
docker compose up -d --build
docker image prune -f
```

#### Automated Deployment (GitHub Actions)
1. Push changes to `main` branch
2. GitHub Actions triggers CI/CD pipeline
3. Build verification in GitHub Runners
4. Remote SSH deployment to EC2
5. Database migrations (if any)
6. Zero-downtime application restart

### Monitoring & Debugging

#### Check Application Status
```bash
# View container logs
docker compose logs -f

# Check if running
docker compose ps

# Access application directly
curl http://localhost:5000/
```

#### Troubleshooting Common Issues

**Issue 1: Missing Build Flag**
- **Problem**: Docker Compose not rebuilding with new code
- **Solution**: Ensure `build: .` is present in `docker-compose.yml`
- **Manual Fix**:
  ```bash
  docker build -t taxi-backend:latest .
  docker compose down
  docker compose up -d
  ```

**Issue 2: Wrong Directory**
- **Problem**: Action executes in wrong directory
- **Solution**: Verify `cd ~/taxily/taxi` in deployment script
- **Manual Fix**:
  ```bash
  cd ~/taxily/taxi
  docker compose up -d --build
  ```

**Issue 3: Node Not Found**
- **Problem**: Application running without Node.js
- **Solution**: Application runs inside Docker container
- **Fix**: Execute Node commands inside container:
  ```bash
  docker exec -it taxi-backend node -v
  ```

## Environment Setup Scripts

### Quick Development Setup
```bash
# Create .env from example
cp .env.example .env

# Install dependencies
npm ci

# Start development server with auto-restart
npm run dev
```

### Production Deployment
```bash
# Build for production
npm run build

# Run with Node
node dist/server.js
```

### Database Migration
```bash
# If you have MongoDB migrations, run them before deployment
# Example with mongodump/mongorestore
mongorestore --db taxi --collection users
```

## Development Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with auto-restart |
| `npm run build` | Compile TypeScript to JavaScript |
| `npm start` | Run compiled application |
| `npm test` | Run tests (placeholder) |

## Project Structure

```
/g/WORK/taxi/taxi
├── src/
│   ├── app.ts                    # Express app setup & middleware
│   ├── server.ts                # Application entry point
│   ├── config/                  # Configuration modules
│   │   ├── env.ts               # Environment variables
│   │   └── database.ts         # Database connection
│   ├── constants/              # Application constants
│   │   ├── statusCodes.ts      # HTTP status codes
│   │   └── upload.constants.ts # Upload limits
│   ├── core/                   # Core utilities
│   │   ├── errors/             # Custom errors
│   │   └── utils/              # Response builder, async handler
│   ├── middlewares/           # Express middleware
│   ├── modules/               # Application modules
│   │   ├── auth/              # Authentication
│   │   ├── user/             # User management
│   │   ├── ride/             # Ride management
│   │   └── ... (more modules) │
│   ├── repositories/          # Data access layer
│   │   └── base.repository.ts # Base repository
│   ├── routes/               # API route definitions
│   └── shared/               # Shared utilities
├── dist/                      # Compiled JavaScript (generated)
├── .ai/                      # AI context documentation
├── .env                      # Environment variables (gitignored)
├── .dockerignore            # Docker ignore rules
├── docker-compose.yml       # Docker configuration
├── Dockerfile               # Docker build configuration
├── package.json             # Project metadata
├── package-lock.json        # Dependencies
├── README.md                # This document
└── tsconfig.json            # TypeScript configuration
```

## Key Features Documentation

### Real-Time Location Tracking
The system supports real-time driver location tracking for ride coordination.

#### How It Works
- **Socket Service**: Core WebSocket management in `src/shared/services/socket.service.ts`
- **Message Module**: Business logic in `src/modules/message/`
- **Authentication**: JWT-based socket connections
- **Rooms**: Users/drivers join specific ride rooms

#### Testing WebSocket
```bash
# Driver connects and sends location
# Rider receives real-time updates
# Postman setup available in guides/real_time_location.md
```

### Messaging System
Comprehensive messaging system for rider-driver communication.

#### Features
- Private messaging between users
- Ride-specific message rooms
- Real-time delivery
- Message history

### Error Handling
Centralized error handling with consistent response formats.

#### Key Components
- **AppError**: Custom error class with HTTP status codes
- **ResponseBuilder**: Standardized API responses
- **asyncHandler**: Async error catching middleware
- **Global Error Handler**: Consistent error responses

### Validation
Request validation at controller level.

#### Validation Rules
- Required field validation
- Format validation (email, phone)
- Business rule validation
- Custom validation functions

## Module Development Guide

### Adding New Modules
Follow this checklist for new features:

#### Step 1: Create Module
```bash
# Create module directory
src/modules/<module-name>/
# Structure:
src/modules/<module-name>/
├── <module>.controller.ts
├── <module>.service.ts
├── <module>.repository.ts
├── <module>.route.ts
├── <module>.schema.ts
└── <module>.types.ts
```

#### Step 2: Mount Routes
Update `src/routes/index.ts` to include new module.

#### Step 3: Test
Test endpoints using Postman or curl.

### Code Quality Guidelines

#### Naming Conventions
- **Files**: `module.route.ts`, `module.controller.ts`, etc.
- **Functions**: camelCase (`getUserById`)
- **Classes**: PascalCase (`UserService`)
- **Variables**: camelCase (`userId`, `isActive`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_RIDE_DISTANCE`)

#### Architecture Rules
- Service layer for business logic only
- Repository layer for data access only
- Controllers for HTTP concerns only
- Use `asyncHandler` for all async route handlers
- Validate input in controllers before calling services
- Throw `AppError` with appropriate HTTP status codes

## Performance & Scalability

### Database Optimization
- Use `.lean()` for read-only queries
- Specify fields to return (projections)
- Implement pagination from day 1
- Use indexes on frequently queried fields
- Population only when necessary

### Caching Strategy
- Redis for frequently accessed data
- Cache user sessions
- Rate limiting via Redis
- Implement message queues for async tasks

### Future Enhancements
- Microservices architecture
- API Gateway for routing
- Load balancing
- Database sharding for scale
- Monitoring and alerting

## Monitoring & Maintenance

### Health Checks
```bash
# Health check endpoint
curl http://localhost:5000/

# Container status
docker compose ps

# Application logs
docker compose logs taxi-backend
```

### Backup & Recovery
```bash
# MongoDB backup
mongodump --db taxi --out backup/

# Restore backup
mongorestore --db taxi backup/taxi/
```

### Security Best Practices
- Environment-based configuration
- No credentials in code
- Input validation and sanitization
- HTTPS in production
- Rate limiting
- CORS configuration

## Getting Help

### Documentation
- **Architecture**: `.ai/project-overview.md`
- **Rules**: `.ai/backend-rules.md`
- **API Design**: `.ai/api-patterns.md`
- **Database**: `.ai/database-patterns.md`
- **Error Handling**: `.ai/error-handling.md`
- **Implementation Guide**: `.ai/feature-implementation-guide.md`

### Development Resources
- **Module Reference**: `.ai/examples/golden-module/`
- **Code Examples**: In-code JSDoc and comments
- **Troubleshooting**: `guides/cicd_pipeline_guide.md`

### Support
For issues and questions:
1. Check existing documentation
2. Review code for configuration errors
3. Check Docker logs for runtime issues
4. Verify environment variables
5. Test API endpoints manually

## Contributing

### Development Workflow
1. **Fork** the repository
2. **Create** feature branch (`git checkout -b feature-name`)
3. **Commit** changes (`git commit -m "description"`)
4. **Push** to branch (`git push origin feature-name`)
5. **Create** Pull Request

### Code Review Process
- Follow project architecture rules
- Ensure consistent code style
- Add tests for new functionality
- Update documentation when needed
- Review for security and performance implications

### Commit Message Guidelines
```
feat: add ride booking functionality
fix: resolve payment timeout issue
docs: update API documentation
chore: update dependencies
```

## License
ISC License ( ISC-licensed software )

## Acknowledgments
- Built with Node.js, TypeScript, Express.js
- MongoDB for data persistence
- Docker for containerization
- Redis for caching and sessions
- Socket.IO for real-time communication
- JWT for authentication

## Project Status
**Current Stage**: Foundation Complete
- Core infrastructure implemented
- API framework ready
- Module structure established
- Documentation comprehensive

**Next Steps**:
- Implement Users module
- Add Drivers module  
- Complete Rides module
- Build Payments module
- Add Real-time features
- Deploy to production

---

**Last Updated**: December 2026
**Documentation**: Complete `.ai/` folder with comprehensive guides
**Support**: GitHub Issues for bug reports and feature requests