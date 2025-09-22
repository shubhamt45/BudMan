# Budman – Smart Income & Expense Manager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Demo Video](https://img.shields.io/badge/YouTube-Demo-red?logo=youtube)](https://youtube.com/your-demo-link)

**Budman** is a full-stack personal finance manager with a modern React frontend and a robust Spring Boot backend. It helps users track income & expenses, visualize finances with charts, receive daily email reminders, upload profile images to Cloudinary, and export/share transaction history.

---

## ✨ Key Features

### Core Functionality

* 💰 **Income & Expense Tracking** — Create, update, delete transactions with validation
* 📊 **Interactive Charts** — Visualize income vs expense, monthly trends, category breakdown
* 📂 **Export & Email** — Download CSV/JSON and send transaction history via email
* 📅 **Daily Email Reminders** — Automated reminders to log transactions
* 😀 **Emoji Support** — Add emojis to notes for personalization

### User System

* 👤 **Register / Login** — Secure user accounts
* 🖼️ **Profile Image Upload** — Cloudinary integration for profile pictures
* 🔒 **JWT Authentication** — Secure stateless sessions using JWT

### Technical Highlights

* ⚡ **Realtime-like UI** — React + Context API updates UI instantly
* 🔔 **Notifications** — React Hot Toast for success/error messages
* 🔄 **RESTful APIs** — Clean layered backend structure (Controllers → Services → Repositories)
* 🏗️ **Well-structured Architecture** — DTOs, Entities, Exception Handling & Unit-test readiness

---

## 🛠️ Technology Stack

### Frontend

* **React.js (v18+)**
* **Tailwind CSS** for styling
* **Lucide React** for icons
* **Emoji Picker** component
* **React Charts** for visualizations
* **Axios** for HTTP requests

### Backend

* **Spring Boot (3.x)**
* **Spring Data JPA**
* **Spring Security + JWT**
* **MySQL 8** as database
* **Spring Mail** for email reminders
* **Maven** build tool

### Infrastructure

* **Cloudinary** for image uploads
* **Local file storage** for other assets (configurable)
* **Swagger / OpenAPI** for API docs

---

## 🎥 Video Demonstration

👉 [Watch the YouTube Demo](https://youtube.com/your-demo-link)

---

## 📸 Screenshots

![Dashboard](https://github.com/shubhamt45/BudMan/blob/main/Screenshot%202025-09-22%20213654.png)
![Add Transaction](https://github.com/shubhamt45/BudMan/blob/main/Screenshot%202025-09-22%20214033.png)
![Analytics Charts](https://github.com/shubhamt45/BudMan/blob/main/Screenshot%202025-09-22%20214400.png)
![Filters](https://github.com/shubhamt45/BudMan/blob/main/Screenshot%202025-09-22%20214436.png)


---

## 🚀 Getting Started

### Prerequisites

* Java 17+
* Node.js 18+ (or latest LTS)
* MySQL 8.0+
* Maven 3.8+

---

### 1. Backend Setup

```bash
# Clone repo
git clone https://github.com/your-username/budman.git

# Navigate to backend
cd budman/budman-backend

# Create database (example)
mysql -u root -p -e "CREATE DATABASE budman_db;"

# (Optional) import schema if provided
# mysql -u root -p budman_db < src/main/resources/schema.sql

# Build
mvn clean package

# Run
mvn spring-boot:run
```

Backend runs by default on `http://localhost:8080` (configurable).

---

### 2. Frontend Setup

```bash
# From repository root
cd budman/budman-frontend

# Install dependencies
npm install

# Start dev server
npm start
```

Frontend runs by default on `http://localhost:3000` and uses the backend API base URL set in `.env`.

---

## ⚙️ Configuration

### Frontend `.env`

Create `.env` in `budman-frontend`:

```env
REACT_APP_API_BASE_URL=http://localhost:8080/api
REACT_APP_IMAGE_BASE_URL=http://localhost:8080/images
```

### Backend `application.properties` (example)

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/budman_db
spring.datasource.username=dbuser
spring.datasource.password=dbpass

# File upload dir (if used)
app.upload-dir=./uploads

# Cloudinary
cloudinary.cloud-name=your-cloud-name
cloudinary.api-key=your-api-key
cloudinary.api-secret=your-api-secret

# Mail (Gmail example)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your-email@example.com
spring.mail.password=your-app-password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

> ⚠️ For production, keep secrets out of source code (use environment vars / secrets manager).

---

## 🧭 Usage (User Flow)

### Customer / User

1. Register or login.
2. Add income/expense with category, amount, date, and optional emoji & note.
3. View dashboard and charts to analyze finances.
4. Export transactions or email them.
5. Receive daily reminder emails (if enabled).

### Admin / Dev

* Use Swagger UI for testing APIs: `http://localhost:8080/swagger-ui.html`
* Manage database via MySQL client.
* Update Cloudinary / mail credentials in properties or env.

---

## 📑 API Documentation

After starting backend, open:

```
http://localhost:8080/swagger-ui.html
```

(Adjust path if you configured a different context.)

---

## 📂 Project Structure

```
budman/
├── budman-backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/budman/
│   │   │   │   ├── config/        # Security, JWT config
│   │   │   │   ├── controllers/   # REST controllers
│   │   │   │   ├── dto/           # DTO classes
│   │   │   │   ├── entities/      # JPA entities
│   │   │   │   ├── repositories/  # Spring Data JPA repos
│   │   │   │   ├── services/      # Business logic
│   │   │   │   └── exceptions/    # Custom exceptions & handlers
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── schema.sql
│   └── pom.xml
└── budman-frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── contexts/
    │   ├── pages/
    │   ├── services/
    │   ├── utils/
    │   ├── App.js
    │   └── index.js
    └── package.json
```

---

## 🤝 Contributing

Contributions are welcome — follow these steps:

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m "Add feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

Please include clear commit messages and update README/docs for any new features.

---

## 🧪 Tests

* Backend: add JUnit tests in `src/test/java`
* Frontend: use your preferred testing framework (React Testing Library / Jest)

---

## 📜 License

This project is distributed under the **MIT License**. See `LICENSE` for details.

---

**Budman** — Your smart money companion 💸
