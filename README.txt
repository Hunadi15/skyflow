# SkyFlow Terminal Manager System

## 📌 Overview

SkyFlow Terminal Manager is a C# console-based application designed to manage airport terminal operations. The system allows administrators and gate agents to manage flights, passengers, check-ins, and boarding processes while enforcing business rules such as flight capacity limits.

---

## 🧩 Entity Relationships

The system is built around three core entities:

### 1. Users

* Attributes: `Username`, `Password`, `Role`
* Roles:

  * **Admin** – manages flights and reports
  * **Agent** – manages passengers

### 2. Flights

* Attributes: `FlightNumber (PK)`, `Capacity`, `BookedSeats`
* Represents scheduled flights in the system

### 3. Passengers

* Attributes: `Passport (PK)`, `Name`, `Status`, `FlightNumber (FK)`
* Each passenger is assigned to a specific flight

---

## 🔗 Relationship Summary

* One **Flight** can have **many Passengers**
* Each **Passenger** belongs to **one Flight**
* **Users** are independent and used for authentication only

---

## 🗄️ Database Setup Instructions

### Step 1: Open SQL Server

* Launch **SQL Server Management Studio (SSMS)**

### Step 2: Create Database

Run the following:

```sql
CREATE DATABASE SkyFlowDB;
GO
USE SkyFlowDB;
```

---

### Step 3: Create Tables

```sql
-- USERS
CREATE TABLE Users (
    Username VARCHAR(50),
    Password VARCHAR(50),
    Role VARCHAR(20)
);

-- FLIGHTS
CREATE TABLE Flights (
    FlightNumber VARCHAR(20) PRIMARY KEY,
    Capacity INT,
    BookedSeats INT
);

-- PASSENGERS
CREATE TABLE Passengers (
    Passport VARCHAR(50) PRIMARY KEY,
    Name VARCHAR(100),
    Status VARCHAR(20),
    FlightNumber VARCHAR(20),
    FOREIGN KEY (FlightNumber) REFERENCES Flights(FlightNumber)
);
```

---

### Step 4: Insert Sample Data

```sql
INSERT INTO Users VALUES ('admin','123','Admin');
INSERT INTO Users VALUES ('agent','123','Agent');

INSERT INTO Flights VALUES ('FL001', 2, 0);

INSERT INTO Passengers VALUES ('P123','John Doe','Not Checked-In','FL001');
```

---

## ⚙️ Application Setup

### Step 1: Open Project

* Open the solution in **Visual Studio**

### Step 2: Configure Connection String

In your code, ensure:

```csharp
"Server=.;Database=SkyFlowDB;Trusted_Connection=True;"
```

> Adjust `Server` if using a named instance (e.g., `DESKTOP-XXXX\\SQLEXPRESS`)

---

### Step 3: Run Application

* Press **F5** or click **Start**

---

## 🔐 Default Login Credentials

| Role  | Username | Password |
| ----- | -------- | -------- |
| Admin | admin    | 123      |
| Agent | agent    | 123      |

---

## 🚀 Key Features

* Role-based login system
* Flight creation and management
* Passenger booking with flight assignment
* Capacity enforcement (no overbooking)
* Check-in and boarding system
* Flight occupancy reporting

---

## 🧠 Notes

* Ensure SQL Server is running before starting the application
* If connection fails, verify your server name and permissions
* The system uses basic validation and can be extended further

---

## 🏁 Conclusion

This system demonstrates integration between C# and SQL Server, applying object-oriented programming principles and real-world business logic to simulate airport terminal operations.

---
