# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/Learnathon-By-Geeky-Solutions/quantum-trio.git
cd quantum-trio
```

## 2. Set Up the Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

## 3. Configure the Environment

Create a `.env` file in the project root:

```env
DJANGO_SECRET_KEY=your-secret-key
DATABASE_PASSWORD=your-db-password
```

---

# 🐘 Set Up the Database

> This project uses **PostgreSQL** with **Django ORM**.

## 1. Create Database and User

Open **psql** or your PostgreSQL client and run:

```sql
CREATE DATABASE carehub_db;
CREATE USER carehub_user WITH PASSWORD 'your-db-password';
GRANT ALL PRIVILEGES ON DATABASE carehub_db TO carehub_user;
```

## 2. Configure `settings.py`

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'carehub_db',
        'USER': 'carehub_user',
        'PASSWORD': os.environ.get('DATABASE_PASSWORD'),
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

## 3. Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

# ▶️ Running the Application

## 1. Create Superuser

```bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account.

## 2. Start the Development Server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` in your browser.

---

# 🧪 Additional Steps (Optional)

### Collect Static Files (for production)

```bash
python manage.py collectstatic
```

### Load Sample Data

```bash
python manage.py loaddata sample_data.json  # if available
```

---
