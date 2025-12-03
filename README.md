# 🌟 Event Management System – Backend (C# .NET Web API)

## 📌 Overview
The backend of the Event Management System is developed using **C# .NET Web API**, providing secure and scalable services for authentication, event management, ticket booking, payments, and feedback handling. It uses **MySQL** as the database and exposes REST APIs to the frontend.

---

## 🚀 Features
- User authentication (login/register)  
- Event listing & detailed info  
- Real-time ticket availability  
- Payment gateway integration (Razorpay / Stripe)  
- Booking confirmation & history  
- Admin APIs for events, feedback & user management  
- Entity Framework-based CRUD operations  

---

## 🛠️ Tech Stack
- **C#**, **.NET Web API**
- **MySQL**
- **Entity Framework Core**
- **Swagger** (API documentation)
- **Razorpay / Stripe APIs**

---

## 🧩 Setup & Run Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Ishitag22/Event-Management-Backend.git
```
### 2️⃣ Navigate to project folder
```bash
cd Event-Management-Backend
```
### 3️⃣ Restore required packages
```bash
dotnet restore
```
### 4️⃣ Configure your MySQL Database
Open the appsettings.json file and update:
```json
"ConnectionStrings": {
  "DefaultConnection": "server=localhost;database=eventdb;user=root;password=YOUR_PASSWORD;"
}
```
### 5️⃣ Apply EF Core migrations (if available)
```bash
dotnet ef database update
```
### 6️⃣ Run the backend server
```bash
dotnet run
```
### 7️⃣ API Endpoints will run on
```arduino
http://localhost:5000
or
https://localhost:7000
```
Visit Swagger UI at:
```bash
/swagger
```
👥 Contributors

Ishita Gaur – Ticket Booking API, Event Details, Booking Flow

Swathi Kancharla – Admin Event Management APIs

Mousoomi Shit – Feedback Module APIs

Akhila Sivayogi – Authentication APIs

BhavyaSree Umitti – Payments, Notifications, History APIs  



**This project is developed as part of a collaborative learning initiative. Contributions and improvements are welcome!**
