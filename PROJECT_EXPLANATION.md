# Resume Builder - Complete Project Explanation

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [System Architecture](#system-architecture)
4. [Database Schema](#database-schema)
5. [Frontend Architecture](#frontend-architecture)
6. [Backend Architecture](#backend-architecture)
7. [Key Features Explained](#key-features-explained)
8. [Data Flow](#data-flow)
9. [Authentication Flow](#authentication-flow)
10. [API Endpoints](#api-endpoints)
11. [File Structure](#file-structure)

---

## 🎯 Project Overview

**Resume Builder** is a full-stack web application that helps users create, customize, and manage professional resumes. It's like Google Docs but specifically designed for resumes with AI-powered features.

### What Does This Project Do?
- **Create Resumes**: Users can create multiple resumes from scratch
- **Upload Existing Resumes**: Upload PDF resumes and AI automatically extracts the data
- **Multiple Templates**: Choose from 4 different professional templates
- **Customize**: Change colors, layouts, and content
- **AI Enhancement**: AI improves your resume's professional summary and job descriptions
- **Share**: Make resumes public and share them with others
- **Download**: Download resumes as PDF
- **Image Upload**: Upload profile pictures with background removal

---

## 🛠️ Technology Stack

### Frontend (Client)
- **React 19.1.1**: JavaScript library for building user interfaces
- **Vite**: Modern, fast build tool and development server
- **React Router DOM**: For navigation between pages
- **Redux Toolkit**: State management (stores user authentication data)
- **Axios**: HTTP client for making API calls to the backend
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library
- **React Hot Toast**: For showing notifications
- **react-pdftotext**: Extracts text from PDF files

### Backend (Server)
- **Node.js**: JavaScript runtime environment
- **Express.js**: Web application framework
- **MongoDB**: NoSQL database (stores users and resumes)
- **Mongoose**: MongoDB object modeling for Node.js
- **JWT (jsonwebtoken)**: For authentication tokens
- **bcrypt**: Password hashing for security
- **OpenAI API**: AI integration for resume enhancement
- **ImageKit**: Image hosting and manipulation (removes backgrounds)
- **Multer**: File upload handling
- **CORS**: Cross-Origin Resource Sharing
- **dotenv**: Environment variable management

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER'S BROWSER                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   React Frontend (Vite)                   │  │
│  │                                                            │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │  │
│  │  │   Home   │  │  Login   │  │Dashboard │  │  Builder │ │  │
│  │  │   Page   │  │   Page   │  │   Page   │  │   Page   │ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │  │
│  │                                                            │  │
│  │  ┌──────────────────────────────────────────────────────┐ │  │
│  │  │            Redux Store (Auth State)                  │ │  │
│  │  └──────────────────────────────────────────────────────┘ │  │
│  │                                                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              ↕                                  │
│                        HTTP Requests                            │
│                        (Axios API)                              │
└─────────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────────┐
│                      Express.js Backend                         │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    API Routes                             │  │
│  │  • /api/users    - User authentication & data            │  │
│  │  • /api/resumes  - Resume CRUD operations                │  │
│  │  • /api/ai       - AI enhancement features               │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              ↕                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Controllers                             │  │
│  │  • userController.js    - User logic                     │  │
│  │  • resumeController.js  - Resume logic                   │  │
│  │  • aiController.js      - AI logic                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              ↕                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Middleware                             │  │
│  │  • authMiddleware.js - Verifies JWT tokens               │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              ↕                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Models (Mongoose)                       │  │
│  │  • User.js    - User schema                              │  │
│  │  • Resume.js  - Resume schema                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              ↕                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────────┐
│                      External Services                          │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   MongoDB    │  │  OpenAI API  │  │  ImageKit    │         │
│  │   Database   │  │  (AI Model)  │  │  (Images)    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💾 Database Schema

### User Collection
```javascript
{
  _id: ObjectId,                    // Unique user ID (auto-generated)
  name: String (required),          // User's full name
  email: String (required, unique), // User's email (must be unique)
  password: String (required),      // Hashed password (bcrypt)
  createdAt: Date,                  // Account creation date
  updatedAt: Date                   // Last update date
}
```

### Resume Collection
```javascript
{
  _id: ObjectId,                           // Unique resume ID
  userId: ObjectId (ref: User),            // Links to User collection
  title: String (default: "Untitled"),     // Resume title
  public: Boolean (default: false),        // Is resume shareable?
  template: String (default: "classic"),   // Template name
  accent_color: String (default: "#3B82F6"), // Theme color
  
  professional_summary: String,            // Career summary
  
  skills: [String],                        // Array of skills
  
  personal_info: {
    image: String,                         // Profile picture URL
    full_name: String,
    profession: String,
    email: String,
    phone: String,
    location: String,
    linkedin: String,
    website: String
  },
  
  experience: [{
    company: String,
    position: String,
    start_date: String,
    end_date: String,
    description: String,
    is_current: Boolean                    // Currently working here?
  }],
  
  project: [{
    name: String,
    type: String,
    description: String
  }],
  
  education: [{
    institution: String,
    degree: String,
    field: String,
    graduation_date: String,
    gpa: String
  }],
  
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🎨 Frontend Architecture

### File Structure
```
client/
├── src/
│   ├── app/
│   │   ├── store.js                    # Redux store configuration
│   │   └── features/
│   │       └── authSlice.js            # Authentication state management
│   │
│   ├── assets/
│   │   ├── assets.js                   # Images and constants
│   │   └── templates/                  # Resume template components
│   │       ├── ClassicTemplate.jsx
│   │       ├── ModernTemplate.jsx
│   │       ├── MinimalTemplate.jsx
│   │       └── MinimalImageTemplate.jsx
│   │
│   ├── components/
│   │   ├── Navbar.jsx                  # Navigation bar
│   │   ├── Loader.jsx                  # Loading spinner
│   │   ├── ResumePreview.jsx           # Resume preview renderer
│   │   ├── TemplateSelector.jsx        # Template picker
│   │   ├── ColorPicker.jsx             # Color picker
│   │   ├── PersonalInfoForm.jsx        # Personal info form
│   │   ├── ProfessionalSummaryForm.jsx # Summary form
│   │   ├── ExperienceForm.jsx          # Work experience form
│   │   ├── EducationForm.jsx           # Education form
│   │   ├── ProjectForm.jsx             # Projects form
│   │   ├── SkillsForm.jsx              # Skills form
│   │   ├── home/                       # Home page components
│   │   │   ├── Banner.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── Features.jsx
│   │   │   ├── Testimonial.jsx
│   │   │   ├── CallToAction.jsx
│   │   │   └── Footer.jsx
│   │   └── templates/                  # Template components
│   │
│   ├── configs/
│   │   └── api.js                      # Axios configuration
│   │
│   ├── pages/
│   │   ├── Home.jsx                    # Landing page
│   │   ├── Login.jsx                   # Login/Register page
│   │   ├── Layout.jsx                  # App layout wrapper
│   │   ├── Dashboard.jsx               # User dashboard
│   │   ├── ResumeBuilder.jsx           # Resume editor
│   │   └── Preview.jsx                 # Public resume view
│   │
│   ├── App.jsx                         # Main app component & routes
│   ├── main.jsx                        # App entry point
│   └── index.css                       # Global styles
│
├── public/                             # Static assets
├── index.html                          # HTML template
├── package.json                        # Dependencies
└── vite.config.js                      # Vite configuration
```

### Redux State Management

The app uses Redux Toolkit to manage **authentication state**:

```javascript
// Initial State
{
  token: null,          // JWT token for API requests
  user: null,           // User object (name, email, id)
  loading: true         // Loading state for initial auth check
}

// Actions
- login(token, user)    // Store token and user data
- logout()              // Clear token and user data
- setLoading(boolean)   // Update loading state
```

### Page Components Explained

#### 1. **Home.jsx** (Landing Page)
- **Purpose**: Marketing page for visitors
- **Components**: Banner, Hero, Features, Testimonials, Call-to-Action, Footer
- **No authentication required**

#### 2. **Login.jsx**
- **Purpose**: User registration and login
- **Features**:
  - Switch between login/register forms
  - Form validation
  - Stores JWT token in localStorage
  - Updates Redux state with user data
  - Redirects to dashboard after successful login

#### 3. **Dashboard.jsx**
- **Purpose**: User's resume management hub
- **Features**:
  - Create new resume (blank)
  - Upload existing PDF resume (AI extracts data)
  - View all user's resumes
  - Edit resume titles
  - Delete resumes
  - Click to open resume in builder

#### 4. **ResumeBuilder.jsx** (Main Editor)
- **Purpose**: Complete resume creation/editing interface
- **Layout**: Split screen (Form + Preview)
- **Features**:
  - 6 sections (Personal, Summary, Experience, Education, Projects, Skills)
  - Progress bar showing completion
  - Template selector
  - Color picker
  - Save changes button
  - Download as PDF
  - Share functionality
  - Public/Private toggle
  - Remove background option for profile images

#### 5. **Preview.jsx**
- **Purpose**: Public view of shared resumes
- **Access**: Anyone with the link (if resume is public)

---

## ⚙️ Backend Architecture

### File Structure
```
server/
├── configs/
│   ├── db.js                 # MongoDB connection
│   ├── ai.js                 # OpenAI configuration
│   ├── imageKit.js           # ImageKit configuration
│   └── multer.js             # File upload configuration
│
├── controllers/              # Business logic
│   ├── userController.js     # User operations
│   ├── resumeController.js   # Resume operations
│   └── aiController.js       # AI operations
│
├── middlewares/
│   └── authMiddleware.js     # JWT verification
│
├── models/                   # Database schemas
│   ├── User.js
│   └── Resume.js
│
├── routes/                   # API endpoints
│   ├── userRoutes.js
│   ├── resumeRoutes.js
│   └── aiRoutes.js
│
├── .env                      # Environment variables
├── package.json              # Dependencies
└── server.js                 # Main server file
```

### Environment Variables (.env)
```
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key_for_jwt
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

---

## 🔑 Key Features Explained

### 1. **User Authentication**

**Registration Process:**
1. User enters name, email, password
2. Backend checks if email already exists
3. Password is hashed using bcrypt (10 salt rounds)
4. User saved to MongoDB
5. JWT token generated (expires in 7 days)
6. Token sent to frontend
7. Frontend stores token in localStorage and Redux

**Login Process:**
1. User enters email, password
2. Backend finds user by email
3. Password compared with hashed password (bcrypt)
4. If valid, JWT token generated
5. Token sent to frontend

**Protected Routes:**
- Middleware checks for JWT token in request headers
- Token verified using JWT_SECRET
- If valid, userId extracted and attached to request
- If invalid, returns 401 Unauthorized

### 2. **Resume Creation**

**Blank Resume:**
1. User clicks "Create Resume"
2. Enters title
3. POST request to `/api/resumes/create`
4. New resume document created with default values
5. User redirected to builder page

### 3. **Resume Upload with AI** (Most Complex Feature!)

**Step-by-Step Process:**

1. **User uploads PDF**
   - File selected in Dashboard
   - `react-pdftotext` extracts text from PDF on the client-side

2. **Text sent to backend**
   - POST request to `/api/ai/upload-resume`
   - Contains: resume text + title

3. **AI Processing**
   - OpenAI API receives a **system prompt** and **user prompt**
   - System prompt: "You are an expert AI Agent to extract data from resume"
   - User prompt: "Extract data from this resume: [resume text]"
   - AI responds with structured JSON matching Resume schema

4. **Resume creation**
   - Backend parses AI's JSON response
   - Creates new Resume document in MongoDB
   - Returns resume ID

5. **Redirect**
   - User redirected to builder with pre-filled data

### 4. **Resume Editing & Saving**

**How saving works:**
1. User modifies resume data in forms
2. Data stored in React state (`resumeData`)
3. Clicks "Save Changes"
4. If profile image is uploaded:
   - Image sent to ImageKit
   - ImageKit processes: resize (300x300), crop face, remove background (optional)
   - Returns image URL
5. PUT request to `/api/resumes/update`
6. MongoDB document updated
7. Success toast notification

### 5. **AI Enhancement**

**Professional Summary Enhancement:**
1. User writes rough summary
2. Clicks "Enhance" button
3. POST to `/api/ai/enhance-pro-sum`
4. AI rewrites to be professional, ATS-friendly, 1-2 sentences
5. Enhanced text replaces original

**Job Description Enhancement:**
1. User writes job description
2. Clicks "Enhance" button
3. POST to `/api/ai/enhance-job-desc`
4. AI improves with action verbs, quantifiable results
5. Enhanced text shown to user

### 6. **Multiple Templates**

Templates available:
- **Classic**: Traditional format
- **Modern**: Sleek, contemporary design
- **Minimal**: Clean, simple layout
- **Minimal Image**: Minimal with large profile picture

User selects template → `resumeData.template` updates → `ResumePreview` renders correct component

### 7. **Download as PDF**

Uses browser's native print functionality:
1. User clicks "Download"
2. `window.print()` triggered
3. CSS `@media print` styles applied
4. Only resume preview visible
5. User saves as PDF

### 8. **Public Sharing**

1. User toggles "Public" button
2. `resumeData.public` changes to `true`
3. Resume accessible via `/view/:resumeId` without authentication
4. User can share link with recruiters

---

## 🔄 Data Flow

### Complete Flow: Creating and Editing a Resume

```
1. USER ACTION: Clicks "Create Resume"
   ↓
2. FRONTEND: Shows modal with title input
   ↓
3. USER ACTION: Enters title, clicks "Create"
   ↓
4. FRONTEND: 
   - axios.post('/api/resumes/create', {title})
   - Includes JWT token in headers
   ↓
5. BACKEND: 
   - authMiddleware verifies token
   - resumeController.createResume() runs
   - New Resume document created in MongoDB
   - Returns resume object
   ↓
6. FRONTEND:
   - Receives resume with _id
   - Navigates to /app/builder/:resumeId
   ↓
7. BUILDER PAGE LOADS:
   - useEffect runs
   - axios.get('/api/resumes/get/:resumeId')
   ↓
8. BACKEND:
   - Finds resume by ID and userId
   - Returns resume data
   ↓
9. FRONTEND:
   - setResumeData(response.resume)
   - Forms populate with data
   - Preview renders
   ↓
10. USER ACTION: Fills out forms
    ↓
11. FRONTEND: 
    - Each change updates local state
    - Preview updates in real-time
    ↓
12. USER ACTION: Clicks "Save Changes"
    ↓
13. FRONTEND:
    - Prepares FormData
    - Includes image file if uploaded
    - axios.put('/api/resumes/update', formData)
    ↓
14. BACKEND:
    - If image: uploads to ImageKit
    - Updates MongoDB document
    - Returns updated resume
    ↓
15. FRONTEND:
    - Updates local state
    - Shows success toast
```

---

## 🔐 Authentication Flow

### How JWT Token Works

```
┌──────────┐                              ┌──────────┐
│ Frontend │                              │ Backend  │
└────┬─────┘                              └────┬─────┘
     │                                         │
     │  1. POST /api/users/login              │
     │     {email, password}                  │
     │────────────────────────────────────────>│
     │                                         │
     │                                    2. Verify credentials
     │                                         │
     │                                    3. Generate JWT token
     │                                       jwt.sign({userId})
     │                                         │
     │  4. Response:                           │
     │     {token, user}                       │
     │<────────────────────────────────────────│
     │                                         │
5. Store in                                   │
   localStorage &                             │
   Redux                                      │
     │                                         │
     │  6. All future requests:               │
     │     headers: {Authorization: token}    │
     │────────────────────────────────────────>│
     │                                         │
     │                                    7. authMiddleware:
     │                                       jwt.verify(token)
     │                                       Extract userId
     │                                         │
     │  8. Response with user-specific data   │
     │<────────────────────────────────────────│
     │                                         │
```

---

## 📡 API Endpoints

### User Routes (`/api/users`)

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | `/register` | ❌ | Create new user account |
| POST | `/login` | ❌ | Login and get JWT token |
| GET | `/data` | ✅ | Get current user's data |
| GET | `/resumes` | ✅ | Get all user's resumes |

### Resume Routes (`/api/resumes`)

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | `/create` | ✅ | Create new blank resume |
| PUT | `/update` | ✅ | Update resume (with image upload) |
| DELETE | `/delete/:resumeId` | ✅ | Delete a resume |
| GET | `/get/:resumeId` | ✅ | Get resume by ID (private) |
| GET | `/public/:resumeId` | ❌ | Get public resume (shareable) |

### AI Routes (`/api/ai`)

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | `/enhance-pro-sum` | ✅ | Enhance professional summary |
| POST | `/enhance-job-desc` | ✅ | Enhance job description |
| POST | `/upload-resume` | ✅ | Upload PDF and extract with AI |

---

## 🗂️ File Structure Overview

```
resume-builder/
│
├── client/                          # Frontend (React + Vite)
│   ├── public/                      # Static files
│   ├── src/
│   │   ├── app/                     # Redux store
│   │   ├── assets/                  # Images, constants
│   │   ├── components/              # Reusable components
│   │   ├── configs/                 # API config
│   │   ├── pages/                   # Route pages
│   │   ├── App.jsx                  # Main component
│   │   └── main.jsx                 # Entry point
│   ├── package.json
│   └── vite.config.js
│
├── server/                          # Backend (Node.js + Express)
│   ├── configs/                     # Configuration files
│   ├── controllers/                 # Business logic
│   ├── middlewares/                 # Custom middleware
│   ├── models/                      # Database schemas
│   ├── routes/                      # API routes
│   ├── .env                         # Environment variables
│   ├── package.json
│   └── server.js                    # Entry point
│
└── How_To_Run_Project.pdf          # Setup instructions
```

---

## 🚀 How to Run the Project

### Prerequisites
- Node.js installed
- MongoDB database (local or MongoDB Atlas)
- OpenAI API key
- ImageKit account

### Setup Steps

**1. Clone and Install**
```bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

**2. Configure Environment Variables**

Create `server/.env`:
```
PORT=3000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
OPENAI_API_KEY=your_openai_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4
IMAGEKIT_PRIVATE_KEY=your_imagekit_key
```

Create `client/.env`:
```
VITE_API_URL=http://localhost:3000
```

**3. Run the Application**

Terminal 1 (Backend):
```bash
cd server
npm start
```

Terminal 2 (Frontend):
```bash
cd client
npm run dev
```

**4. Access the Application**
- Frontend: http://localhost:5173
- Backend: http://localhost:3000

---

## 🧩 How Components Connect

### Example: Editing Personal Info

```
1. PersonalInfoForm.jsx (Component)
   │
   │ User types in input field
   │
   ├─> onChange event triggered
   │
   └─> Calls: onChange({...data, full_name: e.target.value})
       │
       │ This onChange is a prop passed from parent
       │
       ↓
       
2. ResumeBuilder.jsx (Parent)
   │
   │ Receives onChange callback
   │
   ├─> setResumeData(prev => ({...prev, personal_info: data}))
   │
   │ State updates immediately
   │
   ├─> resumeData changed
   │
   └─> Triggers re-render
       │
       ↓
       
3. ResumePreview.jsx (Sibling)
   │
   │ Receives updated resumeData as prop
   │
   ├─> Passes to template component
   │
   └─> ClassicTemplate.jsx renders with new data
       │
       └─> User sees changes in real-time
```

---

## 🎓 Learning Summary

### What You Should Tell in Interviews

**"This is a full-stack resume builder application I worked on. Here's what it does:**

1. **User Management**: Users can register, login with JWT authentication, and manage multiple resumes
2. **Resume Creation**: Create from scratch or upload existing PDF resumes
3. **AI Integration**: Uses OpenAI to automatically extract data from PDFs and enhance resume content
4. **Real-time Preview**: Split-screen editor with live preview as you type
5. **Multiple Templates**: 4 different professional templates with customizable colors
6. **Image Processing**: Integrated ImageKit for profile pictures with background removal
7. **Sharing**: Users can make resumes public and share links
8. **PDF Download**: Export resumes as PDF using browser print

**Technology Stack:**
- Frontend: React, Redux, React Router, Tailwind CSS
- Backend: Node.js, Express, MongoDB, Mongoose
- APIs: OpenAI, ImageKit
- Security: JWT authentication, bcrypt password hashing

**Key Technical Challenges Solved:**
- Implemented PDF text extraction on the client-side
- Used AI to structure unstructured resume data
- Real-time form state management with preview sync
- Secure authentication flow with protected routes
- File upload with image processing
- Responsive design that works on all devices"

---

## 📚 Important Concepts to Understand

### 1. **Full-Stack Communication**
- Frontend makes HTTP requests (axios)
- Backend handles requests (Express routes)
- Data stored in MongoDB
- Responses sent back to frontend

### 2. **State Management**
- **Local State**: React useState for component-specific data
- **Global State**: Redux for authentication (shared across app)

### 3. **Authentication**
- Stateless authentication using JWT
- Token stored in localStorage (persists on refresh)
- Token sent with every API request
- Backend verifies token before processing

### 4. **RESTful API Design**
- GET: Retrieve data
- POST: Create new data
- PUT: Update existing data
- DELETE: Remove data

### 5. **React Component Patterns**
- **Props**: Data passed from parent to child
- **State**: Data managed within component
- **Callbacks**: Functions passed as props to handle events
- **useEffect**: Run code on component mount/update

---

## 🎯 Key Features Summary

✅ User authentication (register/login)
✅ Create multiple resumes
✅ Upload PDF and AI extracts data
✅ 6 sections (Personal, Summary, Experience, Education, Projects, Skills)
✅ 4 professional templates
✅ Customizable colors
✅ Profile picture upload with background removal
✅ AI-powered content enhancement
✅ Real-time preview
✅ Save resumes to database
✅ Public/private toggle
✅ Share resumes via link
✅ Download as PDF
✅ Edit resume titles
✅ Delete resumes

---

This project demonstrates proficiency in:
- Frontend development (React ecosystem)
- Backend development (Node.js/Express)
- Database design (MongoDB/Mongoose)
- API integration (OpenAI, ImageKit)
- Authentication & Security (JWT, bcrypt)
- State management (Redux)
- File handling (Multer, PDF processing)
- UI/UX design (Tailwind CSS)
- Full-stack architecture

---

**Created by**: Your friend
**Explained for**: Your interview preparation

Good luck! 🚀
