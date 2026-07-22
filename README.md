POSTUREPO - PROJECT STRUCTURE
==============================

PosturePro-FYP/
│
├── frontend/                          # React frontend application
│   ├── src/
│   │   ├── assets/                    # Images, logos, fonts
│   │   ├── components/                # Reusable React components
│   │   │   ├── Navbar.jsx            # Navigation bar
│   │   │   ├── Footer.jsx            # Footer component
│   │   │   ├── Loader.jsx            # Loading spinner
│   │   │   ├── OpenCamera.jsx        # Camera component for pose detection
│   │   │   └── messaging/            # Messaging components
│   │   │       ├── ChatInterface.jsx
│   │   │       ├── ConversationList.jsx
│   │   │       └── MessageBubble.jsx
│   │   │
│   │   ├── pages/                     # Page components
│   │   │   ├── LoginPage.jsx         # Login/Signup page
│   │   │   ├── ExercisesPage.jsx     # Exercise library
│   │   │   ├── ExerciseDetails.jsx   # Individual exercise view
│   │   │   ├── ProgressPage.jsx      # User progress dashboard
│   │   │   ├── ProfilePage.jsx       # User profile
│   │   │   ├── AssessmentPage.jsx    # AI assessment form
│   │   │   ├── RecommendationsPage.jsx # AI recommendations
│   │   │   └── doctor/               # Doctor-specific pages
│   │   │       ├── DoctorDashboard.jsx
│   │   │       ├── DoctorMessagesPage.jsx
│   │   │       ├── AllPatientsPage.jsx
│   │   │       ├── PatientDetailPage.jsx
│   │   │       ├── DoctorProfilePage.jsx
│   │   │       └── RefineRecommendationsPage.jsx
│   │   │
│   │   ├── store/                     # Zustand state management
│   │   │   ├── useAuthStore.js       # Patient auth state
│   │   │   ├── useDoctorAuthStore.js # Doctor auth state
│   │   │   └── useMessagingStore.js  # Messaging state
│   │   │
│   │   ├── context/                   # React context
│   │   │   └── ThemeContext.jsx      # Dark/light theme
│   │   │
│   │   ├── lib/                       # Utility functions
│   │   │   └── axios.js              # Axios instance config
│   │   │
│   │   ├── App.jsx                    # Main app component
│   │   ├── main.jsx                   # Entry point
│   │   └── index.css                  # Global styles
│   │
│   ├── public/                        # Static files
│   ├── package.json                   # Dependencies
│   └── vite.config.js                 # Vite configuration
│
│
├── backend/                           # Node.js backend
│   ├── controllers/                   # Request handlers
│   │   ├── auth.js                   # Patient authentication
│   │   ├── doctorAuth.js             # Doctor authentication
│   │   ├── assessment.js             # Assessment CRUD
│   │   ├── messages.js               # Messaging logic
│   │   ├── progress.js               # Progress tracking
│   │   └── doctor.js                 # Doctor operations
│   │
│   ├── models/                        # MongoDB schemas
│   │   ├── User.js                   # Patient model
│   │   ├── Doctor.js                 # Doctor model
│   │   ├── Exercise.js               # Exercise model
│   │   ├── SymptomAssessment.js      # Assessment model
│   │   ├── ExerciseCompletion.js     # Progress model
│   │   └── Message.js                # Message model
│   │
│   ├── routes/                        # API endpoints
│   │   ├── auth.js                   # /auth/*
│   │   ├── doctorAuth.js             # /api/doctor/auth/*
│   │   ├── exercises.js              # /api/exercises/*
│   │   ├── assessment.js             # /api/assessments/*
│   │   ├── messages.js               # /api/messages/*
│   │   ├── progress.js               # /api/progress/*
│   │   ├── doctor.js                 # /api/doctor/*
│   │   ├── faqs.js                   # /api/faqs/*
│   │   └── stripe.js                 # /api/stripe/*
│   │
│   ├── middleware/                    # Custom middleware
│   │   ├── middleware.js             # Patient auth middleware
│   │   └── protectDoctorRoute.js     # Doctor auth middleware
│   │
│   ├── lib/                           # Utilities
│   │   ├── database.js               # MongoDB connection
│   │   ├── cloudinary.js             # Cloudinary config
│   │   └── utils.js                  # Helper functions
│   │
│   ├── socket/                        # Socket.IO setup
│   │   └── index.js                  # WebSocket handlers
│   │
│   ├── server.js                      # Main server file
│   ├── package.json                   # Dependencies
│   └── .env                           # Environment variables
│
│
├── fastapi_backend/                   # Python AI service
│   ├── main.py                        # FastAPI app
│   ├── pose_detection.py              # MediaPipe logic
│   ├── exercise_analysis.py           # Exercise scoring
│   ├── requirements.txt               # Python dependencies
│   └── .env                           # Environment variables
│
│
├── TECHNOLOGY_STACK.txt               # Tech stack documentation
├── README.md                          # Project overview
├── .gitignore                         # Git ignore rules
└── package.json                       # Root package file


