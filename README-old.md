# 🍱 FoodBridge – Smart Time-Aware Surplus Food Distribution & NGO Matching System

**Connecting surplus food with people who need it through intelligent, time-aware NGO matching.**

FoodBridge is a Java Full Stack application designed to reduce food waste by connecting food donors with nearby NGOs. It aims to make surplus food distribution faster, more organized and efficient through location-based matching and time-aware donation management.

## 🎯 Project Overview

FoodBridge provides a centralized platform for coordinating surplus food donations between donors, NGOs and volunteers.

The system is designed around a time-aware matching approach:

- Initially prioritizes nearby NGOs within a 5 km radius.
- Expands the searchable area as the available food time decreases.
- Supports donation and delivery coordination.
- Provides role-based access for different users.

## ✨ Key Modules

- **Authentication & Authorization:** User authentication and role-based access.
- **Donor Management:** Manage surplus food donation information.
- **NGO Management:** Support NGO registration and donation discovery.
- **Donation Management:** Organize food donation records and availability.
- **Delivery Management:** Coordinate food delivery workflows.
- **Volunteer Management:** Support delivery coordination.
- **Analytics:** Organize project-related analytics.
- **Notifications:** Notification infrastructure for application events.

## 🧠 Smart Matching Concept

FoodBridge follows a time-aware and location-based matching approach.

1. Identify available food donations.
2. Search for eligible NGOs within an initial 5 km radius.
3. Prioritize nearby NGOs.
4. Expand the search radius as the food availability window decreases.
5. Coordinate the donation and delivery process.

## 🏗️ System Architecture

```text
             FOODBRIDGE
                  |
        React + TypeScript
                  |
             Axios API
                  |
        Spring Boot Backend
                  |
       ---------------------
       |         |         |
    Security   Services  Controllers
       |         |         |
       ---------------------
                  |
          Spring Data JPA
                  |
             H2 Database
```

## 🛠️ Technology Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Axios
- React Router DOM
- Leaflet
- Lucide React

### Backend
- Java 17
- Spring Boot 3.2.3
- Spring Web
- Spring Data JPA
- Spring Security
- JWT Authentication
- WebSocket
- Maven

### Database
- H2 Database (In-Memory)
- Hibernate / JPA

## 📁 Project Structure

```text
food-bridge/
│
├── foodbridge-frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
│
├── foodbridge-backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/foodbridge/backend/
│   │   │   │   ├── admin/
│   │   │   │   ├── analytics/
│   │   │   │   ├── auth/
│   │   │   │   ├── common/
│   │   │   │   ├── config/
│   │   │   │   ├── delivery/
│   │   │   │   ├── donation/
│   │   │   │   ├── history/
│   │   │   │   ├── notification/
│   │   │   │   ├── security/
│   │   │   │   └── user/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Java 17 or later
- Maven
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/saipujeet/food-bridge.git
cd food-bridge
```

### 2. Run the Backend

```bash
cd foodbridge-backend
mvn clean install
mvn spring-boot:run
```

Backend runs at:

```text
http://localhost:8080
```

### 3. Run the Frontend

Open another terminal:

```bash
cd foodbridge-frontend
npm install
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

## 🔐 Security

The backend uses Spring Security and JWT-related dependencies for authentication and authorization.

Sensitive configuration values should be supplied through environment variables and must not be committed to version control.

## 🗺️ Future Enhancements

- Persistent database integration.
- Improved NGO matching and prioritization.
- Enhanced delivery coordination.
- Real-time notification improvements.
- Advanced analytics and reporting.
- Production deployment.

## 👨‍💻 Developer

**Sai Pujeet**

Java Full Stack Developer | Backend Development | Problem Solving

- GitHub: [@saipujeet](https://github.com/saipujeet)

---

*Building technology for a more efficient and sustainable food distribution ecosystem.*
