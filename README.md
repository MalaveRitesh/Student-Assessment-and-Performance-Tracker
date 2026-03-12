# Student Assessment and Performance Tracker

A comprehensive full-stack application for managing and tracking student assessments, marks, and overall performance.

## 🚀 Features
- **User Authentication & Management:** Secure login and user roles management.
- **Subject Management:** Create and manage academic subjects.
- **Assessment Tracking:** Schedule and evaluate various student assessments.
- **Marks & Grading System:** Record, track, and manage student grades.
- **Notifications System:** 
  - **Email Alerts:** Using Spring Boot Mail for communication.
  - **SMS Alerts:** Integrated with Twilio to send immediate performance updates.
- **Data Export/Import:** Support for CSV handling via Apache Commons CSV.

## 🛠️ Technology Stack

### Backend
- **Java 17**
- **Spring Boot 3.2.2**
- **Spring Data JPA**
- **MySQL** (Database)
- **Twilio SDK** (SMS integration)
- **Apache Commons CSV** (Data processing)

### Frontend
- **React 19** 
- **Vite** (Build tool)
- **React Router DOM** (Navigation)
- **Lucide React** (Icons)

## 📂 Project Structure
```
├── backend/ # Spring Boot Application
│   ├── src/main/java/com/schooltracker/
│   │   ├── controller/ # REST Endpoints
│   │   ├── model/ # JPA Entities
│   │   ├── repository/ # Database Interfaces
│   │   └── service/ # Business Logic
│   └── pom.xml # Maven Dependencies
│
└── frontend/ # React Application
    ├── src/ # UI Components and Logic
    ├── package.json # NPM Dependencies
    └── vite.config.js # Vite Config
```

## ⚙️ Setup and Installation

### Prerequisites
- Java 17+ installed
- Node.js (v18+) and npm installed
- MySQL Server installed and running

### Backend Configuration
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Update the `src/main/resources/application.properties` with your MySQL and Twilio credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/school_tracker_db?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=your_database_password
   
   # Update Twilio & Email configs if applying notifications
   twilio.account.sid=your_sid
   twilio.auth.token=your_token
   twilio.phone.number=your_phone
   ```
3. Run the Spring Boot application:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(Backend runs on `http://localhost:8085` by default)*

### Frontend Configuration
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install the required dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```

## 📄 License
This project is open-source and available under the MIT License.