KEY DIRECTORIES EXPLAINED
--------------------------

frontend/src/components/
  Reusable UI components used across multiple pages. Keep components small and focused.

frontend/src/pages/
  Full page components. Each page corresponds to a route in App.jsx.

frontend/src/store/
  Zustand stores for global state. Avoid prop drilling by using these stores.

backend/controllers/
  Business logic for each feature. Controllers handle requests and return responses.

backend/models/
  Mongoose schemas that define the structure of MongoDB documents.

backend/routes/
  Define API endpoints and connect them to controllers. Apply middleware here.

backend/middleware/
  Authentication and authorization logic. Runs before controller functions.

fastapi_backend/
  Separate Python service for AI/ML operations. Communicates with main backend via HTTP.


IMPORTANT FILES
---------------

frontend/src/App.jsx
  Defines all routes and which components render for each URL.

backend/server.js
  Main entry point. Sets up Express, connects to MongoDB, registers routes, and starts Socket.IO.

backend/lib/database.js
  MongoDB connection logic. Called once when server starts.

backend/socket/index.js
  WebSocket event handlers for real-time messaging.


HOW DATA FLOWS
--------------

1. User Action (Frontend)
   User clicks button or submits form

2. API Call (Frontend)
   Axios sends HTTP request to backend

3. Route Handler (Backend)
   Express route receives request

4. Middleware (Backend)
   Authentication checks run

5. Controller (Backend)
   Business logic executes

6. Database (MongoDB)
   Data is read/written

7. Response (Backend)
   JSON response sent back

8. State Update (Frontend)
   Zustand store updates

9. UI Re-render (React)
   Component shows new data


REAL-TIME MESSAGING FLOW
-------------------------

1. User sends message (Frontend)
2. Socket.IO emits event to server
3. Server receives event (backend/socket/index.js)
4. Message saved to MongoDB
5. Server emits event to recipient
6. Recipient's client receives event
7. Message appears in chat instantly


AI SERVICE FLOW
---------------

1. User starts exercise (Frontend)
2. Camera captures video frames
3. Frames sent to FastAPI service
4. MediaPipe detects pose keypoints
5. Exercise analysis calculates score
6. Results sent back to frontend
7. Real-time feedback displayed


AUTHENTICATION FLOW
-------------------

1. User submits login form
2. Backend validates credentials
3. JWT token generated
4. Token stored in HTTP-only cookie
5. Frontend stores user data in Zustand
6. Protected routes check token
7. Middleware verifies token on each request


GETTING STARTED
---------------

1. Clone the repository
2. Install dependencies:
   - cd frontend && npm install
   - cd backend && npm install
   - cd fastapi_backend && pip install -r requirements.txt

3. Set up environment variables:
   - Create .env in backend/
   - Create .env in fastapi_backend/

4. Start services:
   - Frontend: npm run dev (port 5173)
   - Backend: npm run dev (port 5000)
   - AI Service: uvicorn main:app --reload (port 8000)

5. Open http://localhost:5173


COMMON TASKS
------------

Add a new page:
1. Create component in frontend/src/pages/
2. Add route in frontend/src/App.jsx

Add a new API endpoint:
1. Create controller function in backend/controllers/
2. Add route in backend/routes/
3. Register route in backend/server.js

Add a new database model:
1. Create schema in backend/models/
2. Import in controller where needed

Add authentication to a route:
1. Import middleware in route file
2. Add middleware to route definition
