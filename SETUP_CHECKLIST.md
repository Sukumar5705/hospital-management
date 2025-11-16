# ✅ HOSPITAL APPOINTMENT SYSTEM - SETUP CHECKLIST

## 📋 PRE-STARTUP CHECKLIST

- [ ] Docker Desktop installed on your computer
- [ ] Project folder downloaded/cloned
- [ ] PowerShell installed (default on Windows)

---

## 🚀 STARTUP CHECKLIST (Do These In Order)

### Phase 1: Preparation (2 minutes)

- [ ] Open **Docker Desktop** from Start Menu
- [ ] Wait for Docker to fully load (icon in system tray)
- [ ] Open **PowerShell**
- [ ] Copy this command:
  ```powershell
  cd "c:\Users\sukumar erugadindla\devops project\hospital-appointment-system-main"
  ```

### Phase 2: Start Services (1 minute)

- [ ] Paste the command into PowerShell and press Enter
- [ ] Run this command:
  ```powershell
  docker-compose up -d
  ```
- [ ] Wait for it to complete (shows "done" for each service)
- [ ] Run:
  ```powershell
  Start-Sleep -Seconds 25
  ```
- [ ] Run to verify all services:
  ```powershell
  docker-compose ps
  ```

### Phase 3: Verification (1 minute)

- [ ] Check that all 5 containers show **"Up X seconds"**:
  - [ ] hospital_mongo
  - [ ] auth_service
  - [ ] doctor_service
  - [ ] appointment_service
  - [ ] frontend

- [ ] Run this to open the app:
  ```powershell
  Start-Process "http://localhost:3000"
  ```

### Phase 4: Browser (30 seconds)

- [ ] Browser opens automatically
- [ ] You see the **Royal Care Hospital** homepage
- [ ] Navigation menu visible at the top

---

## 🧪 TESTING CHECKLIST

### Test 1: Register Account

- [ ] Click **"Register"** in the menu
- [ ] Fill in form:
  - [ ] Name: `John Doe`
  - [ ] Email: `john@hospital.com`
  - [ ] Password: `password123`
  - [ ] Role: `Patient`
- [ ] Click **Register** button
- [ ] See ✅ "Registration successful! You can now log in."

### Test 2: Login

- [ ] Click **"Login"** in the menu
- [ ] Enter email: `john@hospital.com`
- [ ] Enter password: `password123`
- [ ] Click **Login** button
- [ ] See ✅ "Login successful!"
- [ ] Redirected to booking page

### Test 3: Book Appointment

- [ ] On booking page, select:
  - [ ] Doctor: `Dr. John Smith (Cardiologist)`
  - [ ] Date: `2025-11-15` (or any future date)
  - [ ] Time: `10:00 AM`
- [ ] Click **Book Appointment** button
- [ ] See ✅ "Appointment booked successfully!"

### Test 4: View Appointments

- [ ] Click **"My Appointments"** in the menu
- [ ] See your appointment in the table with:
  - [ ] Doctor name
  - [ ] Date
  - [ ] Time slot
  - [ ] Patient details

---

## 📊 VERIFICATION CHECKLIST (PowerShell Commands)

Run these to verify everything is working:

```powershell
# 1. Check all containers running
docker-compose ps
# Should show 5 containers, all "Up X seconds"
- [ ] Verified: ____

# 2. Test Auth Service
curl http://localhost:5101/api/auth/users
# Should return: {"message":"Auth service is running fine ✅"}
- [ ] Verified: ____

# 3. Test Doctor Service
curl http://localhost:5102/api/doctors
# Should return list of doctors
- [ ] Verified: ____

# 4. Test Appointment Service
curl http://localhost:5103/api/appointments
# Should return: [] (empty array initially)
- [ ] Verified: ____
```

---

## 🎯 FULL WORKFLOW (5-10 minutes)

1. **Open Docker Desktop** ⏳ 2 minutes
2. **Run docker-compose up -d** ⏳ 1 minute
3. **Wait for services** ⏳ 20 seconds
4. **Verify all running** ⏳ 30 seconds
5. **Open http://localhost:3000** ⏳ Instant
6. **Register account** ⏳ 1 minute
7. **Login** ⏳ 30 seconds
8. **Book appointment** ⏳ 1 minute
9. **View appointments** ⏳ 30 seconds

**Total Time: ~5-10 minutes** ✅

---

## ❌ TROUBLESHOOTING CHECKLIST

If something goes wrong, check these in order:

### Issue: "Docker not found"
- [ ] Docker Desktop is open? (Check system tray)
- [ ] Ran `docker ps` to verify? (Should show no error)
- [ ] Need to restart Docker? (Open Docker Desktop again)

### Issue: "Port already in use"
- [ ] Stop previous session: `docker-compose down`
- [ ] Wait 5 seconds
- [ ] Start again: `docker-compose up -d`

### Issue: "Services not starting"
- [ ] Are all services "Up X seconds"? (`docker-compose ps`)
- [ ] Wait another 10 seconds
- [ ] Check logs: `docker-compose logs`
- [ ] Restart all: `docker-compose down` then `docker-compose up -d`

### Issue: "Frontend shows blank page"
- [ ] Hard refresh: `Ctrl + Shift + R`
- [ ] Clear cache: `Ctrl + Shift + Delete`
- [ ] Close browser completely, reopen http://localhost:3000

### Issue: "Cannot register or login"
- [ ] Check backend logs: `docker-compose logs auth_service`
- [ ] Restart auth service: `docker-compose restart auth_service`
- [ ] Wait 5 seconds, try again

### Issue: "Appointment service not working"
- [ ] Check MongoDB is running: `docker-compose ps` (look for mongo)
- [ ] Check logs: `docker-compose logs appointment_service`
- [ ] Restart service: `docker-compose restart appointment_service`

---

## 🎉 SUCCESS INDICATORS

You'll know everything is working when:

- ✅ All 5 containers show "Up X seconds"
- ✅ Browser opens to http://localhost:3000
- ✅ Homepage displays "Royal Care Hospital"
- ✅ Registration form works
- ✅ Login successful with JWT token saved
- ✅ Can book appointments
- ✅ Appointments appear in list
- ✅ All curl commands return data

---

## 📞 QUICK REFERENCE

```powershell
# START
docker-compose up -d

# STOP
docker-compose down

# CHECK STATUS
docker-compose ps

# VIEW LOGS
docker-compose logs

# RESTART
docker-compose restart

# CLEAN RESTART (removes data)
docker-compose down -v
docker-compose up -d
```

---

## 🎯 FINAL CHECKLIST

- [ ] Docker Desktop opened and loaded
- [ ] PowerShell command executed successfully
- [ ] All 5 services running
- [ ] Application accessible at http://localhost:3000
- [ ] Account registered successfully
- [ ] Login working
- [ ] Appointment booked
- [ ] Appointments displaying
- [ ] System ready for use

---

## ✨ CONGRATS! YOU'RE READY TO GO! 🏥

**Print this checklist and check off each item as you go!**

