# 🚀 Smart Navigation System - START HERE

Welcome! This guide will get you up and running in 5 minutes.

## Prerequisites Check

Ensure you have **one** of these setups:

### Option A: Docker (Easiest) ✅ Recommended
- Docker Desktop installed
- That's it! Everything else runs in containers

### Option B: Manual Setup
- Node.js 18+
- Python 3.11+
- PostgreSQL 15+ with PostGIS
- Redis

---

## Quick Start - Docker Mode

### Step 1: Clone & Navigate
```bash
git clone <repo_url>
cd project_root
```

### Step 2: Start Services
```bash
docker-compose up --build
```

Wait for all services to be ready (~1 minute):
```
✓ postgres ready
✓ redis ready
✓ backend ready
✓ frontend ready
✓ ai service ready
```

### Step 3: Access Application
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:4000
- **AI Service**: http://localhost:8000

### Step 4: Test It!
1. Go to http://localhost:5173
2. Click "Register"
3. Enter email: `test@example.com`, password: `password123`
4. Click "Sign In" (or register first)
5. You're in! Dashboard shows empty state initially

---

## Quick Start - Manual Setup

### Step 1: Backend Setup
```bash
cd backend

# Copy environment template
cp .env.example .env

# Install dependencies
npm install

# Start development server
npm run dev

# Should output: "Smart Navigation backend listening on http://localhost:4000"
```

### Step 2: Frontend Setup (new terminal)
```bash
cd frontend

# Install dependencies  
npm install

# Start dev server
npm run dev

# Should output: "VITE ... ready in X ms"
```

### Step 3: AI Service Setup (new terminal)
```bash
cd ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start service
python main.py

# Should output: "Uvicorn running on http://0.0.0.0:8000"
```

### Step 4: Database Setup (new terminal)
```bash
# Create database
createdb smartnav

# Run migrations
psql smartnav < backend/db/migrations/001_initial_schema.sql

# Verify
psql smartnav -c "SELECT version();"
```

### Step 5: Access Application
- Frontend: http://localhost:5173
- Backend: http://localhost:4000
- AI: http://localhost:8000

---

## Test the System

### API Test
```bash
# Register user
curl -X POST http://localhost:4000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123",
    "role": "user"
  }'

# Should return: { user, accessToken, refreshToken }
```

### Health Check
```bash
# Backend health
curl http://localhost:4000/health

# AI health
curl http://localhost:8000/health

# Database connectivity
psql -h localhost -U postgres -d smartnav -c "SELECT 1"
```

---

## Common Tasks

### View Database
```bash
# Connect to database
psql -h localhost -U postgres -d smartnav

# List tables
\dt

# Check users
SELECT id, email, role FROM users;

# Exit
\q
```

### View Backend Logs
```bash
# If using Docker
docker-compose logs backend

# If running locally
# Check your terminal where npm run dev is running
```

### View Frontend Logs
```bash
# Check browser console
# Press F12 → Console tab
```

### Restart Services
```bash
# Docker - restart all
docker-compose restart

# Docker - restart one
docker-compose restart backend

# Manual - stop then restart each terminal
# Ctrl+C to stop, then re-run npm run dev or python main.py
```

### Clear Data (Reset Database)
```bash
# Docker
docker-compose down        # Stops & removes containers
docker-compose up --build  # Fresh start

# Manual
dropdb smartnav
createdb smartnav
psql smartnav < backend/db/migrations/001_initial_schema.sql
```

---

## Project Structure at a Glance

```
project_root/
├── README.md              ← Overview & features
├── docs/
│   ├── API.md            ← All API endpoints & examples
│   ├── DEPLOYMENT.md     ← How to deploy
│   ├── HANDOFF.md        ← Developer handoff guide
│   └── database-schema.md ← Database design
├── backend/              ← Express.js API
├── frontend/             ← React app
└── ai/                   ← Python AI service
```

---

## File You Need Most

| Task | Read This |
|------|-----------|
| "How do I call an API?" | [docs/API.md](docs/API.md) |
| "How do I deploy to Azure?" | [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) |
| "What's the database schema?" | [docs/database-schema.md](docs/database-schema.md) |
| "What happens after I merge my code?" | [docs/HANDOFF.md](docs/HANDOFF.md) |
| "How do I use the authentication?" | [backend/src/routes/auth.ts](backend/src/routes/auth.ts) |
| "How do I add real-time updates?" | [backend/src/realtime/socket.ts](backend/src/realtime/socket.ts) |

---

## Useful Commands

```bash
# Format code
npm run format

# Lint code
npm run lint

# Build for production
npm run build

# Run tests
npm test

# View running containers
docker ps

# View all environment variables
docker compose config

# Shell into a container
docker exec -it smartnav_backend sh
```

---

## Troubleshooting

### "Port already in use"
```bash
# Kill process using port (e.g., 4000)
lsof -i :4000          # Mac/Linux
netstat -ano | findstr :4000  # Windows
kill -9 <PID>          # Mac/Linux
taskkill /PID <PID>    # Windows
```

### "Connection refused" (database)
```bash
# Check if PostgreSQL is running
docker ps  # Should see postgres container

# Or manually:
brew services start postgresql  # Mac
sudo systemctl start postgresql # Linux
```

### "Module not found"
```bash
cd backend
npm install

cd ../frontend
npm install

cd ../ai
pip install -r requirements.txt
```

### Docker won't start
```bash
# Clean up
docker-compose down
docker system prune -a

# Rebuild
docker-compose up --build
```

---

## Next Steps After Setup

1. ✅ **System is running** - Verify all services work
2. 📖 **Read [docs/API.md](docs/API.md)** - Understand API structure
3. 🔍 **Test an endpoint** - Use curl or Postman
4. 💻 **Make a small change** - Edit a frontend component or backend route
5. 🚀 **Deploy locally** - Test Docker setup
6. 📚 **Read [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** - Learn production setup

---

## Architecture Birds-Eye View

```
┌─────────────────────────────────────────┐
│ Frontend (React + Vite)                 │
│ http://localhost:5173                   │
└──────────────┬──────────────────────────┘
               │
       ┌───────┼───────┐
       │               │
   REST API      WebSocket
       │               │
┌──────v─────────────────v──────┐
│ Backend (Express + Node.js)    │
│ http://localhost:4000          │
│                                │
│ ├─ Auth (JWT tokens)           │
│ ├─ Routes (path planning)      │
│ ├─ Traffic (live events)       │
│ ├─ Vehicles (GPS tracking)     │
│ └─ Analytics (dashboards)      │
└──────┬──────┬──────┬─────────┘
       │      │      │
       │      │      └─────────────┐
       │      │                    │
    HTTP   HTTP              WebSocket
       │      │                    │
┌──────v─┐ ┌──v──────┐ ┌──────────v──────┐
│  AI    │ │Database │ │   Redis Cache   │
│ Service│ │  (SQL)  │ │   & Sessions    │
└────────┘ └─────────┘ └─────────────────┘
```

---

## Questions?

- **API Documentation**: See [docs/API.md](docs/API.md) for all endpoints
- **How-To Guides**: Check relevant file in [docs/](docs/) folder
- **Code Examples**: Look at test files in `backend/` and `frontend/`
- **Architecture Details**: Review [README.md](README.md)

---

**You're ready to go! 🎉**

Start with `docker-compose up --build` or follow manual setup above.

For questions, see the docs folder or README.md.

Happy coding!
