# 🚀 COMPLETE GUIDE: HOW TO RUN PROJECT NOW

## ⚠️ ISSUE: Docker Desktop is Not Running

Your Docker Compose is installed, but **Docker Desktop needs to be running first**.

---

## ✅ SOLUTION: Start Docker Desktop

### Step 1: Start Docker Desktop
1. **Open Start Menu** (Windows key)
2. Search for **"Docker Desktop"**
3. Click **Docker Desktop** to open it
4. Wait for it to fully load (you'll see Docker icon in system tray)
5. This takes 1-2 minutes ⏳

### Step 2: Verify Docker is Running
Open PowerShell and run:
```powershell
docker ps
```

✅ **If you see:** `CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS   PORTS   NAMES`
   → Docker is running, proceed to Step 3

❌ **If you see:** `error during connect` or `Cannot connect to Docker daemon`
   → Docker is still starting, wait 30 more seconds and try again

---

## 🚀 Step 3: Start All Services (After Docker is Ready)

Once Docker is running, open **PowerShell** and run:

```powershell
# Navigate to project
cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"

# Start everything
docker-compose up -d

# Wait for services to start
Start-Sleep -Seconds 25

# Check if running
docker-compose ps
```

### Expected Output:
```
CONTAINER ID   IMAGE                  COMMAND             STATUS            PORTS
abc123...      mongo:latest           "docker-entrypoint" Up 20 seconds     27017/tcp
def456...      auth_service           "node server.js"    Up 15 seconds     0.0.0.0:5101->5001/tcp
ghi789...      doctor_service         "node server.js"    Up 15 seconds     0.0.0.0:5102->5002/tcp
jkl012...      appointment_service    "node server.js"    Up 15 seconds     0.0.0.0:5103->5003/tcp
mno345...      frontend               "serve -s ."        Up 10 seconds     0.0.0.0:3000->3000/tcp
```

✅ All containers should say **"Up X seconds"**

---

## 🌐 Step 4: Open in Browser

Once all services are running:

```powershell
# Open the application
Start-Process "http://localhost:3000"
```

Or manually open your browser and go to: **http://localhost:3000**

---

## 👤 Step 5: Test the Application

### Create Account:
1. Click **"Register"** button
2. Fill form:
   ```
   Name:     John Doe
   Email:    john@hospital.com
   Password: password123
   Role:     Patient
   ```
3. Click **Register**
4. See ✅ "Registration successful!"

### Login:
1. Click **"Login"**
2. Enter your email and password
3. Click **Login**
4. See ✅ "Login successful!"

### Book Appointment:
1. Click **"Book Appointment"**
2. Select:
   - Doctor: **Dr. John Smith**
   - Date: **2025-11-15** (any future date)
   - Time: **10:00 AM**
3. Click **Book Appointment**
4. See ✅ "Appointment booked successfully!"

### View Appointments:
1. Click **"My Appointments"**
2. See your booked appointment in the table

---

## 🎉 SUCCESS!

Your application is now running on:
- **Frontend**: http://localhost:3000 ✅
- **Auth Service**: http://localhost:5101 ✅
- **Doctor Service**: http://localhost:5102 ✅
- **Appointment Service**: http://localhost:5103 ✅
- **MongoDB**: localhost:27017 ✅

---

## 📋 QUICK REFERENCE COMMANDS

```powershell
# See all running services
docker-compose ps

# View logs from all services
docker-compose logs

# View logs from specific service
docker-compose logs auth_service

# Restart a service
docker-compose restart frontend

# Stop everything
docker-compose down

# Stop and remove everything (including data)
docker-compose down -v

# Start again
docker-compose up -d
```

---

## ⚡ COMPLETE WORKFLOW

1. **Open Docker Desktop** (wait for it to load)
2. **Open PowerShell**
3. Run:
   ```powershell
   cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"
   docker-compose up -d
   Start-Sleep -Seconds 25
   docker-compose ps
   ```
4. Verify all 5 containers show "Up X seconds"
5. Open http://localhost:3000 in browser
6. Register → Login → Book Appointment → View Appointments
7. Done! 🎉

---

## 🆘 If Something Goes Wrong

### Docker won't start
- Restart Windows
- Reinstall Docker Desktop from https://www.docker.com/products/docker-desktop

### Services won't start
```powershell
# Clean everything and restart
docker-compose down -v
docker system prune -a -y
docker-compose up -d --build
Start-Sleep -Seconds 30
docker-compose ps
```

### Port already in use
```powershell
# Kill process on port 3000
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Try again
docker-compose restart frontend
```

### Frontend shows blank page
- Press `Ctrl + Shift + R` (hard refresh)
- Check browser console for errors

---

## ✅ YOU NOW HAVE EVERYTHING YOU NEED!

Just follow these 6 steps:
1. Open Docker Desktop
2. Wait for it to load
3. Open PowerShell
4. cd to project folder
5. Run `docker-compose up -d`
6. Open http://localhost:3000

**That's it! Enjoy!** 🏥

