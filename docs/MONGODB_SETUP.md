# MongoDB Setup Guide

## Option 1: MongoDB Atlas (Cloud - Recommended for Quick Start)

### Step 1: Create MongoDB Atlas Account
1. Go to [https://www.mongodb.com/cloud/atlas/register](https://www.mongodb.com/cloud/atlas/register)
2. Sign up for a free account (no credit card required for free tier)
3. Verify your email address

### Step 2: Create a Cluster
1. After logging in, click **"Build a Database"**
2. Choose **"FREE"** (M0) tier
3. Select a cloud provider and region (choose closest to you)
4. Click **"Create"** (cluster name will be auto-generated)
5. Wait 3-5 minutes for cluster to be created

### Step 3: Create Database User
1. In the **"Security"** section, click **"Database Access"**
2. Click **"Add New Database User"**
3. Choose **"Password"** authentication
4. Enter a username (e.g., `admin`) and a strong password
5. Set user privileges to **"Atlas admin"** or **"Read and write to any database"**
6. Click **"Add User"**
7. **IMPORTANT:** Save the username and password - you'll need them!

### Step 4: Whitelist Your IP Address
1. In the **"Security"** section, click **"Network Access"**
2. Click **"Add IP Address"**
3. Click **"Allow Access from Anywhere"** (for development) or add your current IP
4. Click **"Confirm"**

### Step 5: Get Connection String
1. Go back to **"Database"** section
2. Click **"Connect"** on your cluster
3. Choose **"Connect your application"**
4. Select **"Node.js"** and version **"5.5 or later"**
5. Copy the connection string (looks like):
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

### Step 6: Update Backend .env File
1. Open `backend/.env` file
2. Replace the connection string:
   ```env
   MONGODB_URI=mongodb+srv://your-username:your-password@cluster0.xxxxx.mongodb.net/scalable-app?retryWrites=true&w=majority
   ```
   - Replace `your-username` with your database user
   - Replace `your-password` with your database password
   - Replace `cluster0.xxxxx` with your actual cluster name
   - The `/scalable-app` part is your database name (you can change it)

**Example:**
```env
MONGODB_URI=mongodb+srv://admin:MyPassword123@cluster0.abc123.mongodb.net/scalable-app?retryWrites=true&w=majority
```

---

## Option 2: Local MongoDB Installation

### Step 1: Download MongoDB
1. Go to [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
2. Select:
   - **Version:** Latest (7.0 or 6.0)
   - **Platform:** Windows
   - **Package:** MSI
3. Click **"Download"**

### Step 2: Install MongoDB
1. Run the downloaded `.msi` file
2. Choose **"Complete"** installation
3. Check **"Install MongoDB as a Service"**
4. Choose **"Run service as Network Service user"**
5. Check **"Install MongoDB Compass"** (GUI tool - optional but helpful)
6. Click **"Install"**
7. Wait for installation to complete

### Step 3: Verify Installation
1. Open Command Prompt or PowerShell
2. Run:
   ```bash
   mongod --version
   ```
3. You should see the MongoDB version

### Step 4: Start MongoDB Service

**Windows:**
```bash
# Start MongoDB service
net start MongoDB

# Or check if it's already running
sc query MongoDB
```

**Note:** MongoDB usually starts automatically after installation.

### Step 5: Test Connection
1. Open a new terminal
2. Run:
   ```bash
   mongosh
   ```
3. If connected, you'll see MongoDB shell prompt
4. Type `exit` to leave

### Step 6: Update Backend .env File
1. Open `backend/.env` file
2. Use local connection string:
   ```env
   MONGODB_URI=mongodb://localhost:27017/scalable-app
   ```

---

## Quick Setup Commands

### Create Backend .env File

**For MongoDB Atlas:**
```bash
cd backend
copy .env.example .env
# Then edit .env and add your Atlas connection string
```

**For Local MongoDB:**
```bash
cd backend
copy .env.example .env
# Then edit .env and use: mongodb://localhost:27017/scalable-app
```

### Test MongoDB Connection

After setting up, test the connection:

```bash
cd backend
npm run dev
```

You should see:
```
✅ MongoDB connected successfully
🚀 Server running on port 5000
```

If you see an error, check:
- MongoDB is running (for local)
- Connection string is correct
- IP is whitelisted (for Atlas)
- Username/password are correct (for Atlas)

---

## Troubleshooting

### MongoDB Atlas Connection Issues

**Error: "MongoServerError: bad auth"**
- Check username and password in connection string
- Make sure password doesn't contain special characters (or URL-encode them)

**Error: "MongoServerError: IP not whitelisted"**
- Go to Network Access in Atlas
- Add your current IP address or use "Allow Access from Anywhere"

**Error: "MongooseServerSelectionError: connection timed out"**
- Check your internet connection
- Verify the connection string is correct
- Check if MongoDB Atlas cluster is running

### Local MongoDB Issues

**Error: "MongooseServerSelectionError: connect ECONNREFUSED"**
- MongoDB service is not running
- Start it with: `net start MongoDB`

**Error: "Port 27017 already in use"**
- Another MongoDB instance might be running
- Check with: `netstat -ano | findstr :27017`

**Can't find mongosh command**
- MongoDB might not be in PATH
- Use full path: `C:\Program Files\MongoDB\Server\7.0\bin\mongosh.exe`
- Or reinstall MongoDB and check "Add to PATH" option

---

## Recommended: MongoDB Atlas (Free Tier)

**Why use Atlas:**
- ✅ No local installation needed
- ✅ Works immediately
- ✅ Free tier (512MB storage)
- ✅ Automatic backups
- ✅ Easy to share with team
- ✅ Works from anywhere

**Free Tier Limits:**
- 512MB storage
- Shared RAM and vCPU
- Perfect for development and small projects

---

## Next Steps

After MongoDB is set up:

1. ✅ Create `backend/.env` file with connection string
2. ✅ Start backend: `npm run dev:backend`
3. ✅ Verify connection in console output
4. ✅ Start frontend: `npm run dev:frontend`
5. ✅ Test the application!

