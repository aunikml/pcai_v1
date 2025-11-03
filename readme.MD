
# Deployment Manual: Deploying BRAC AI Guide to Ubuntu VM with PostgreSQL

## Overview

Deploying your application to a dedicated Ubuntu Virtual Machine (VM) with PostgreSQL provides full control and a robust, production-ready setup. This guide walks you through every step, from setting up the database to securing your app with HTTPS. The primary change required is migrating your application from SQLite to PostgreSQL, as SQLite is file-based and unsuitable for production VMs.

## Phase 0: Prerequisites

- **Ubuntu VM**: A virtual machine from a cloud provider like Google Cloud (Compute Engine), AWS (EC2), or DigitalOcean (Droplet), running **Ubuntu 22.04 LTS**. Ensure you have SSH access with a user that has `sudo` privileges.
- **Domain Name (Optional but Recommended)**: A domain (e.g., `your-app.com`) pointed to your VM's public IP address for HTTPS setup.
- **Code on GitHub**: Your project should be hosted on GitHub, as the code will be pulled from there.

## Phase 1: Setting Up PostgreSQL Database

Install and configure PostgreSQL on your Ubuntu VM.

### 1. SSH into Your VM

```bash
ssh your_user@your_vm_ip
```

### 2. Update System and Install PostgreSQL

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install postgresql postgresql-contrib -y
```

### 3. Create a Database and User

Create a dedicated user and database for your application.

```bash
# Switch to the default postgres user
sudo -u postgres psql
```

Inside the `psql` shell, run:

```sql
-- Create a new database for the app
CREATE DATABASE brac_db;

-- Create a new user with a strong password
CREATE USER brac_user WITH PASSWORD 'your_strong_password';

-- Grant the user privileges on the new database
GRANT ALL PRIVILEGES ON DATABASE brac_db TO brac_user;

-- Exit the psql shell
\q
```

### 4. Get Your Database Connection URL

The standard PostgreSQL connection URL format is:

```
postgresql://user:password@host:port/database
```

For this setup, your URL will be:

```
postgresql://brac_user:your_strong_password@localhost:5432/brac_db
```

**Note**: Keep this URL safe; you'll need it later.

## Phase 2: Modifying Your Code for PostgreSQL

Update your local project to work with PostgreSQL and push changes to GitHub.

### 1. Add the PostgreSQL Driver

In `requirements.txt`, add:

```
psycopg2-binary
```

### 2. Update `database.py`

Replace SQLite logic with PostgreSQL logic.

```python
# database.py

# REMOVE: import sqlite3
import os
import psycopg2
from psycopg2.extras import DictCursor  # This will make rows behave like dictionaries
# ... other imports

DB_NAME = "brac_bot.db"  # This is now unused, but you can leave it or remove it

def get_db_connection():
    """Establishes a connection to the PostgreSQL database."""
    # The connection URL is read from an environment variable for security
    conn_str = os.getenv("DATABASE_URL")
    if not conn_str:
        raise Exception("DATABASE_URL environment variable is not set.")
    
    conn = psycopg2.connect(conn_str)
    # Use DictCursor to get dictionary-like rows
    conn.cursor_factory = DictCursor
    return conn

# ... the rest of your database.py file (setup_database, add_pc, etc.)
```

### 3. Commit and Push Changes

```bash
git add requirements.txt database.py
git commit -m "feat: Adapt database for PostgreSQL deployment"
git push origin main
```

## Phase 3: Setting Up the Application on the VM

### 1. Install Essential Tools

```bash
sudo apt install git python3-pip python3-venv nginx -y
```

### 2. Clone Your Repository

```bash
cd ~
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name  # e.g., cd brac-ai-guide
```

### 3. Create a Python Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## Phase 4: Configuring the Application

### 1. Create the `.env` File

```bash
nano .env
```

Paste (replace placeholders):

```ini
# .env file on the server
DATABASE_URL="postgresql://brac_user:your_strong_password@localhost:5432/brac_db"
GOOGLE_API_KEY="AIzaSy...your...actual...key...here"
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter`).

### 2. Run Initial Database Setup

Create and run a temporary script:

```bash
nano setup_pg_db.py
```

Paste:

```python
# setup_pg_db.py
from dotenv import load_dotenv
from database import setup_database

load_dotenv()
print("Setting up the PostgreSQL database...")
setup_database()
print("Database setup complete.")
```

Run it:

```bash
python setup_pg_db.py
```

Remove the temporary file:

```bash
rm setup_pg_db.py
```

## Phase 5: Running the App as a System Service

### 1. Create a Service File

```bash
sudo nano /etc/systemd/system/brac-app.service
```

Paste:

```ini
[Unit]
Description=BRAC AI Guide Streamlit App
After=network.target

[Service]
User=your_user
Group=your_user
WorkingDirectory=/home/your_user/your-repo-name
ExecStart=/home/your_user/your-repo-name/.venv/bin/streamlit run app.py --server.port=8501 --server.address=0.0.0.0
Restart=always

[Install]
WantedBy=multi-user.target
```

### 2. Enable and Start the Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable brac-app.service
sudo systemctl start brac-app.service
```

### 3. Check the Status

```bash
sudo systemctl status brac-app.service
```

## Phase 6: Setting Up Nginx as a Reverse Proxy

### 1. Create an Nginx Configuration File

```bash
sudo nano /etc/nginx/sites-available/brac-app
```

Paste:

```nginx
server {
    listen 80;
    server_name your_domain_or_vm_ip;

    location / {
        proxy_pass http://localhost:8501;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;

        # These two headers are CRITICAL for Streamlit to work
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### 2. Enable and Restart Nginx

```bash
sudo ln -s /etc/nginx/sites-available/brac-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### 3. Verify Access

Visit:

```
http://your_domain_or_vm_ip
```

## Phase 7: Securing with HTTPS (Let's Encrypt)

### 1. Install Certbot

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### 2. Obtain and Install SSL Certificate

```bash
sudo certbot --nginx -d your_domain
```

Follow the prompts and choose to redirect HTTP to HTTPS.

### 3. Verify Auto-Renewal

```bash
sudo certbot renew --dry-run
```

Your app is now live, secure, and accessible at:

```
https://your_domain
```

## Future Updates

To update your app:

```bash
cd ~/your-repo-name
git pull origin main

# If dependencies changed:
source .venv/bin/activate
pip install -r requirements.txt

sudo systemctl restart brac-app.service
```

---

This manual ensures a secure, scalable deployment of your BRAC AI Guide application. For any issues, check logs with `sudo journalctl -u brac-app.service` or consult your cloud provider's documentation.
```

This Markdown file is formatted for clarity and can be copied directly into your GitHub `README.md`. Let me know if you need further tweaks or additional sections!
