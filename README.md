# Smart Navigation System

A production-ready navigation platform with real-time location tracking, route optimization, traffic-aware routing, and AI-powered recommendations.

## Features

- **Interactive Map**: Zoom, pan, marker placement, route visualization with Mapbox GL
- **Route Planning**: Calculate fastest, shortest, and eco-friendly routes
- **Real-Time Tracking**: Live vehicle location updates via WebSocket
- **Traffic Management**: Simulate and broadcast traffic events with automatic rerouting
- **Weather Integration**: Weather alerts and weather-aware route recommendations
- **AI Modules**: ETA prediction and route scoring with ML models
- **Analytics Dashboard**: System-wide metrics and user trip statistics
- **User Management**: JWT authentication, role-based access control (Admin/Driver/User)
- **Dark Mode**: Light and dark theme support

## Architecture

### Technology Stack

**Frontend:**
- React 18 + TypeScript
- Vite (build tool)
- Tailwind CSS (styling)
- Zustand (state management)
- React Query (data fetching)
- Mapbox GL JS (mapping)
- Socket.io-client (real-time updates)

**Backend:**
- Node.js + Express + TypeScript
- PostgreSQL with PostGIS (geospatial data)
- Socket.io (WebSocket real-time communication)
- JWT (authentication)
- Redis (caching & sessions)

**AI Service:**
- Python + FastAPI
- XGBoost/RandomForest (model inference)
- Route scoring and ETA prediction

**DevOps:**
- Docker & Docker Compose (local development)
- Kubernetes (production)
- GitHub Actions (CI/CD)

## Quick Start

### Prerequisites

- Docker & Docker Compose (recommended)
- or Node.js 18+, Python 3.11+, PostgreSQL 15+

### Local Development with Docker

```bash
# Clone repository
git clone <repo_url>
cd project_root

# Start all services
docker-compose up --build

# Services ready at:
# Frontend: http://localhost:5173
# Backend: http://localhost:4000
# AI Service: http://localhost:8000
```

### Database Initialization

Migrations run automatically. To initialize manually:

```bash
# Inside container or locally
psql postgres://postgres:postgres@localhost:5432/smartnav < backend/db/migrations/001_initial_schema.sql
```

### Test the Application

1. **Register**: http://localhost:5173 → Register with email/password
2. **Login**: Use registered credentials
3. **Create Route**: Enter start/end points, click "Create Route"
4. **Track Vehicle**: Add vehicle, update location in real-time
5. **Admin Dashboard**: Login as admin to see system analytics

## Project Structure

```
project_root/
├── frontend/                 # React + Vite app
│   ├── src/
│   │   ├── api/            # API client services
│   │   ├── store/          # Zustand stores (auth, routes)
│   │   ├── App.tsx         # Main component
│   │   └── styles.css      # Global styles
│   ├── package.json
│   ├── vite.config.ts
│   └── Dockerfile
│
├── backend/                  # Express API server
│   ├── src/
│   │   ├── auth/           # JWT, middleware, auth routes
│   │   ├── routes/         # API endpoints (auth, routes, traffic, vehicles, analytics)
│   │   ├── realtime/       # Socket.io server
│   │   ├── db/             # Database queries and migrations
│   │   ├── app.ts          # Express app
│   │   ├── config.ts       # Configuration
│   │   └── index.ts        # Server entry point
│   ├── db/migrations/
│   │   └── 001_initial_schema.sql
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
│
├── ai/                      # Python AI service
│   ├── main.py             # FastAPI application
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/
│   ├── database-schema.md  # Database design
│   ├── API.md              # API documentation
│   └── DEPLOYMENT.md       # Deployment guide
│
└── docker-compose.yml      # Local dev orchestration
```

## API Endpoints

### Auth
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh access token
- `POST /api/auth/logout` - Logout user

### Routes
- `GET /api/routes` - Get user's routes
- `POST /api/routes/calculate` - Calculate new route
- `POST /api/routes/:routeId/reroute` - Recalculate route

### Traffic
- `GET /api/traffic` - Get active traffic events
- `POST /api/traffic/events` - Create traffic event (admin)
- `PATCH /api/traffic/events/:eventId` - Update event status

### Vehicles
- `GET /api/vehicles` - Get user's vehicles
- `POST /api/vehicles` - Create vehicle
- `POST /api/vehicles/:vehicleId/location` - Update location
- `GET /api/vehicles/:vehicleId/history` - Get location history

### Analytics
- `GET /api/analytics/dashboard` - System analytics (admin)
- `GET /api/analytics/user` - User trip analytics

### AI Service
- `POST /score` - Score a route
- `POST /predict_eta` - Predict ETA
- `GET /metrics` - Model performance metrics

Full API documentation: [docs/API.md](docs/API.md)

## WebSocket Events

