# Habitable Planet DBMS Project 🚀

This project is a comprehensive Database Management System (DBMS) designed for "Stellar Cartography" and exoplanet research. it allows researchers to track stars, planets, and observations, and calculate planetary habitability based on orbital distance and stellar luminosity.

## 🏗️ Architecture

The system follows a classic Client-Server architecture:

```mermaid
graph TD
    subgraph "Frontend (Static HTML/JS)"
        login[login.html] --> explorer[za.html]
        login --> researcher[researcher.html]
    end

    subgraph "Backend (Node.js/Express)"
        API[Express API] --> Auth[JWT/Bcrypt Auth]
        API --> Logic[Habitability Logic]
        API --> DB_Client[PostgreSQL Client]
    end

    subgraph "Database (PostgreSQL)"
        DB[(PostgreSQL)]
    end

    explorer -.-> API
    researcher -.-> API
    DB_Client --- DB
```

### Components:
- **Frontend**: Built with vanilla HTML, JavaScript (Fetch API), and Tailwind CSS.
- **Backend**: Node.js/Express REST API handling business logic and security.
- **Database**: PostgreSQL for persistent storage of stellar and planetary data.

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- PostgreSQL Database
- Environment Variables (see `.env.template`)

### Backend Setup
1. Navigate to the `Backend` directory.
2. Install dependencies: `npm install`
3. Configure your `.env` file with `DATABASE_URL` and `JWT_SECRET`.
4. Start the server: `node index.js`

### Frontend Setup
1. The frontend consists of static files in the `frontend` directory. 
2. Open `login.html` in your browser to start.

## 📁 Project Structure

```text
/habitable-project
├── Backend/          # Express API and Database logic
│   ├── db.js         # PostgreSQL connection pool
│   ├── index.js      # Main API entry point
│   └── package.json  # Backend dependencies
├── frontend/         # Static HTML/JS frontend files
│   ├── login.html    # Authentication page
│   ├── researcher.html # Researcher management interface
│   └── za.html       # Public data explorer
└── README.md         # Project documentation
```

## 🔐 Features
- **Role-based Access Control**: Different permissions for 'Viewers' and 'Researchers'.
- **Automated Calculations**: Habitability classification (Inside HZ, Too Hot, Too Cold).
- **Secure Authentication**: Password hashing with Bcrypt and token-based sessions with JWT.
