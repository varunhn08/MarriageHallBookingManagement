# 💒 Marriage Hall Booking Management System

A web-based Marriage Hall Booking Management System developed using **Java, Spring Boot, MySQL, HTML, CSS and JavaScript**.

This application helps manage marriage hall reservations, maintain booking records, check booking availability and generate booking reports.

## 🚀 Features

- **Add Booking:** Create new marriage hall reservations.
- **View Bookings:** Display all booking records.
- **Update Booking:** Modify existing booking details.
- **Cancel Booking:** Cancel existing reservations.
- **Booking Management:** Track Confirmed, Pending and Cancelled bookings.
- **Availability Management:** Prevent duplicate active bookings for the same hall on the same date.
- **Search and Filter:** Search bookings by customer name or hall name and filter by status.
- **Booking Reports:** Generate reports based on event dates, hall capacity and booking status.
- **Input Validation:** Validate customer details, event dates, capacity and rent amount.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend Programming |
| Spring Boot 3.3.5 | Backend Framework |
| Spring Data JPA | Database Operations |
| MySQL | Database |
| HTML5 | Frontend Structure |
| CSS3 | Styling |
| JavaScript | Frontend Functionality |
| Bootstrap 5 | Responsive UI |
| Maven | Dependency Management |
| REST API | Backend Communication |

## 📂 Project Structure

```text
MarriageHallBookingManagement/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/marriagehall/
│   │       │   ├── controller/
│   │       │   ├── service/
│   │       │   ├── repository/
│   │       │   ├── entity/
│   │       │   ├── dto/
│   │       │   └── exception/
│   │       │
│   │       └── resources/
│   │           └── application.properties
│   │
│   └── pom.xml
│
├── database/
│   └── marriage_hall.sql
│
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Prerequisites

Install the following software:

- JDK 17 or later
- MySQL Server 8.x
- Maven 3.6 or later
- VS Code / IntelliJ IDEA / Spring Tool Suite
- Web Browser

### 2. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd MarriageHallBookingManagement
```

### 3. Database Configuration

1. Open MySQL Workbench.
2. Open the file `database/marriage_hall.sql`.
3. Execute the SQL script.
4. Open `backend/src/main/resources/application.properties`.
5. Configure your MySQL username and password.

Default database name:

```text
marriage_hall_db
```

### 4. Run the Backend

Open the terminal inside the backend folder:

```bash
cd backend
```

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Backend runs at:

```text
http://localhost:8080
```

### 5. Run the Frontend

1. Open the frontend folder.
2. Open `index.html` in your browser.
3. Alternatively, use the VS Code Live Server extension.

The frontend communicates with the Spring Boot REST API.

## 🔗 REST API Endpoints

Base URL:

```text
http://localhost:8080/api/v1/hall-bookings
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | /api/v1/hall-bookings | Create booking |
| GET | /api/v1/hall-bookings | Get all bookings |
| GET | /api/v1/hall-bookings/{id} | Get booking by ID |
| PUT | /api/v1/hall-bookings/{id} | Update booking |
| DELETE | /api/v1/hall-bookings/{id} | Cancel booking |

### Booking Reports

| Endpoint | Description |
|---|---|
| /reports/dates?start=2027-01-01&end=2027-01-31 | Date-based report |
| /reports/capacity?minCapacity=200 | Capacity-based report |
| /reports/status?status=CONFIRMED | Status-based report |

## 📋 Booking Validation Rules

- Event date must be in the future.
- Hall capacity must be greater than 50.
- Rent amount must be greater than zero.
- Booking status must be CONFIRMED, PENDING or CANCELLED.
- Duplicate active bookings for the same hall and event date are not allowed.
- Cancelled bookings are retained in the database with CANCELLED status.

## 🧪 Testing

REST API endpoints can be tested using Postman.

Test the following operations:

- Create a new booking.
- Retrieve all bookings.
- Retrieve booking by ID.
- Update booking details.
- Cancel a booking.
- Generate date, capacity and status reports.
- Test duplicate booking prevention.
- Test invalid input validation.

live link
https://marriagehallbookingmanagement-production.up.railway.app/



## 🎯 Project Objective

The main objective of this project is to develop a simple and efficient digital platform for managing marriage hall reservations.

It reduces manual booking work, improves record management and helps prevent duplicate reservations.

## 👨‍💻 Author

**Developed as an Academic Project**

**Project Name:** Marriage Hall Booking Management System

**Domain:** Web Application Development

---

⭐ If you find this project useful, consider giving this repository a star!
