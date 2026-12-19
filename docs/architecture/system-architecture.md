# FoodBridge – System Architecture

## Overview

FoodBridge is a role-based food donation and delivery coordination application. Its verified project stack includes a React 19 + TypeScript frontend and a Java 17 / Spring Boot 3.2.3 backend. The backend uses Spring Web, Spring Data JPA, Spring Security, JWT libraries, WebSocket support, and an H2 in-memory database.

## High-level architecture

```mermaid
flowchart TB
    subgraph Users["User roles"]
      D[Donor]
      N[NGO]
      V[Volunteer]
      A[Admin]
    end

    subgraph Frontend["Presentation layer"]
      UI[React 19 + TypeScript]
      ROUTER[React Router]
      MAP[Leaflet map interface]
      AXIOS[Axios API client]
    end

    subgraph Backend["Application layer – Spring Boot"]
      API[Spring Web controllers / REST API]
      SEC[Spring Security + JWT]
      AUTH[Authentication and user modules]
      DON[Donation module]
      DEL[Delivery module]
      ANA[Analytics and admin modules]
      NOTIF[Notification module / WebSocket support]
    end

    subgraph Persistence["Persistence layer"]
      JPA[Spring Data JPA / Hibernate]
      DB[(H2 in-memory database)]
    end

    D --> UI
    N --> UI
    V --> UI
    A --> UI
    UI --> ROUTER
    UI --> MAP
    UI --> AXIOS
    AXIOS --> API
    API --> SEC
    API --> AUTH
    API --> DON
    API --> DEL
    API --> ANA
    API --> NOTIF
    AUTH --> JPA
    DON --> JPA
    DEL --> JPA
    ANA --> JPA
    JPA --> DB
```

## Layer responsibilities

| Layer | Responsibility | Technology |
|---|---|---|
| User interface | Role-specific screens and user interactions | React 19, TypeScript, Tailwind CSS |
| Client routing | Navigation between application views | React Router DOM |
| API communication | Sends requests to backend endpoints | Axios |
| Maps | Displays map-based location information | Leaflet |
| Application/API | Handles HTTP requests and application workflows | Spring Boot, Spring Web |
| Security | Authentication and access-control infrastructure | Spring Security, JWT libraries |
| Persistence | Maps Java objects to database records | Spring Data JPA, Hibernate |
| Database | Development/runtime data storage as currently configured | H2 in-memory |

## Important implementation note

The supplied `application.properties` configures H2 in-memory (`jdbc:h2:mem:foodbridgedb`). Do not describe the current configuration as MySQL or persistent production storage. Data in an in-memory database is not durable across application restarts.

The Maven file includes WebSocket support. Document specific real-time behavior only where it is implemented and verified in the source code.

## Main user roles

- **Donor:** creates and manages surplus-food donation information.
- **NGO:** discovers and responds to eligible food donations.
- **Volunteer:** participates in pickup and delivery coordination.
- **Admin:** monitors and manages platform-level operations.

Update this document if the implementation or technology configuration changes.