Connect with auth token:
```javascript
const socket = io("ws://localhost:4000", {
  auth: { token: "jwt_token" }
});

// Subscribe to location updates
socket.emit('location:subscribe', ['vehicle_id_1', 'vehicle_id_2']);

// Listen for updates
socket.on('location:update', (data) => {
  console.log('Vehicle location:', data);
});

socket.on('traffic:update', (data) => {
  console.log('Traffic alert:', data);
});
```

## Development Guide

### Backend Development

```bash
cd backend

# Install dependencies
npm install

# Development mode
npm run dev

# Build for production
npm run build

# Lint & format
npm run lint
npm run format
```

### Frontend Development

```bash
cd frontend

# Install dependencies
npm install

# Development mode
npm run dev

# Build for production
npm run build

# Lint & format
npm run lint
npm run format
```

### AI Service Development

```bash
cd ai

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run development server
python main.py
```

## Database

### Connection String

```
postgres://postgres:postgres@localhost:5432/smartnav
```

### PostGIS Extensions

- `uuid-ossp` - UUID generation
- `postgis` - Geospatial data types and functions

### Key Tables

- `users` - User accounts with roles
- `vehicles` - Vehicle metadata and current location
- `routes` - Route plans with analysis
- `trips` - Executed trips history
- `locations` - Vehicle GPS telemetry stream
- `traffic_events` - Active traffic incidents
- `weather_events` - Weather alerts

## Testing

```bash
# Backend tests (unit & integration)
cd backend && npm test

# Frontend tests
cd frontend && npm test

# All tests
npm run test:all
```

## Deployment

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for:
- Local development setup
- Azure Container Instances deployment
- Kubernetes deployment
- CI/CD with GitHub Actions
- Security best practices
- Performance optimization
- Monitoring setup

### Quick Deploy to Azure

```bash
# Build images
docker build -t smartnav-backend:latest ./backend
docker build -t smartnav-frontend:latest ./frontend
docker build -t smartnav-ai:latest ./ai

# Push to registry
az acr login --name <registry>
docker push <registry>.azurecr.io/smartnav-backend:latest
docker push <registry>.azurecr.io/smartnav-frontend:latest
docker push <registry>.azurecr.io/smartnav-ai:latest

# Deploy using Kubernetes or App Service
# See DEPLOYMENT.md for detailed steps
```

## Configuration

### Environment Variables

**Backend (.env):**
```
NODE_ENV=development
PORT=4000
DATABASE_URL=postgres://postgres:postgres@localhost:5432/smartnav
REDIS_URL=redis://redis:6379
JWT_SECRET=your_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
ACCESS_TOKEN_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
```

**Frontend (.env.local):**
```
VITE_API_BASE_URL=http://localhost:4000
```

## Performance Considerations

- **Database**: PostGIS spatial indexes on geometry columns
- **Caching**: Redis for session storage and token blacklisting
- **API**: Rate limiting (200 req/min per IP)
- **Streaming**: Location telemetry uses batched WebSocket updates
- **Analytics**: Aggregated metrics with time-series partitioning

## Security

- JWT token-based authentication
- Password hashing with bcrypt
- CORS enabled for frontend domain only
- Helmet middleware for security headers
- Input validation with Zod schemas
- Rate limiting on all endpoints
- SQL injection prevention via parameterized queries

## Known Limitations

- Traffic simulation is mock data (integrate real traffic feed)
- Weather data is simulated (integrate weather API)
- Route calculations use mock distances (integrate Mapbox Directions API)
- AI models use simulated scoring (train on real fleet data)
- Single container PostgreSQL (use managed database for production)

## Future Enhancements

- [ ] Mapbox Directions API integration
- [ ] Real OpenWeatherMap integration
- [ ] Fleet management dashboard
- [ ] Mobile native apps (React Native)
- [ ] Multi-language support
- [ ] Advanced analytics (heatmaps, trend analysis)
- [ ] Machine learning model improvements
- [ ] Predictive maintenance alerts
- [ ] Integration with traffic feeds (HERE, TomTom)
- [ ] Cost optimization engine

## Contributing

1. Create feature branch: `git checkout -b feature/amazing-feature`
2. Commit changes: `git commit -m 'Add amazing feature'`
3. Push to branch: `git push origin feature/amazing-feature`
4. Open Pull Request

## License

MIT License - see LICENSE file

## Support

For issues, questions, or suggestions:
- Create an issue on GitHub
- Contact: support@smartnavigation.dev
- Documentation: [docs/](docs/)

## Authors

- **Architecture & AI**: Senior Software Architect
- **Backend**: Full-Stack Developer
- **Frontend**: UI/UX Designer & Frontend Engineer
- **GIS & Mapping**: GIS Engineer

---

**Last Updated**: June 13, 2026  
**Version**: 0.1.0 (Alpha)
