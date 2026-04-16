# TicketNest Backend

[![Build Status](https://github.com/jeffwoolridge/ticketnest-backend/actions/workflows/maven.yml/badge.svg)](https://github.com/jeffwoolridge/ticketnest-backend/actions)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.5-6DB33F?logo=springboot)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.1-4479A1?logo=mysql)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?logo=apache-maven)](https://maven.apache.org/)
[![JWT](https://img.shields.io/badge/JWT-0.11.5-000000?logo=json-web-tokens)](https://jwt.io/)
[![Security](https://img.shields.io/badge/Security-JWT%20Auth-2E7D32)](https://jwt.io/)

TicketNest Backend is a Spring Boot REST API powering an event ticket booking platform. It handles user authentication, event management, booking creation, and payment processing.

## Overview

A full-stack event ticketing system built with:

- **Java 21** - Modern Java with records and pattern matching
- **Spring Boot 3.1.5** - Rapid application development
- **Spring Data JPA** - Database ORM with Hibernate
- **Spring Security** - Authentication and authorization
- **MySQL 8.1** - Relational database
- **JWT** - Stateless authentication
- **Maven** - Build automation

### Workflow

1. Users register and log in (JWT issued)
2. Users browse available events
3. Users create bookings by selecting ticket quantity
4. Users complete payment
5. Successful full payment confirms the booking and deducts tickets

---

## Features

### Authentication
- User registration with validation
- User login with JWT token
- Protected API endpoints

### Events
- CRUD operations for events
- Ticket availability tracking
- Price and scheduling management

### Bookings
- Create bookings with quantity selection
- User-specific booking history
- Ticket availability validation
- Automatic ticket deduction on payment

### Payments
- Full payment processing
- Payment validation
- Payment history per user

---

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | No | Register new user |
| POST | `/api/auth/login` | No | Login, returns JWT |
| GET | `/api/events` | No | List all events |
| GET | `/api/events/{id}` | No | Get event details |
| POST | `/api/events` | Admin | Create event |
| PUT | `/api/events/{id}` | Admin | Update event |
| DELETE | `/api/events/{id}` | Admin | Delete event |
| GET | `/api/bookings` | User | Get user's bookings |
| POST | `/api/bookings` | User | Create booking |
| GET | `/api/payments` | User | Get user's payments |
| POST | `/api/payments` | User | Make payment |
| GET | `/api/users` | Admin | List all users |
| GET | `/api/admin/bookings` | Admin | All bookings |
| GET | `/api/admin/payments` | Admin | All payments |

---

## Entity Relationships

```
User (1) ────────< Booking (M) >─────── Event (1)
                        │
                        │
                        └────────< Payment (1)
```

### Entities

- **User** - id, username, password, email, role
- **Event** - id, title, description, date, time, price, totalTickets, availableTickets
- **Booking** - id, user, event, ticketCount, totalPrice, bookingDate
- **Payment** - id, booking, amount, paymentDate, status

---

## Testing

### Backend Unit Testing

Unit tests cover:

- User creation with validation
- Event creation and management
- Booking creation with ticket availability
- Ticket deduction after successful payment
- Payment validation
- Total price calculation

```bash
mvn test
```

---

## Local Development

### Prerequisites

- Java 21
- Maven 3.9+
- MySQL 8.1 (or Docker)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/jeffwoolridge/ticketnest-backend.git
   cd ticketnest-backend
   ```

2. Configure environment variables:
   ```bash
   export MYSQL_ROOT_PASSWORD=your_password
   export DB_USERNAME=your_user
   export DB_PASSWORD=your_password
   export JWT_SECRET=your_secret_min_32_chars
   ```

3. Create database:
   ```sql
   CREATE DATABASE ticketnest;
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

5. Access API at `http://localhost:8080`

### Run Tests

```bash
mvn test
```

### Build JAR

```bash
mvn clean package
java -jar target/ticketnest-backend-1.0.0.jar
```

---

## Quick Links

- **Live Application**: https://ticketnest.duckdns.org
- **API Documentation**: https://ticketnest.duckdns.org/swagger-ui.html
- **Frontend Repository**: https://github.com/Magret1730/ticketnest

---

## Team

- **Abiodun Magret Oyedele** - Backend development, API design, booking & payment logic
- **Jeff Woolridge** - Backend development, project setup, CI/CD pipeline
