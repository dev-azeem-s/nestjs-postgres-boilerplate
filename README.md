# NestJS Boilerplate

A professional, production-ready NestJS boilerplate with PostgreSQL, TypeORM, JWT Authentication, and best practices.

## Features

- ✅ **NestJS** - Progressive Node.js framework
- ✅ **TypeScript** - Type-safe development
- ✅ **PostgreSQL** - Robust relational database
- ✅ **TypeORM** - Powerful ORM with migrations support
- ✅ **JWT Authentication** - Secure token-based authentication
- ✅ **Passport Strategies** - JWT and Local strategies
- ✅ **Guards** - JWT Auth Guard and Roles Guard
- ✅ **Middleware** - Logger middleware
- ✅ **Validation** - Class-validator and class-transformer
- ✅ **Environment Configuration** - ConfigModule with .env support
- ✅ **Exception Filters** - Global exception handling
- ✅ **Interceptors** - Response transformation
- ✅ **Decorators** - Custom decorators (Public, CurrentUser, Roles)
- ✅ **Swagger/OpenAPI** - Interactive API documentation
- ✅ **Proper Folder Structure** - Organized and scalable architecture

## Project Structure

```
src/
├── common/                 # Shared utilities
│   ├── decorators/        # Custom decorators
│   ├── dto/               # Shared DTOs
│   ├── filters/           # Exception filters
│   ├── interceptors/      # Response interceptors
│   └── interfaces/        # TypeScript interfaces
├── config/                # Configuration files
│   ├── database.config.ts # TypeORM configuration
│   └── typeorm.config.ts  # Migration configuration
├── database/
│   └── migrations/        # Database migrations
├── entities/              # Database entities (all tables schema)
│   └── user.entity.ts     # User entity
├── guards/                # Authentication & Authorization guards
├── middleware/            # Custom middleware
├── modules/               # Feature modules
│   ├── auth/             # Authentication module
│   │   ├── dto/          # Auth DTOs
│   │   ├── guards/       # Auth guards
│   │   ├── strategies/   # Passport strategies
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── auth.module.ts
│   └── user/             # User module
│       ├── dto/          # User DTOs
│       ├── user.controller.ts
│       ├── user.service.ts
│       └── user.module.ts
├── app.module.ts          # Root module
└── main.ts                # Application entry point
```

## Prerequisites

- Node.js (v18 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

## Installation

1. **Clone or navigate to the project directory**

```bash
cd "Nestjs Boiler Plate"
```

2. **Install dependencies**

```bash
npm install
```

3. **Set up environment variables**

Copy `.env.example` to `.env` and update the values:

```bash
cp .env.example .env
```

Edit `.env` file with your database credentials:

```env
NODE_ENV=development
PORT=3000
APP_NAME=NestJS Boilerplate

DB_TYPE=postgres
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_DATABASE=nestjs_boilerplate
DB_SYNCHRONIZE=false
DB_LOGGING=true

JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

CORS_ORIGIN=http://localhost:3000
```

4. **Create PostgreSQL database**

```bash
createdb nestjs_boilerplate
```

Or using psql:

```sql
CREATE DATABASE nestjs_boilerplate;
```

5. **Run migrations**

```bash
npm run migration:run
```

## Running the Application

### Development

```bash
npm run start:dev
```

The application will be available at `http://localhost:3000/api`

### Production

```bash
npm run build
npm run start:prod
```

## Swagger API Documentation

After starting the application, access the Swagger UI at:

**http://localhost:3000/api/docs**

### Features:
- ✅ Interactive API testing interface
- ✅ JWT Bearer token authentication support
- ✅ Complete request/response schemas
- ✅ Try it out functionality for all endpoints
- ✅ Organized by tags (Auth, Users, Health)

### Using Swagger:
1. Start the application: `npm run start:dev`
2. Open browser: `http://localhost:3000/api/docs`
3. For protected endpoints:
   - First, use `/api/auth/login` or `/api/auth/register` to get a token
   - Click "Authorize" button at the top
   - Enter: `Bearer YOUR_ACCESS_TOKEN`
   - Now you can test protected endpoints

## API Endpoints

### Public Endpoints

- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/health` - Health check

### Protected Endpoints (Require JWT Token)

- `GET /api/users` - Get all users
- `GET /api/users/me` - Get current user profile
- `GET /api/users/:id` - Get user by ID
- `POST /api/users` - Create user (admin)
- `PATCH /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

## Authentication

### Register

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "firstName": "John",
    "lastName": "Doe"
  }'
```

### Login

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

### Using the Token

```bash
curl -X GET http://localhost:3000/api/users/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Database Migrations

### Generate Migration

```bash
npm run migration:generate -- src/database/migrations/MigrationName
```

### Run Migrations

```bash
npm run migration:run
```

### Revert Migration

```bash
npm run migration:revert
```

## Available Scripts

- `npm run build` - Build the application
- `npm run start` - Start the application
- `npm run start:dev` - Start in development mode with watch
- `npm run start:prod` - Start in production mode
- `npm run lint` - Run ESLint
- `npm run format` - Format code with Prettier
- `npm run test` - Run unit tests
- `npm run test:e2e` - Run end-to-end tests
- `npm run migration:generate` - Generate a new migration
- `npm run migration:run` - Run pending migrations
- `npm run migration:revert` - Revert the last migration

## Key Features Explained

### Guards

- **JwtAuthGuard**: Protects routes requiring authentication
- **RolesGuard**: Protects routes based on user roles

### Decorators

- `@Public()`: Marks a route as public (bypasses JWT guard)
- `@CurrentUser()`: Injects the current authenticated user
- `@Roles('admin', 'user')`: Restricts access to specific roles

### Middleware

- **LoggerMiddleware**: Logs all HTTP requests with method, URL, status, and duration

### Exception Handling

- Global exception filter catches and formats all exceptions
- Consistent error response format

### Response Transformation

- Global interceptor transforms all responses to a consistent format

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment (development/production) | development |
| `PORT` | Server port | 3000 |
| `DB_HOST` | PostgreSQL host | localhost |
| `DB_PORT` | PostgreSQL port | 5432 |
| `DB_USERNAME` | Database username | postgres |
| `DB_PASSWORD` | Database password | - |
| `DB_DATABASE` | Database name | nestjs_boilerplate |
| `JWT_SECRET` | JWT secret key | - |
| `JWT_EXPIRES_IN` | JWT expiration time | 7d |

## Security Best Practices

1. **Never commit `.env` file** - It's already in `.gitignore`
2. **Use strong JWT secrets** - Generate a random string for production
3. **Keep dependencies updated** - Regularly run `npm audit`
4. **Use HTTPS in production** - Always use SSL/TLS
5. **Validate all inputs** - DTOs with class-validator ensure data validation

## Contributing

1. Create a feature branch
2. Make your changes
3. Run tests and linting
4. Submit a pull request

## License

MIT

## Support

For issues and questions, please open an issue on the repository.

---

**Happy Coding! 🚀**

