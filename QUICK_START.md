# ⚡ QUICK START - 5 MINUTES

## 🎯 TL;DR (For the impatient)

```powershell
# 1. Open PowerShell
# 2. Navigate to project
cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"

# 3. Start all services
docker-compose up -d

# 4. Wait 20 seconds
Start-Sleep -Seconds 20

# 5. Open in browser
Start-Process "http://localhost:3000"

# Done! 🎉
```

---

## 📱 What You Can Do Now

### Create Account
**URL**: http://localhost:3000/register.html
- Email: `testuser@hospital.com`
- Password: `pass123`
- Role: Patient
- Click Register

### Login
**URL**: http://localhost:3000/login.html
- Enter your email & password
- Click Login

### Book Appointment
**URL**: http://localhost:3000/book.html
- Select Doctor: Dr. John Smith
- Select Date: 2025-11-15
- Select Time: 10:00 AM
- Click "Book Appointment"

### View Your Appointments
**URL**: http://localhost:3000/appointments.html
- See all your bookings

---

## 🔧 Running Commands Explained

| Command | What it does |
|---------|------------|
| `docker-compose up -d` | Start all 5 services in background |
| `docker-compose ps` | Show running containers |
| `docker-compose logs` | View service logs |
| `docker-compose down` | Stop all services |

---

## 🛑 Stop Everything When Done

```powershell
docker-compose down
```

That's it! Simple & easy! 🚀

