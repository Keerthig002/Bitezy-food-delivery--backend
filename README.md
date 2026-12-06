# Bitezy – Backend | Java Spring Boot

## Overview

Bitezy Backend is the server-side component of a full-stack food delivery application, developed using **Java and Spring Boot**. It provides RESTful APIs to handle business logic, user authentication, restaurant and food management, cart operations, order processing, payments, coupons, and delivery management.

The application follows a layered architecture to maintain separation of concerns between controllers, services, repositories, and entities. It uses MySQL for persistent data storage and Spring Data JPA for database interactions.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| ORM / Persistence | Spring Data JPA, Hibernate |
| Database | MySQL |
| API Architecture | RESTful APIs |
| Authentication | JWT (JSON Web Token) |
| Build Tool | Apache Maven |
| Database Scripts | SQL |
| Containerization | Docker |
| Version Control | Git, GitHub |

## Core Backend Modules

- **Authentication & Authorization:** User authentication and JWT-based security.
- **Customer Management:** Customer accounts and address management.
- **Restaurant & Catalogue Management:** Restaurant details, food categories, and menu items.
- **Cart Management:** Shopping cart operations and cart item management.
- **Order Management:** Order creation, order items, and order processing.
- **Payment Management:** Payment-related operations and transaction records.
- **Coupon Management:** Coupon validation and coupon usage tracking.
- **Delivery Management:** Delivery assignments and delivery location management.
- **Admin Management:** Administrative operations for managing application resources.

## Technical Implementation

- Developed backend REST APIs using Java and Spring Boot.
- Implemented a layered architecture using Controller, Service, Repository, and Entity components.
- Integrated Spring Data JPA for object-relational mapping and database operations.
- Implemented JWT-based authentication and security filtering.
- Designed relational database entities and SQL migration scripts.
- Used Maven for dependency management and application build automation.
- Configured application security and CORS to support frontend-backend communication.
- Organized backend configuration, exception handling, and business logic into separate components.

## Project Structure

```text
backend/
├── src/
│   └── main/
│       ├── java/com/foodie/
│       │   ├── config/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── entity/
│       │   ├── exception/
│       │   ├── repository/
│       │   ├── security/
│       │   ├── service/
│       │   └── websocket/
│       │
│       └── resources/
│           ├── application.yml
│           └── db/
│               ├── migration/
│               └── seed/
│
├── .env.example
├── .gitignore
├── Dockerfile
└── pom.xml
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- Apache Maven
- MySQL Server
- Git

### Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Keerthig002/Bitezy-food-delivery--backend.git
```

**2. Navigate to the backend directory**

```bash
cd Bitezy-food-delivery--backend
```

**3. Configure the application**

Review `application.yml` and `.env.example`. Configure the required database credentials and application environment variables before running the project.

**4. Build the application**

```bash
mvn clean install
```

**5. Run the application**

```bash
mvn spring-boot:run
```

## Development Highlights

This project demonstrates practical implementation of backend development concepts, including REST API design, layered architecture, database integration, authentication, exception handling, and Maven-based project management.

## Related Repository

**Frontend:** [Bitezy Food Delivery – Frontend](https://github.com/Keerthig002/Bitezy-food-delivery--Frontend)

## Developer

**Keerthi G**

Computer Science and Engineering Graduate

Interested in Java Full Stack Development and AI Engineering.
