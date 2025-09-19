# 🏀 Sports Scheduler – Session Management App

A web-based application to efficiently manage sports sessions, built with **Node.js**, **Express**, **PostgreSQL**, and **EJS**. The system supports two user roles: **Admins** and **Players**.



## 📌 Features

- 🔐 **Authentication**: Secure user registration and login.
- 🧑‍💼 **Admin Dashboard**:
  - Create/manage sports and sessions
  - Cancel/delete sessions
  - View session popularity reports
- 🧑‍🎓 **Player Dashboard**:
  - Browse and join available sessions
  - View joined sessions
- 📊 **Reports**:
  - Visual representation of session statistics by sport



## 🛠️ Tech Stack

| Technology     | Purpose                            |
|----------------|------------------------------------|
| Node.js        | Server-side runtime                |
| Express.js     | Web framework                      |
| PostgreSQL     | Relational database                |
| bcryptjs       | Password hashing                   |
| EJS            | Dynamic HTML templating            |
| express-session| Session management                 |



## 🚀 Getting Started

### Prerequisites

- Node.js (v14+)
- npm
- PostgreSQL

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/sports-scheduler.git
   cd sports-scheduler

2. **Install dependencies**
    npm install
    Set up PostgreSQL database

3. **Create a DB named sports_sessions**

    Update credentials in database.js
    Run the following schema to set up tables:

    CREATE TABLE users (
      id SERIAL PRIMARY KEY,
      name VARCHAR(100),
      email VARCHAR(100) UNIQUE NOT NULL,
      password VARCHAR(255) NOT NULL,
      role VARCHAR(50) CHECK (role IN ('admin', 'player')) NOT NULL
    );
    
    CREATE TABLE sports (
      id SERIAL PRIMARY KEY,
      name VARCHAR(100) NOT NULL
    );
    
    CREATE TABLE sessions (
      id SERIAL PRIMARY KEY,
      sport_id INT REFERENCES sports(id),
      creator_id INT REFERENCES users(id),
      team1 VARCHAR(100),
      team2 VARCHAR(100),
      additional_players INT DEFAULT 0,
      date TIMESTAMP,
      venue VARCHAR(255),
      cancelled BOOLEAN DEFAULT FALSE,
      cancellation_reason TEXT
    );
    
    CREATE TABLE session_players (
      session_id INT REFERENCES sessions(id),
      player_id INT REFERENCES users(id),
      PRIMARY KEY (session_id, player_id)
    );
  Start the server
  npm start
  Visit http://localhost:3000

4. **🌐 Routes Overview**
    Route	Method	Description
    /	GET	Home page
    /login	GET	Login form
    /register	GET	Registration form
    /admin-dashboard	GET	Admin panel
    /player-dashboard	GET	Player panel
    /create-sport	POST	Add a new sport
    /create-session	POST	Admin creates session
    /delete-session	POST	Admin deletes session
    /cancel-session	POST	Admin cancels session
    /join-session	POST	Player joins session
    /reports	GET	Admin views reports

5. **👤 User Roles**
    🔹 Admin
    Create/manage sports & sessions
    Cancel/delete sessions
    View reports
    🔸 Player
    Register/login
    Join available sessions
    View joined sessions

6. **🔐 Security Highlights**
    Passwords hashed via bcryptjs
    Authenticated sessions managed using express-session
