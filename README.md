# Todo Application - Full Stack

A full-stack todo management application featuring a Next.js frontend and FastAPI backend with JWT authentication and secure task management.

## Project Structure

```
todo-app/
├── frontend/                 # Next.js 16+ frontend application
│   ├── app/                  # App Router pages
│   ├── components/           # React components
│   ├── lib/                  # API client and types
│   └── public/               # Static assets
├── backend/                  # FastAPI backend application
│   ├── models/               # SQLModel database models
│   ├── routes/               # API route definitions
│   ├── utils/                # Utility functions
│   └── db.py                 # Database configuration
├── vercel.json              # Vercel deployment configuration
└── VERCEL_DEPLOYMENT.md     # Detailed Vercel deployment guide
```

## Features

### Frontend (Next.js)
- Clean, professional dashboard UI
- Task management with completion status
- Daily progress tracking
- Responsive design for desktop and tablet
- JWT-based authentication
- Empty state handling

### Backend (FastAPI)
- JWT-secured authentication
- Task CRUD operations
- SQLModel with SQLite database
- CORS support for frontend integration
- Comprehensive error handling
- Health check endpoints

## Technologies Used

### Frontend
- Next.js 16+ (App Router)
- TypeScript
- Tailwind CSS
- React Server Components

### Backend
- FastAPI
- SQLModel
- SQLite (development) / PostgreSQL (production)
- JWT Authentication
- Python 3.8+

## Local Development

### Prerequisites
- Node.js 18+ for frontend
- Python 3.8+ for backend
- npm or yarn package manager

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at http://localhost:3000

### Backend Setup
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

The backend API will be available at http://localhost:8000

### Environment Variables

#### Frontend (.env.local in frontend directory)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

#### Backend (.env in backend directory)
```env
BETTER_AUTH_SECRET=your-super-secret-jwt-key-here-make-it-long-and-random
DATABASE_URL=sqlite:///./todo.db
```

## Kubernetes Deployment

### Prerequisites
- Docker Desktop (with Kubernetes enabled) or Docker Engine
- Minikube
- kubectl
- Helm 3
- Git

### Deployment Steps

#### 1. Start Minikube Cluster
```bash
minikube start
```

#### 2. Build Docker Images
First, build the Docker images for the frontend and backend services:

For the frontend:
```bash
cd frontend
docker build -t todo-frontend:latest .
cd ..
```

For the backend:
```bash
cd backend
docker build -t todo-backend:latest .
cd ..
```

#### 3. Load Images into Minikube
```bash
minikube image load todo-frontend:latest
minikube image load todo-backend:latest
```

#### 4. Deploy Using Helm
Navigate to the Helm charts directory and install the main chart:

```bash
cd helm/todo-chatbot-main-chart
helm install todo-chatbot . --set frontend.image.tag=latest --set backend.image.tag=latest
```

#### 5. Verify Deployment
Check that all pods are running:

```bash
kubectl get pods
```

Check that services are available:

```bash
kubectl get services
```

#### 6. Access the Application
Get the frontend service URL:

```bash
minikube service todo-chatbot-frontend-chart-service --url
```

Or use the tunnel command to access the service:

```bash
minikube tunnel
```

Then access the frontend at the NodePort displayed in the services list.

### Configuration
Sensitive information like API keys should be stored in Kubernetes secrets:

```bash
kubectl create secret generic chatbot-secrets \
  --from-literal=COHERE_API_KEY=<your-api-key>
```

## Deployment

### Frontend Deployment on Vercel

Detailed instructions for deploying the frontend on Vercel are available in [VERCEL_DEPLOYMENT.md](./VERCEL_DEPLOYMENT.md).

### Backend Deployment

The backend needs to be deployed separately from the frontend. Recommended platforms:
- Render
- Railway
- AWS
- Google Cloud Platform
- DigitalOcean

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Tasks
- `GET /api/tasks` - Get all tasks for current user
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/{id}` - Update a task
- `DELETE /api/tasks/{id}` - Delete a task

## Testing

### Frontend Tests
```bash
cd frontend
npm run test
```

### Backend Tests
```bash
cd backend
python -m pytest
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.