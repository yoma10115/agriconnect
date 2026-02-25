# AgriConnect - Quick Start Guide

## Step 1: Install Dependencies

Run this command in your project terminal:

```bash
npm install
```

This will install all dependencies including `mysql2` which is required for database connectivity.

## Step 2: Set Up Environment Variables

Create a `.env.local` file in your project root with your MySQL database credentials:

```env
DATABASE_HOST=localhost
DATABASE_USER=root
DATABASE_PASSWORD=your_password
DATABASE_NAME=agriconnect
DATABASE_PORT=3306
```

Replace `your_password` with your actual MySQL password. If you set no password during MySQL installation, leave it empty.

## Step 3: Create MySQL Database

Run the complete schema in your MySQL client:

1. Open MySQL Workbench or use command line:
```bash
mysql -u root -p
```

2. Copy and paste the entire contents of `scripts/complete_schema_fixed.sql` and run it

3. Verify the database was created:
```sql
USE agriconnect;
SHOW TABLES;
```

You should see 13 tables created.

## Step 4: Start the Development Server

```bash
npm run dev
```

The app will run at `http://localhost:3000`

## Step 5: Login with Default Admin

- **Email**: admin@agriconnect.com
- **Password**: admin123

## Troubleshooting

**Error: "Can't resolve 'mysql2/promise'"**
- Run `npm install` to install dependencies

**Error: "Connection refused"**
- Make sure MySQL server is running
- Check `.env.local` credentials match your MySQL setup

**Error: "Unknown database 'agriconnect'"**
- Run the schema SQL file in MySQL first
- Make sure the database name in `.env.local` matches the created database

## Features Available

- **Users**: Login, Register, Disease Analysis, AI Chatbot with Chat History
- **Admins**: Everything above + Training Ground (Image & Chatbot Training), User Management, Admin Management

Happy farming!
