# 💇‍♀️ CareHub – Beauty & Wellness Booking Platform

**Welcome to the official wiki of CareHub – your all-in-one platform to streamline beauty and wellness services.**  
Developed by **Team Quantum Trio** as part of **Learnathon 3.0**, CareHub modernizes salon and grooming experiences through smart booking, filtering, and management tools.

**What We Offer**

Effortless Booking - Book your favorite services with real-time availability. Filter by location, price, or ratings, and choose your preferred stylist or expert.

Seamless Communication - Connect with providers via in-app chat for quick queries, and stay updated with real-time booking notifications.

Trusted Quality- Choose providers with confidence using ratings and reviews, and share feedback to help improve services.


---

## 🚀 Project Overview

CareHub aims to solve common challenges faced by customers in Bangladesh when booking beauty and wellness services:

- ⏱️ Long wait times  
- 📞 Inaccessible or unreliable providers  
- 📅 No real-time availability  
- 😓 Manual bookings and lack of digital interfaces

With CareHub, everything from appointment booking to post-service feedback is managed efficiently through one unified platform.

---

## 🎯 Key Features

✅ **User Authentication** – Separate login/signup for customers and shop owners  
✅ **Customer Dashboard** – Manage bookings, preferences, and profile  
✅ **Shop Profile** – Define services, pricing, location, and worker details  
✅ **Filtering System** – Search by service, ratings, price, and location  
✅ **Ratings & Reviews** – Transparent feedback system  
✅ **Advanced Booking** – Book services with date/time slots  
✅ **Expert Selection** – Choose your preferred stylist or wellness expert  
✅ **Digital Payment Slip** – Auto-generated receipts after confirmation  
✅ **In-App Chat** – Customers can chat directly with shop managers  
✅ **Booking Reports** – Analytics and insights for both users and providers  
✅ **Order Confirmation** – Dual approval system for booking finalization  
✅ **Post-Service Feedback** – Rate services only after completion  
✅ **Shop Dashboard** – Tools to manage bookings, services, and employees  
✅ **Notifications** – Real-time alerts for upcoming bookings  
✅ **Admin Panel** – Central control for managing users, shops, and reviews

---

## 🏗️ Tech Stack

| Layer     | Technology           |
|-----------|-----------------------|
| Frontend  | HTML, Tailwind CSS, JavaScript |
| Backend   | Django (Python)       |
| Database  | PostgreSQL            |
| Project Management | Asana [📋 CareHub Board](https://app.asana.com/0/1209363821145650/1209363827689666) |

---


## 📁 Repository Structure
```
quantum-trio/
│
├── booking/              # Handles service booking logic
├── carehub/              # Main Django project configuration
├── my_app/               # General app logic (common/shared functionalities)
├── registration/         # Manages user registration and login logic
├── shop_profile/         # Shop dashboard, service management, and worker details
├── user_profile/         # Customer profile, bookings, and preferences
│
├── static/               # Static files (CSS, JS, icons)
├── templates/            # HTML templates for rendering views
├── theme/                # Custom design/theme assets
├── media/                # Uploaded images and media
│
├── venv/                 # Virtual environment directory (local Python environment)
│
├── .env                  # Environment variables (keep this private)
├── .gitignore            # Git ignored files and folders
├── .hintrc               # Linting configuration (HTMLHint or similar)
├── CareHUB.drawio.png    # Project architecture or flow diagram
├── LICENSE               # Open source license info
├── manage.py             # Django project manager script
├── Pipfile               # Pipenv dependency tracker
├── README.md             # Project overview and instructions
├── requirements.txt      # List of Python package dependencies

```

## 🧑‍🤝‍🧑 Team Members and Mentor
**Team: quantum-trio**

| Name              | Role         | GitHub Username                                 |
|-------------------|--------------|--------------------------------------------------|
| Israt Jahan Reshma | Team Leader  | [IsratJahanR](https://github.com/IsratJahanR)     |
| Md Rakibul Islam  | Member       | [rakib151p](https://github.com/rakib151p)         |
| Asfak Shahriur    | Member       | [asfak27](https://github.com/asfak27)             |
| Rajesh Saha       | Mentor       | [rajeshsaha-bs23](https://github.com/rajeshsaha-bs23) |

## 📜 Environment Variables
Create a `.env` file at the project root with:
```
DJANGO_SECRET_KEY=<your-secret-key>
DATABASE_PASSWORD=<your-db-password>
```


## 📚 Resources
- 📖 [Installation Guide](https://github.com/Learnathon-By-Geeky-Solutions/quantum-trio/wiki/Installation-Guide) – Step-by-step setup for local development
- ⚙️ [Development Setup](https://github.com/Learnathon-By-Geeky-Solutions/quantum-trio/wiki/Development-Setup) – Framework structure, environment, and tools overview
- 🤝 [Contributing Guidelines](https://github.com/Learnathon-By-Geeky-Solutions/quantum-trio/wiki/Contributing) – Best practices for collaboration and pull requests
- 🛡️ [License](https://github.com/Learnathon-By-Geeky-Solutions/quantum-trio/wiki/License) – Open-source licensing information

