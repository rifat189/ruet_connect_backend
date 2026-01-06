# RUET Connect – Backend

This repository contains the backend of RUET Connect, a platform developed to facilitate communication and collaboration among RUET alumni, students, and faculty members. The backend provides RESTful APIs, authentication, database management, and business logic.

## Features
- User authentication and authorization
- Role-based access control
- CRUD operations for users, posts, and activities
- Secure API endpoints
- Scalable and modular architecture

## Tech Stack
- Runtime: Node.js
- Framework: Express.js
- Database: MongoDB
- ODM: Mongoose
- Authentication: JWT
- Environment Management: .env

## Project Structure
src/
 ├── controllers/
 ├── models/
 ├── routes/
 ├── middleware/
 ├── config/
 └── server.js

## Setup Instructions (Local Development)

1. Clone the repository:
   git clone https://github.com/rifat189/ruet_connect_backend.git
   cd ruet_connect_backend

2. Install dependencies:
   npm install

3. Configure environment variables:
   Create a .env file and add:
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key

4. Run the server:
   npm run dev
   or
   npm start

5. Server will run at:
   http://localhost:5000

## Frontend Integration
Frontend repository:
https://github.com/rifat189/ruet_connect_frontend

## Future Enhancements
- Real-time notifications
- Advanced search and filtering
- Analytics and admin dashboard
- Email and OTP verification

## Author
Saidul Islam Rifat  
Department of Computer Science & Engineering  
Rajshahi University of Engineering & Technology (RUET)
