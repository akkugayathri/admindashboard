Admin Dashboard with Analytics and Reporting (MEAN Stack)
Features

Admin Authentication
JWT-based login system with protected routes

Analytics Dashboard
Displays active users, sign-ups, and sales metrics
Supports real-time charts and graphs

User Management
View, add, update, and delete users

Data Visualization
Interactive charts using Chart.js or D3.js

RESTful API
Clean and modular backend architecture using Express

Database Management
Secure and scalable data storage using MongoDB

Tech Stack
Frontend

Angular

TypeScript

HTML5, CSS3

Chart.js / D3.js

Backend

Node.js

Express.js

MongoDB

Mongoose

JWT Authentication

Project Structure
admin-dashboard/
│
├── server/ # Backend (Node.js + Express)
│ ├── config/ # DB & environment configs
│ ├── controllers/ # Route controllers
│ ├── models/ # Mongoose schemas
│ ├── routes/ # API routes
│ ├── middleware/ # Auth & error handling
│ ├── server.js # Entry point
│ └── .env # Environment variables
│
├── client/ # Frontend (Angular)
│ ├── src/
│ │ ├── app/
│ │ │ ├── components/ # Dashboard components
│ │ │ ├── services/ # API services
│ │ │ ├── guards/ # Route guards
│ │ │ └── app.module.ts
│ │ ├── environments/
│ │ └── index.html
│ └── angular.json
│
├── README.md
└── package.json


1️⃣ Clone the Repository
```bash
git clone <repository-url>
cd admin-dashboard

Backend Setup
cd server
npm install

Create a .env file:
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

Run backend:
npm start


Frontend Setup
cd client
npm install
ng serve
