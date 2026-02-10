# Todo Web Application

A full-stack web application that allows multiple users to manage their personal todo lists with secure authentication and data isolation.

## Architecture Overview

This application follows a microservice-like architecture with clear separation of concerns:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────┐
│   Frontend      │───▶│    Backend       │───▶│   Neon PostgreSQL   │
│   (Next.js)     │    │   (FastAPI)      │    │                     │
└─────────────────┘    └──────────────────┘    └─────────────────────┘
                              │
                       ┌──────────────────┐
                       │   Auth Service   │
                       │  (Better Auth)   │
                       └──────────────────┘
```

## Features

- User registration and authentication with JWT tokens
- Secure todo management (create, read, update, delete)
- Multi-user data isolation
- Responsive web interface
- Serverless-ready architecture

## Tech Stack

### Frontend
- Next.js 16+ with App Router
- React 18+
- Tailwind CSS for styling
- Axios for HTTP requests

### Backend
- Python 3.10+
- FastAPI
- Uvicorn ASGI server
- Pydantic for data validation

### Authentication
- Better Auth
- JWT tokens
- Secure password hashing with bcrypt

### Database
- Neon Serverless PostgreSQL
- SQLModel ORM

## Setup Instructions

### Prerequisites

- Node.js 18+ for the frontend
- Python 3.10+ for the backend
- PostgreSQL database (Neon recommended)

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd skills/Frontend-builder
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file with the following content:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
```

4. Run the development server:
```bash
npm run dev
```

The frontend will be available at http://localhost:3000

### Backend Setup

1. Navigate to the backend directory:
```bash
cd skills/backend-core
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file with the following content:
```env
DATABASE_URL=postgresql://username:password@localhost/dbname
JWT_SECRET=your-super-secret-jwt-key-here-change-in-production
ALLOWED_ORIGINS=["http://localhost:3000", "http://127.0.0.1:3000"]
BETTER_AUTH_SECRET=your-better-auth-secret
```

5. Run the development server:
```bash
python main.py
```

The backend API will be available at http://localhost:8000

### Database Setup

1. Navigate to the database directory:
```bash
cd skills/database-skill
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up your Neon PostgreSQL database and update the DATABASE_URL in your backend .env file.

4. Run the database initialization:
```bash
python -c "from database import create_db_and_tables; create_db_and_tables()"
```

## API Endpoints

### Authentication
- `POST /auth/register` - Register a new user
- `POST /auth/login` - Authenticate user and return JWT

### Todo Management
- `GET /api/v1/todos/` - Retrieve authenticated user's todos
- `POST /api/v1/todos/` - Create new todo for authenticated user
- `PUT /api/v1/todos/{id}` - Update specific todo for authenticated user
- `DELETE /api/v1/todos/{id}` - Delete specific todo for authenticated user

## Security Features

- JWT-based authentication for all API requests
- Passwords stored securely with bcrypt hashing
- User data isolation - users can only access their own todos
- Input validation and sanitization
- CORS configured for secure cross-origin requests

## Environment Variables

### Frontend (.env.local)
- `NEXT_PUBLIC_API_URL` - Backend API URL
- `NEXTAUTH_URL` - NextAuth base URL
- `NEXTAUTH_SECRET` - Secret for NextAuth

### Backend (.env)
- `DATABASE_URL` - PostgreSQL database connection string
- `JWT_SECRET` - Secret key for JWT token signing
- `ALLOWED_ORIGINS` - Origins allowed for CORS
- `BETTER_AUTH_SECRET` - Secret for Better Auth

## Running the Application

1. Start the backend server
2. Start the frontend server
3. Access the application at http://localhost:3000
4. Register a new account or log in with an existing one
5. Start managing your todos!

## Development

This project uses Spec-Driven Development with Claude Code and Spec-Kit Plus. All features are documented in the `specs/todo-app/` directory.

### Project Structure
- `specs/` - Feature specifications, plans, and tasks
- `skills/` - Individual components (auth, backend, database, frontend)
- `history/` - Prompt history records and architecture decision records
- `.specify/` - Spec-Kit Plus configuration and templates

## Testing

TODO: Add testing instructions once test suites are implemented.

## Deployment

TODO: Add deployment instructions for production environments."# Phase-2-002" 
"# Phase-2-002" 
