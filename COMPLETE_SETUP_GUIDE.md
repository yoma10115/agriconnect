# AgriConnect - Complete Setup Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Project Installation](#project-installation)
3. [Database Setup](#database-setup)
4. [Environment Configuration](#environment-configuration)
5. [Running the Application](#running-the-application)
6. [Testing the App](#testing-the-app)
7. [Python Backend Integration](#python-backend-integration)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, make sure you have installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **MySQL Server** (v5.7 or higher) - [Download](https://www.mysql.com/downloads/)
- **Git** (optional but recommended) - [Download](https://git-scm.com/)

### Verify Installation
```bash
node --version
npm --version
mysql --version
```

---

## Project Installation

### Step 1: Extract and Navigate to Project
```bash
# If you have the ZIP file, extract it
unzip agriconnect-project.zip
cd agriconnect
```

### Step 2: Install Dependencies
```bash
npm install
```

This will install:
- Next.js framework
- React components
- MySQL2 connector
- All other required packages

Wait for installation to complete. This may take 2-3 minutes.

---

## Database Setup

### Step 1: Start MySQL Server

**On Windows:**
```bash
net start MySQL80
# or use MySQL Command Line Client from Start Menu
```

**On macOS:**
```bash
mysql.server start
```

**On Linux:**
```bash
sudo systemctl start mysql
```

### Step 2: Create Database and Tables

**Option A: Using Command Line**
```bash
mysql -u root -p < scripts/complete_schema_fixed.sql
```
(Press Enter when prompted for password, or enter your MySQL password if you set one)

**Option B: Using MySQL Workbench**
1. Open MySQL Workbench
2. Click "File" → "Open SQL Script"
3. Select `scripts/complete_schema_fixed.sql`
4. Click the lightning bolt icon to execute
5. Confirm all 13 tables were created

### Step 3: Verify Database Creation
```bash
mysql -u root -p
```
Then in the MySQL prompt:
```sql
USE agriconnect;
SHOW TABLES;
SELECT * FROM users;
```

You should see 13 tables and a default admin user with email `admin@agriconnect.com`.

---

## Environment Configuration

### Step 1: Create `.env.local` File

Create a new file named `.env.local` in your project root (same level as `package.json`):

```env
# Database Configuration
DATABASE_HOST=localhost
DATABASE_USER=root
DATABASE_PASSWORD=
DATABASE_NAME=agriconnect
DATABASE_PORT=3306

# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# Python Backend (for AI models)
PYTHON_API_URL=http://localhost:5000

# JWT Secret (for production)
JWT_SECRET=your_super_secret_key_change_this_in_production
```

### Step 2: Update Credentials (if needed)

If you set a MySQL password during installation:
```env
DATABASE_PASSWORD=your_actual_password
```

**Important:** Keep this file secure and never commit it to version control.

---

## Running the Application

### Step 1: Start Development Server
```bash
npm run dev
```

Expected output:
```
> agriconnect@1.0.0 dev
> next dev

  ▲ Next.js 15.0.0
  - Local:        http://localhost:3000
  - Environments: .env.local

✓ Ready in 2.5s
```

### Step 2: Open in Browser
Navigate to: **http://localhost:3000**

The AgriConnect application should now be running!

---

## Testing the App

### Test 1: Login with Default Admin
1. You'll see the login page
2. Click "Sign in to your account"
3. Enter credentials:
   - **Email:** admin@agriconnect.com
   - **Password:** admin123
4. Click "Sign In"
5. You should now see the Admin Dashboard

### Test 2: Create a New User Account
1. Click "Don't have an account? Register here"
2. Fill in:
   - **Full Name:** John Farmer
   - **Email:** farmer@example.com
   - **Password:** password123
   - **User Type:** Farmer
3. Click "Create Account"
4. Verify the account was created in the database:
   ```bash
   mysql -u root -p
   USE agriconnect;
   SELECT email, user_type, role FROM users;
   ```

### Test 3: Explore Features
- **Disease Analyzer:** Upload a rice plant image to test disease detection
- **AI Chatbot:** Ask questions about rice farming
- **Chat History:** Check previously saved conversations
- **Admin Dashboard (admin only):** Manage users and create new admins
- **Training Ground (admin only):** Train the chatbot with Q&A pairs

---

## Python Backend Integration

The frontend is ready to connect to your Python TensorFlow backend. Here's how to set it up:

### Step 1: Create Python Backend Directory
```bash
mkdir python-backend
cd python-backend
```

### Step 2: Create `requirements.txt`
```txt
Flask==2.3.0
Flask-CORS==4.0.0
TensorFlow==2.13.0
OpenCV==4.8.0
numpy==1.24.0
Pillow==10.0.0
```

### Step 3: Install Python Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Create `app.py`
```python
from flask import Flask, request, jsonify
from flask_cors import CORS
import tensorflow as tf
import cv2
import numpy as np
from PIL import Image
import io
import base64

app = Flask(__name__)
CORS(app)

# Load your trained TensorFlow model
MODEL_PATH = "models/rice_disease_model.h5"
model = tf.keras.models.load_model(MODEL_PATH)

# Disease classes mapping
DISEASE_MAP = {
    0: "Leaf Spot",
    1: "Rice Blast",
    2: "Brown Spot",
    3: "Healthy"
}

@app.route('/api/analyze', methods=['POST'])
def analyze_disease():
    """Analyze rice plant image for diseases"""
    try:
        data = request.json
        image_base64 = data.get('image')
        
        # Decode base64 image
        image_data = base64.b64decode(image_base64)
        image = Image.open(io.BytesIO(image_data))
        
        # Preprocess image
        image = image.resize((224, 224))
        image_array = np.array(image) / 255.0
        image_array = np.expand_dims(image_array, axis=0)
        
        # Make prediction
        predictions = model.predict(image_array)
        disease_idx = np.argmax(predictions[0])
        confidence = float(predictions[0][disease_idx])
        
        return jsonify({
            "disease": DISEASE_MAP[disease_idx],
            "confidence": confidence,
            "recommendations": get_treatment(DISEASE_MAP[disease_idx])
        }), 200
    except Exception as e:
        return jsonify({"error": str(e)}), 500

def get_treatment(disease):
    """Get treatment recommendations for disease"""
    treatments = {
        "Leaf Spot": "Apply copper fungicide spray. Increase field drainage.",
        "Rice Blast": "Use blast-resistant varieties. Apply triazole fungicides.",
        "Brown Spot": "Improve soil fertility. Apply zinc to leaves.",
        "Healthy": "Continue regular monitoring and maintenance."
    }
    return treatments.get(disease, "Consult agricultural expert")

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### Step 5: Run Python Backend
```bash
python app.py
```

Expected output:
```
 * Running on http://127.0.0.1:5000
```

Now your frontend will be able to call the Python backend for AI analysis!

---

## Deployment

### Deploy to Vercel (Recommended for Next.js)

#### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/agriconnect.git
git push -u origin main
```

#### Step 2: Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Add environment variables (`.env.local` contents)
5. Click "Deploy"

#### Step 3: Configure Production Database
- Update `DATABASE_HOST` to your production MySQL host
- Ensure database is accessible from Vercel servers

### Deploy Python Backend

You can deploy the Python backend using:
- **Heroku** - Free tier available
- **Railway.app** - Modern alternative to Heroku
- **AWS EC2** - More scalable option
- **DigitalOcean** - VPS hosting

---

## File Structure

```
agriconnect/
├── app/
│   ├── api/                 # API endpoints
│   ├── page.tsx            # Main entry point
│   ├── layout.tsx          # Root layout
│   └── globals.css         # Global styles
├── components/             # React components
│   ├── login-form.tsx
│   ├── register-form.tsx
│   ├── dashboard-view.tsx
│   ├── admin-dashboard.tsx
│   ├── image-analyzer.tsx
│   ├── chatbot-view.tsx
│   └── training-ground.tsx
├── lib/
│   └── db.ts              # Database connection
├── scripts/
│   └── complete_schema_fixed.sql  # Database schema
├── public/                # Static files
├── .env.local            # Environment variables
├── package.json
├── next.config.mjs
└── tsconfig.json
```

---

## Database Schema Overview

### 13 Tables:
1. **users** - User accounts (farmers, admins)
2. **rice_diseases** - Disease library
3. **disease_analyses** - Analysis history
4. **training_images** - Dataset for ML model
5. **model_performance** - Model metrics
6. **chat_history** - Chatbot conversations
7. **farmer_records** - Farmer field data
8. **treatment_recommendations** - Treatment options
9. **chatbot_training** - Q&A pairs for chatbot
10. **chatbot_interactions** - Chatbot interaction logs
11. **admin_management_logs** - Admin actions audit trail
12. **admin_actions** - Admin activity tracking
13. **system_metrics** - Platform analytics

---

## Key Features Overview

### For Regular Users (Farmers)
- ✅ Register and login
- ✅ Upload images for disease analysis
- ✅ View analysis results with recommendations
- ✅ Chat with AI chatbot
- ✅ View chat history
- ✅ Access treatment recommendations

### For Admin Users
- ✅ All user features +
- ✅ Manage all user accounts
- ✅ Create and manage admin accounts
- ✅ Train chatbot with Q&A pairs
- ✅ Upload training images for ML model
- ✅ View system metrics and analytics
- ✅ Access admin activity logs

---

## Troubleshooting

### Error: "Can't connect to MySQL server"
**Solution:**
1. Verify MySQL is running: `mysql -u root -p`
2. Check `.env.local` database credentials
3. Verify database exists: `SHOW DATABASES;`

### Error: "Can't resolve 'mysql2/promise'"
**Solution:**
```bash
npm install mysql2
```

### Error: "ENOENT: no such file or directory, open '.env.local'"
**Solution:**
1. Create `.env.local` file in project root
2. Copy the environment variables from "Environment Configuration" section
3. Update with your actual credentials

### Error: "Unknown database 'agriconnect'"
**Solution:**
1. Run the schema: `mysql -u root -p < scripts/complete_schema_fixed.sql`
2. Verify: `mysql -u root -p -e "SHOW DATABASES;"`

### Error: "Access denied for user 'root'@'localhost'"
**Solution:**
1. Check your MySQL password in `.env.local`
2. If password is wrong, reset it or update `.env.local`

### Login Not Working
**Solution:**
1. Verify default admin account exists:
   ```sql
   USE agriconnect;
   SELECT email, role FROM users WHERE role = 'admin';
   ```
2. Try: admin@agriconnect.com / admin123

---

## Next Steps

1. **Customize** - Modify colors, logo, and branding
2. **Add Python ML** - Integrate your TensorFlow model
3. **Deploy** - Push to production using Vercel
4. **Monitor** - Track usage through admin dashboard
5. **Expand** - Add more crops/diseases as needed

---

## Support

For issues or questions:
1. Check this guide's troubleshooting section
2. Review API documentation in `BACKEND_API_DOCUMENTATION.md`
3. Check Next.js docs: https://nextjs.org/docs
4. MySQL docs: https://dev.mysql.com/doc/

---

**Version:** 1.0.0  
**Last Updated:** December 2024  
**Status:** Production Ready
