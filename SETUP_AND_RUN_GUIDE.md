# 🏥 Hospital Appointment System - Complete Setup & Run Guide

---

## 📋 Prerequisites Check (Step 1)

Before running the application, ensure you have the following installed:

### ✅ Required Software

1. **Docker** (v20.10+)
   - [Download Docker Desktop](https://www.docker.com/products/docker-desktop)
   - For Windows: Includes Docker & Docker Compose
   - Verify: Open PowerShell and run:
   ```powershell
   docker --version
   docker-compose --version
   ```

2. **Node.js** (v18+) - Optional (only needed for local development without Docker)
   - [Download Node.js](https://nodejs.org/)
   - Verify: 
   ```powershell
   node --version
   npm --version
   ```

3. **Git** (for cloning repository)
   - [Download Git](https://git-scm.com/)
   - Verify:
   ```powershell
   git --version
   ```

### ✅ System Requirements
- **RAM**: Minimum 4GB (8GB recommended)
- **Disk Space**: 5GB free
- **Ports Available**: 3000, 5101, 5102, 5103, 27017 (not in use)

---

## 🔽 Clone Repository (Step 2)

### Option A: If you already have the project (Skip this step)
```powershell
# Your project is already at:
# c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main
```

### Option B: Clone from GitHub
```powershell
# Open PowerShell and navigate to desired location
cd C:\Projects

# Clone the repository
git clone https://github.com/Navadeep1981/hospital-appointment-system.git

# Navigate into project
cd hospital-appointment-system

# Verify structure
dir
```

---

## 🚀 Run Application with Docker Compose (Step 3)

### Method 1: Docker Compose (RECOMMENDED - Simplest)

**This starts all 5 services at once: MongoDB, Auth Service, Doctor Service, Appointment Service, and Frontend**

```powershell
# Navigate to project root directory
cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"

# Start all services
docker-compose up -d

# Wait 15-20 seconds for services to be ready
Start-Sleep -Seconds 20

# Verify all containers are running
docker-compose ps
```

**Expected Output:**
```
CONTAINER ID   IMAGE                COMMAND                STATUS              PORTS
abc123...      mongo:latest         "docker-entrypoint"    Up 15 seconds       27017/tcp
def456...      auth_service         "node server.js"       Up 10 seconds       0.0.0.0:5101->5001/tcp
ghi789...      doctor_service       "node server.js"       Up 10 seconds       0.0.0.0:5102->5002/tcp
jkl012...      appointment_service  "node server.js"       Up 10 seconds       0.0.0.0:5103->5003/tcp
mno345...      frontend             "serve -s ."           Up 5 seconds        0.0.0.0:3000->3000/tcp
```

---

## ✅ Verify All Services Are Running (Step 4)

### Check Container Status
```powershell
# List running containers
docker-compose ps

# View logs for all services
docker-compose logs -f

# View logs for specific service
docker-compose logs auth_service
docker-compose logs doctor_service
docker-compose logs appointment_service
```

### Test Each Service with API Calls

Open **PowerShell** and run these commands:

#### 1️⃣ Test Auth Service (Port 5101)
```powershell
# Test connection
curl -Method GET http://localhost:5101/api/auth/users

# Expected output:
# {"message":"Auth service is running fine ✅"}
```

#### 2️⃣ Test Doctor Service (Port 5102)
```powershell
# Get all doctors
curl -Method GET http://localhost:5102/api/doctors

# Expected output:
# [{"_id":"1","name":"Dr. John Smith","specialization":"Cardiologist"}, ...]
```

#### 3️⃣ Test Appointment Service (Port 5103)
```powershell
# Get all appointments
curl -Method GET http://localhost:5103/api/appointments

# Expected output (initially empty array):
# []
```

#### 4️⃣ Test Frontend (Port 3000)
```powershell
# Open browser
Start-Process "http://localhost:3000"
```

---

## 🌐 Access Application in Browser (Step 5)

### Frontend URLs

| Page | URL |
|------|-----|
| **Home** | http://localhost:3000 |
| **Register** | http://localhost:3000/register.html |
| **Login** | http://localhost:3000/login.html |
| **Book Appointment** | http://localhost:3000/book.html |
| **My Appointments** | http://localhost:3000/appointments.html |

---

## 👤 Test User Workflow

### Step 1: Register New User
1. Open http://localhost:3000/register.html
2. Fill in form:
   - **Name**: John Doe
   - **Email**: john@hospital.com
   - **Password**: password123
   - **Role**: Patient
3. Click **Register**
4. You should see: ✅ "Registration successful! You can now log in."

### Step 2: Login
1. Open http://localhost:3000/login.html
2. Enter credentials:
   - **Email**: john@hospital.com
   - **Password**: password123
3. Click **Login**
4. You should see: ✅ "Login successful!"
5. Redirected to booking page

### Step 3: Book Appointment
1. On http://localhost:3000/book.html
2. Select:
   - **Doctor**: Dr. John Smith (Cardiologist)
   - **Date**: 2025-11-15
   - **Time Slot**: 10:00 AM
3. Click **Book Appointment**
4. You should see: ✅ "Appointment booked successfully!"

### Step 4: View Appointments
1. Open http://localhost:3000/appointments.html
2. Your booked appointment should appear in the list

---

## 🔴 Stop All Services

When you want to stop everything:

```powershell
# Stop all running containers
docker-compose down

# Stop containers and remove volumes (clean reset)
docker-compose down -v

# Expected output:
# Stopping frontend ...
# Stopping appointment_service ...
# Stopping doctor_service ...
# Stopping auth_service ...
# Stopping hospital_mongo ...
# Removing ...
```

---

## 🔄 Restart Services

If services stop unexpectedly:

```powershell
# Restart all services
docker-compose restart

# Restart specific service
docker-compose restart auth_service

# Rebuild and restart (if code changed)
docker-compose up -d --build
```

---

## 📝 Useful Docker Commands

```powershell
# View all images
docker images

# Remove specific container
docker rm container_name

# Remove specific image
docker rmi image_name

# Clean up unused resources
docker system prune -a

# View container logs (real-time)
docker logs -f container_id

# Execute command inside container
docker exec -it container_name sh
```

---

## 🛠️ Local Development (Without Docker)

If you want to run services locally without Docker:

### Terminal 1: Start MongoDB
```powershell
# Install MongoDB Community Edition (if not installed)
# Or use Docker just for MongoDB:
docker run -p 27017:27017 mongo:latest
```

### Terminal 2: Start Auth Service
```powershell
cd backend\auth-service
npm install
npm start
# Runs on http://localhost:5001
```

### Terminal 3: Start Doctor Service
```powershell
cd backend\doctor-service
npm install
npm start
# Runs on http://localhost:5002
```

### Terminal 4: Start Appointment Service
```powershell
cd backend\appointment-service
npm install
npm start
# Runs on http://localhost:5003
```

### Terminal 5: Start Frontend
```powershell
# Update js/config.js to use http://localhost:5001 instead of 5101
# Then in project root:
npm install -g serve
serve -s . -l 3000
# Runs on http://localhost:3000
```

---

## 🐛 Troubleshooting

### ❌ "Port already in use"
```powershell
# Find process using port
netstat -ano | findstr :3000

# Kill process (replace PID with actual number)
taskkill /PID <PID> /F

# Or change ports in docker-compose.yml
```

### ❌ "Cannot connect to Docker daemon"
```powershell
# Docker Desktop not running - Start Docker Desktop application
# Or check Docker service
Get-Service docker
```

### ❌ "Containers failing to start"
```powershell
# Check logs
docker-compose logs

# Rebuild containers
docker-compose down
docker system prune -a
docker-compose up -d --build
```

### ❌ "MongoDB connection failed"
```powershell
# Ensure MongoDB container is running
docker-compose ps

# Restart MongoDB
docker-compose restart mongo

# Check MongoDB logs
docker-compose logs mongo
```

### ❌ "Frontend not loading"
```powershell
# Clear browser cache (Ctrl+Shift+Delete)
# Hard refresh (Ctrl+Shift+R)

# Check frontend logs
docker-compose logs frontend
```

---

## 📊 Service Port Mapping

| Service | Internal Port | External Port | Access URL |
|---------|---------------|---------------|-----------|
| Frontend | 3000 | 3000 | http://localhost:3000 |
| Auth Service | 5001 | 5101 | http://localhost:5101 |
| Doctor Service | 5002 | 5102 | http://localhost:5102 |
| Appointment Service | 5003 | 5103 | http://localhost:5103 |
| MongoDB | 27017 | 27017 | localhost:27017 |

---

## 🎯 Quick Start Checklist

- [ ] Docker Desktop installed and running
- [ ] Project folder opened in PowerShell
- [ ] Run `docker-compose up -d`
- [ ] Wait 20 seconds for services to start
- [ ] Verify with `docker-compose ps`
- [ ] Open http://localhost:3000 in browser
- [ ] Register a new account
- [ ] Login
- [ ] Book an appointment
- [ ] View appointments

---

## 📞 Need Help?

If stuck, try these commands in order:

```powershell
# 1. Check if Docker is running
docker ps

# 2. Check service status
docker-compose ps

# 3. View all logs
docker-compose logs

# 4. Stop and clean
docker-compose down -v

# 5. Start fresh
docker-compose up -d

# 6. Wait and check again
Start-Sleep -Seconds 20
docker-compose ps
```

---

## ✨ You're All Set!

Your Hospital Appointment System is now running! 🎉

- **Frontend**: http://localhost:3000
- **Microservices**: Running in background containers
- **Database**: MongoDB with persistent storage

Enjoy using the system! 🏥

