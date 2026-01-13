# MongoDB Atlas SQL (Federated Query) Setup

## ⚠️ Important Note

**Atlas SQL (Federated Query) is NOT required for this application!**

Our application uses MongoDB's native NoSQL queries through Mongoose. Atlas SQL is an **optional** feature for:

- SQL-based analytics and reporting
- Business intelligence tools
- Data visualization
- Cross-database queries

**You can skip this step** if you just want to run the application. The app works perfectly with standard MongoDB queries.

---

## If You Still Want to Set Up Atlas SQL

Atlas SQL allows you to query MongoDB data using SQL syntax. Here's how to set it up:

### Prerequisites

1. ✅ MongoDB Atlas cluster is created
2. ✅ At least one database exists in your cluster
3. ✅ You have data in your database (or will create some)

### Step 1: Create a Database and Collection

First, ensure you have a database with data:

1. Go to your MongoDB Atlas cluster
2. Click **"Browse Collections"**
3. Click **"Add My Own Data"**
4. Create:
   - **Database Name:** `scalable-app` (or any name)
   - **Collection Name:** `users` (or any name)
5. Click **"Create"**

**OR** - Just start the application! When you register a user, it will automatically create the database and collections.

### Step 2: Enable Atlas SQL

1. In MongoDB Atlas, go to your cluster
2. Click on **"Data Federation"** in the left sidebar
   - If you don't see it, you might need to enable it in your project settings
3. Click **"Create Federated Database Instance"**
4. Follow the setup wizard

### Step 3: Configure Federated Database Instance

1. **Name your instance** (e.g., "scalable-app-sql")
2. **Select data sources:**
   - Choose your MongoDB Atlas cluster
   - Select the databases you want to query
3. **Configure mappings:**
   - Map MongoDB collections to SQL tables
   - Define schemas if needed
4. **Review and create**

### Step 4: Connect to Atlas SQL

Once created, you can:

1. Get the connection string from the Federated Database Instance
2. Use SQL clients (like DBeaver, Tableau, etc.)
3. Query using SQL syntax

**Example SQL Query:**

```sql
SELECT * FROM users WHERE email = 'user@example.com';
```

---

## For Our Application

**You DON'T need Atlas SQL for this app!**

Our application uses:

- ✅ **Mongoose** for MongoDB queries (NoSQL)
- ✅ **Native MongoDB queries** through Express.js
- ✅ **Standard MongoDB connection** (already configured)

### What You Actually Need

Just the standard MongoDB connection string in `backend/.env`:

```env
# For Atlas (standard connection - NOT SQL)
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/scalable-app?retryWrites=true&w=majority

# OR for local MongoDB
MONGODB_URI=mongodb://localhost:27017/scalable-app
```

That's it! The app will work perfectly with this.

---

## When Would You Use Atlas SQL?

Use Atlas SQL if you want to:

1. **Analytics & Reporting:**

   - Generate reports using SQL
   - Connect BI tools (Tableau, Power BI)
   - Run complex analytical queries

2. **Data Integration:**

   - Join data from multiple sources
   - Query across different databases
   - Federated queries

3. **SQL-Familiar Teams:**
   - If your team prefers SQL over MongoDB queries
   - For SQL-based reporting tools

---

## Quick Decision Guide

**Skip Atlas SQL if:**

- ✅ You just want the app to work
- ✅ You're comfortable with MongoDB/NoSQL queries
- ✅ You don't need SQL-based analytics
- ✅ You want to keep setup simple

**Set up Atlas SQL if:**

- ✅ You need SQL-based reporting
- ✅ You're using BI tools that require SQL
- ✅ You want to query data with SQL syntax
- ✅ You need federated queries across databases

---

## Current Application Architecture

Our app uses:

```
Frontend (Next.js)
    ↓
API Calls (Axios)
    ↓
Backend (Express.js)
    ↓
Mongoose ODM
    ↓
MongoDB (Standard Connection)
```

**No SQL layer needed!** Everything works with MongoDB's native query language.

---

## Next Steps

1. **Skip Atlas SQL setup** (not needed for the app)
2. **Use standard MongoDB connection** (already configured)
3. **Start the application:**
   ```bash
   npm run dev:backend
   npm run dev:frontend
   ```
4. **Register a user** - this will automatically create the database and collections

The database and collections will be created automatically when you:

- Register a new user (creates `users` collection)
- Create a task (creates `tasks` collection)

---

## Summary

- ❌ **Atlas SQL is optional** - not required for this application
- ✅ **Standard MongoDB connection is all you need**
- ✅ **Database/collections are created automatically** when you use the app
- ✅ **You can skip the Atlas SQL setup** and proceed with running the app

If you have any questions or need help with the standard MongoDB setup, refer to `docs/MONGODB_SETUP.md`.
