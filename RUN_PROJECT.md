# 🚀 HOW TO RUN THE PROJECT - STEP BY STEP

## ⏱️ This will take 5-10 minutes

---

## STEP 1️⃣: Check Prerequisites (2 minutes)

Open **PowerShell** and run these commands:

```powershell
# Check Docker is installed
docker --version

# Check Docker Compose is installed
docker-compose --version

# Check Git is installed
git --version
```

**Expected Output:**
```
Docker version 20.10.x, build xxxxx
Docker Compose version 2.x.x
git version 2.x.x
```

✅ **If all show versions, proceed to Step 2**
❌ **If any are missing, install from:**
   - Docker: https://www.docker.com/products/docker-desktop
   - Git: https://git-scm.com/

---

## STEP 2️⃣: Navigate to Project (30 seconds)

```powershell
# Navigate to your project folder
cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"

# Verify you're in the right place (should see docker-compose.yml)
dir docker-compose.yml
```

**Output should show:**
```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---           11/11/2025  XX:XX PM           xxx docker-compose.yml
```

✅ **If file exists, proceed to Step 3**

---

## STEP 3️⃣: Start All Services (2 minutes)

```powershell
# Start all 5 services (MongoDB, Auth, Doctor, Appointment, Frontend)
docker-compose up -d

# Output will show:
# Creating hospital_mongo ... done
# Creating auth_service ... done
# Creating doctor_service ... done
# Creating appointment_service ... done
# Creating frontend ... done
```

⏳ **Wait 15-20 seconds for services to fully start**

```powershell
Start-Sleep -Seconds 20
```

---

## STEP 4️⃣: Verify Services are Running (1 minute)

```powershell
# Check all containers are running
docker-compose ps
```

**Expected Output:**
```
CONTAINER ID   IMAGE                 COMMAND                STATUS           PORTS
xxxxx          mongo:latest          "docker-entrypoint"    Up 20 seconds    27017/tcp
xxxxx          auth_service          "node server.js"       Up 15 seconds    0.0.0.0:5101->5001/tcp
xxxxx          doctor_service        "node server.js"       Up 15 seconds    0.0.0.0:5102->5002/tcp
xxxxx          appointment_service   "node server.js"       Up 15 seconds    0.0.0.0:5103->5003/tcp
xxxxx          frontend              "serve -s ."           Up 10 seconds    0.0.0.0:3000->3000/tcp
```

✅ **All 5 containers showing "Up X seconds" = SUCCESS!**

---

## STEP 5️⃣: Test Services (1 minute)

Run these commands in PowerShell to test each service:

```powershell
# Test 1: Auth Service
curl http://localhost:5101/api/auth/users

# Test 2: Doctor Service
curl http://localhost:5102/api/doctors

# Test 3: Appointment Service
curl http://localhost:5103/api/appointments

# Test 4: Frontend
Start-Process "http://localhost:3000"
```

**Expected Results:**
- ✅ Auth Service returns: `{"message":"Auth service is running fine ✅"}`
- ✅ Doctor Service returns: `[{"_id":"1","name":"Dr. John Smith",...}]`
- ✅ Appointment Service returns: `[]` (empty array initially)
- ✅ Frontend opens in your browser

---

## STEP 6️⃣: Use the Application (3-5 minutes)

Now open http://localhost:3000 and:

### 🔐 Create Account
1. Click "Register"
2. Fill in:
   - **Name**: John Doe
   - **Email**: john@test.com
   - **Password**: password123
   - **Role**: Patient
3. Click **Register**

### 🔑 Login
1. Click "Login"
2. Enter:
   - **Email**: john@test.com
   - **Password**: password123
3. Click **Login**
4. You'll be redirected to booking page

### 📅 Book Appointment
1. Select **Doctor**: Dr. John Smith (Cardiologist)
2. Select **Date**: Any future date (e.g., 2025-11-15)
3. Select **Time Slot**: 10:00 AM
4. Click **Book Appointment**
5. See confirmation message ✅

### 📋 View Appointments
1. Click "My Appointments" in navbar
2. See your booked appointment in the list

---

## 🎉 YOU'RE DONE!

Your Hospital Appointment System is **RUNNING**! 

| Service | URL |
|---------|-----|
| 🌐 Frontend | http://localhost:3000 |
| 🔐 Auth Service | http://localhost:5101 |
| 👨‍⚕️ Doctor Service | http://localhost:5102 |
| 📅 Appointment Service | http://localhost:5103 |
| 🗄️ MongoDB | localhost:27017 |

---

## 🛑 STOP Everything When Done

```powershell
# Stop all services
docker-compose down

# Output:
# Stopping frontend ...
# Stopping appointment_service ...
# Stopping doctor_service ...
# Stopping auth_service ...
# Stopping hospital_mongo ...
# Removing networks ...
```

---

## ❓ Quick Troubleshooting

### ❌ "Port 3000 already in use"
```powershell
# Find and stop the process
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Then restart
docker-compose restart frontend
```

### ❌ "Docker not running"
- Open **Docker Desktop** application (it should auto-start)
- Wait 30 seconds, then try again

### ❌ "Services not starting"
```powershell
# View logs
docker-compose logs

# Clean and restart
docker-compose down -v
docker-compose up -d
Start-Sleep -Seconds 20
docker-compose ps
```

### ❌ "Frontend shows blank page"
- Hard refresh browser: `Ctrl + Shift + R`
- Clear cache: `Ctrl + Shift + Delete`
- Close and reopen browser

### ❌ "Cannot register/login"
- Check backend logs: `docker-compose logs auth_service`
- Ensure MongoDB is running: `docker-compose logs mongo`
- Restart auth service: `docker-compose restart auth_service`

---

## 📊 Complete Service Architecture

```
┌────────────────────────────────────────┐
│     FRONTEND (Port 3000)               │
│   HTML, CSS, JavaScript                │
└────────────┬─────────────────────────┘
             │
     ┌───────┼───────┐
     │       │       │
     ▼       ▼       ▼
┌────────┐ ┌────────┐ ┌──────────────┐
│ AUTH   │ │ DOCTOR │ │ APPOINTMENT  │
│(5101)  │ │(5102)  │ │  (5103)      │
└───┬────┘ └───┬────┘ └──────┬───────┘
    │          │             │
    └──────────┴─────────────┘
               │
          ┌────▼────┐
          │ MongoDB  │
          │ (27017)  │
          └──────────┘
```

---

## 🎯 Summary

1. ✅ Prerequisites checked
2. ✅ Project folder ready
3. ✅ All services started with `docker-compose up -d`
4. ✅ Services verified running
5. ✅ Application accessible at http://localhost:3000
6. ✅ Account created, appointment booked
7. ✅ System working perfectly!

**Enjoy using the Hospital Appointment System!** 🏥

