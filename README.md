# 🎮 GameSphere

GameSphere is a full-stack Java web application built for gamers to explore the latest game offers and deals, while giving admins complete control over listings, support tickets, and user feedback.

Built using **Java Servlets**, **JSP**, and **MySQL**, following the **MVC (Model-View-Controller)** architecture with a clean **DAO (Data Access Object)** pattern for database operations.

---

## ✨ Features

### User Side
- User registration and login system
- Browse the latest game offers and deals
- Submit feedback and reviews
- Create and track support tickets

### Admin Side
- Secure admin login
- Add, update, and delete game offers
- Manage and respond to support tickets
- View and manage all user feedback

---

## 🛠️ Tech Stack

| Layer          | Technology                     |
|----------------|---------------------------------|
| Backend        | Java (Servlets)                 |
| Frontend       | JSP, HTML, CSS                  |
| Database       | MySQL                           |
| Architecture   | MVC + DAO Pattern                |
| Server         | Apache Tomcat                   |
| Build Tool     | Maven / Standard Java EE Project |

---

## 📁 Project Structure

```
GameSphere_Web_Project/
├── src/main/java/net/webapp/
│   ├── controller/     # Servlets (handle requests)
│   ├── dao/             # Database access logic
│   └── model/            # Data models (POJOs)
├── src/main/webapp/
│   ├── *.jsp             # Views (UI pages)
│   ├── images/           # Static assets
│   └── WEB-INF/          # Configuration & libraries
└── SQL/
    └── Project SQL.sql   # Database schema and sample data
```

---

## 🚀 Getting Started

### Prerequisites
- Java JDK 8+
- Apache Tomcat 9+
- MySQL Server
- An IDE (Eclipse / IntelliJ / NetBeans)

### Setup Instructions
1. Clone this repository
   ```bash
   git clone https://github.com/your-username/GameSphere_Web_Project.git
   ```
2. Import the project into your IDE as an existing Maven/Java EE project.
3. Create a MySQL database and import the schema:
   ```bash
   mysql -u root -p < SQL/Project\ SQL.sql
   ```
4. Update the database connection details (URL, username, password) in the DAO connection classes (`DBConnect.java` / `DBConnection.java`).
5. Deploy the project on Apache Tomcat and run the server.
6. Open your browser and navigate to:
   ```
   http://localhost:8080/GameSphere_Web_Project/
   ```

---

## 📚 What I Learned

Building GameSphere helped strengthen my understanding of:
- Object-Oriented Programming (OOP) principles
- MVC architecture in real-world web applications
- DAO pattern for clean database interaction
- Full-stack development from database design to UI

---

## 📌 Notes

This project was built as part of an academic OOP / Web Development course assignment.

---

## 📄 License

This project is open for educational and personal reference purposes.
