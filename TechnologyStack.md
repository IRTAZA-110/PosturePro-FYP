POSTUREPO - TECHNOLOGY STACK
=============================

Project: PosturePro FYP
Repository: https://github.com/haris-rashid01/PosturePro-FYP


FRONTEND
--------
React (v18+)
Vite
React Router DOM
Axios
Zustand
Tailwind CSS
Framer Motion
Lucide React
React Hot Toast
React Lazy Load Image Component
Recharts
Socket.IO Client


BACKEND
-------
Node.js (v22.17.1)
Express.js
Nodemon
MongoDB
Mongoose
JWT
bcryptjs
Cookie Parser
CORS
Socket.IO
Cloudinary
dotenv


AI/ML SERVICE
-------------
FastAPI
Uvicorn
MediaPipe
OpenCV
NumPy
TensorFlow
Python Requests


DATABASE MODELS
---------------
User
Doctor
SymptomAssessment
ExerciseCompletion
Exercise
Message


DEVELOPMENT TOOLS
-----------------
Git
GitHub
npm
pip
Postman
Figma


ARCHITECTURE
------------

We used a three-tier architecture with microservices for the AI component.

Frontend (React SPA) -> Backend API (Node.js/Express) -> Database (MongoDB)
                     -> AI Service (FastAPI/Python)

The frontend is a single-page application built with React. It communicates with the backend through REST APIs and WebSocket connections for real-time features.

The backend has two separate services:
- Main API server (Node.js/Express) handles authentication, data management, and business logic
- AI service (FastAPI/Python) handles pose detection and exercise analysis

We separated the AI service because:
- Python has better ML libraries (MediaPipe, OpenCV)
- Keeps heavy processing separate from main server
- Can scale AI service independently if needed
- Prevents blocking the main API during pose analysis

Real-time messaging uses Socket.IO for instant communication between doctors and patients.

Authentication uses JWT tokens stored in HTTP-only cookies. We have separate auth flows for patients and doctors.

Images are stored on Cloudinary instead of the database to reduce storage costs and improve loading speed.

MongoDB was chosen because the data structure is flexible and we needed to store nested objects like exercise recommendations and progress updates.


DESIGN PATTERNS
---------------
MVC for code organization
Repository pattern for database access
Middleware for authentication
Observer pattern for real-time updates


Total: 45+ technologies
