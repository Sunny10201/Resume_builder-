# Resume Builder - Detailed Architecture Diagrams

## 🏢 High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                            CLIENT SIDE                                  │
│                         (React Application)                             │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Landing Page (/)          Login/Register (/login)             │   │
│  │  ┌──────────────┐          ┌──────────────┐                   │   │
│  │  │   Hero       │          │  Auth Forms  │                   │   │
│  │  │   Features   │          │  Validation  │                   │   │
│  │  │   CTA        │          └──────┬───────┘                   │   │
│  │  └──────────────┘                 │                           │   │
│  │                                    │ Login Success             │   │
│  │                                    ↓                           │   │
│  │  Dashboard (/app)          Resume Builder (/app/builder/:id)  │   │
│  │  ┌──────────────┐          ┌──────────────────────────┐      │   │
│  │  │  Resume List │          │  ┌────────┐  ┌─────────┐ │      │   │
│  │  │  + Create    │          │  │  Form  │  │ Preview │ │      │   │
│  │  │  + Upload    │          │  │  Side  │  │  Side   │ │      │   │
│  │  │  + Delete    │          │  └────────┘  └─────────┘ │      │   │
│  │  └──────────────┘          └──────────────────────────┘      │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                      Redux Store (Global State)                  │  │
│  │  ┌────────────────────────────────────────────────────────┐    │  │
│  │  │  authSlice: { token, user, loading }                   │    │  │
│  │  └────────────────────────────────────────────────────────┘    │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                                    ║
                                    ║ HTTP Requests
                                    ║ (Axios + JWT Token)
                                    ║
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                            SERVER SIDE                                  │
│                        (Express.js Backend)                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                         API Endpoints                            │  │
│  │                                                                   │  │
│  │  POST /api/users/register    ─┐                                 │  │
│  │  POST /api/users/login        ├─→ userController                │  │
│  │  GET  /api/users/data         │                                 │  │
│  │  GET  /api/users/resumes      ┘                                 │  │
│  │                                                                   │  │
│  │  POST   /api/resumes/create   ─┐                                │  │
│  │  PUT    /api/resumes/update    ├─→ resumeController             │  │
│  │  DELETE /api/resumes/delete    │                                │  │
│  │  GET    /api/resumes/get       │                                │  │
│  │  GET    /api/resumes/public    ┘                                │  │
│  │                                                                   │  │
│  │  POST /api/ai/enhance-pro-sum ─┐                                │  │
│  │  POST /api/ai/enhance-job-desc ├─→ aiController                 │  │
│  │  POST /api/ai/upload-resume    ┘                                │  │
│  │                                                                   │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                    ║                                    │
│                                    ║ Authentication Middleware          │
│                                    ↓                                    │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              authMiddleware.js                                   │  │
│  │  • Verifies JWT token                                           │  │
│  │  • Extracts userId from token                                   │  │
│  │  • Attaches userId to request                                   │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                                    ║
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
        ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
        │   MongoDB    │  │  OpenAI API  │  │  ImageKit    │
        │   Database   │  │   (GPT-4)    │  │   Service    │
        │              │  │              │  │              │
        │  • Users     │  │  • Extract   │  │  • Upload    │
        │  • Resumes   │  │  • Enhance   │  │  • Process   │
        └──────────────┘  └──────────────┘  └──────────────┘
```

---

## 🔄 Data Flow: Creating a Resume from Uploaded PDF

```
┌─────────────┐
│    USER     │
└──────┬──────┘
       │
       │ 1. Clicks "Upload Resume"
       │    Selects PDF file
       ↓
┌─────────────────────┐
│   Dashboard.jsx     │
│   (React Component) │
└──────┬──────────────┘
       │
       │ 2. PDF file selected
       │    react-pdftotext extracts text
       ↓
┌──────────────────────────────────┐
│  Extracted Text (Client-side)   │
│  "John Doe                       │
│   Software Engineer              │
│   john@email.com                 │
│   Skills: React, Node.js..."     │
└──────┬───────────────────────────┘
       │
       │ 3. POST /api/ai/upload-resume
       │    { title, resumeText }
       │    Headers: { Authorization: JWT }
       ↓
┌─────────────────────────────────────┐
│   authMiddleware.js (Server)       │
│   • Verify JWT token                │
│   • Extract userId                  │
└──────┬──────────────────────────────┘
       │
       │ 4. Token valid, userId extracted
       ↓
┌─────────────────────────────────────┐
│   aiController.js                   │
│   uploadResume()                    │
└──────┬──────────────────────────────┘
       │
       │ 5. Prepare prompt for AI
       ↓
┌──────────────────────────────────────────────────────┐
│   OpenAI API Call                                     │
│                                                       │
│   System: "You are an expert to extract resume data" │
│                                                       │
│   User: "Extract data from: [resume text]           │
│          Return JSON in this format:                 │
│          { personal_info: {...},                     │
│            experience: [...],                        │
│            education: [...] }"                       │
└──────┬───────────────────────────────────────────────┘
       │
       │ 6. AI processes and returns structured JSON
       ↓
┌────────────────────────────────────────┐
│   AI Response (JSON)                   │
│   {                                    │
│     personal_info: {                   │
│       full_name: "John Doe",           │
│       email: "john@email.com",         │
│       phone: "+1234567890"             │
│     },                                 │
│     experience: [{                     │
│       company: "Tech Corp",            │
│       position: "Developer",           │
│       description: "Built apps..."     │
│     }],                                │
│     skills: ["React", "Node.js"]       │
│   }                                    │
└──────┬─────────────────────────────────┘
       │
       │ 7. Parse JSON response
       ↓
┌──────────────────────────────────────────┐
│   Resume.create() - Mongoose            │
│   • userId: from JWT                     │
│   • title: from request                  │
│   • ...parsedData (AI response)          │
└──────┬───────────────────────────────────┘
       │
       │ 8. Save to MongoDB
       ↓
┌──────────────────────────────────────────┐
│   MongoDB                                 │
│   New Resume Document Created             │
│   _id: "507f1f77bcf86cd799439011"        │
└──────┬───────────────────────────────────┘
       │
       │ 9. Return resume ID
       ↓
┌──────────────────────────────────────────┐
│   Response to Frontend                    │
│   { resumeId: "507f1f77..." }            │
└──────┬───────────────────────────────────┘
       │
       │ 10. Frontend receives ID
       ↓
┌──────────────────────────────────────────┐
│   Dashboard.jsx                           │
│   navigate(`/app/builder/${resumeId}`)   │
└──────┬───────────────────────────────────┘
       │
       │ 11. Redirect to Builder
       ↓
┌──────────────────────────────────────────┐
│   ResumeBuilder.jsx                       │
│   • Load resume data                      │
│   • Display in forms                      │
│   • Show preview                          │
└───────────────────────────────────────────┘
```

---

## 🔐 Authentication Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                      REGISTRATION FLOW                          │
└─────────────────────────────────────────────────────────────────┘

USER                 FRONTEND              BACKEND              DATABASE
 │                      │                      │                    │
 │ 1. Enter name,       │                      │                    │
 │    email, password   │                      │                    │
 ├─────────────────────>│                      │                    │
 │                      │                      │                    │
 │                      │ 2. POST /register    │                    │
 │                      │  {name, email, pwd}  │                    │
 │                      ├─────────────────────>│                    │
 │                      │                      │                    │
 │                      │               3. Check if email exists    │
 │                      │                      ├───────────────────>│
 │                      │                      │                    │
 │                      │                      │ 4. Email not found │
 │                      │                      │<───────────────────┤
 │                      │                      │                    │
 │                      │               5. Hash password            │
 │                      │                  bcrypt.hash(pwd, 10)     │
 │                      │                      │                    │
 │                      │               6. Create user              │
 │                      │                      ├───────────────────>│
 │                      │                      │                    │
 │                      │               7. Generate JWT             │
 │                      │                  jwt.sign({userId})       │
 │                      │                      │                    │
 │                      │  8. Response         │                    │
 │                      │  {token, user}       │                    │
 │                      │<─────────────────────┤                    │
 │                      │                      │                    │
 │      9. Store token  │                      │                    │
 │         in:          │                      │                    │
 │      • localStorage  │                      │                    │
 │      • Redux store   │                      │                    │
 │                      │                      │                    │
 │ 10. Redirect to      │                      │                    │
 │     Dashboard        │                      │                    │
 │<─────────────────────┤                      │                    │


┌─────────────────────────────────────────────────────────────────┐
│                        LOGIN FLOW                               │
└─────────────────────────────────────────────────────────────────┘

USER                 FRONTEND              BACKEND              DATABASE
 │                      │                      │                    │
 │ 1. Enter email,      │                      │                    │
 │    password          │                      │                    │
 ├─────────────────────>│                      │                    │
 │                      │                      │                    │
 │                      │ 2. POST /login       │                    │
 │                      │  {email, password}   │                    │
 │                      ├─────────────────────>│                    │
 │                      │                      │                    │
 │                      │               3. Find user by email       │
 │                      │                      ├───────────────────>│
 │                      │                      │                    │
 │                      │                      │ 4. User found      │
 │                      │                      │<───────────────────┤
 │                      │                      │                    │
 │                      │               5. Compare password         │
 │                      │                  bcrypt.compare()         │
 │                      │                      │                    │
 │                      │               6. Generate JWT             │
 │                      │                  jwt.sign({userId})       │
 │                      │                      │                    │
 │                      │  7. Response         │                    │
 │                      │  {token, user}       │                    │
 │                      │<─────────────────────┤                    │
 │                      │                      │                    │
 │      8. Store token  │                      │                    │
 │                      │                      │                    │
 │ 9. Redirect to       │                      │                    │
 │     Dashboard        │                      │                    │
 │<─────────────────────┤                      │                    │


┌─────────────────────────────────────────────────────────────────┐
│                   PROTECTED REQUEST FLOW                        │
└─────────────────────────────────────────────────────────────────┘

USER                 FRONTEND              BACKEND              DATABASE
 │                      │                      │                    │
 │ 1. Click "Save"      │                      │                    │
 ├─────────────────────>│                      │                    │
 │                      │                      │                    │
 │                      │ 2. PUT /resumes/update                    │
 │                      │  Headers: {           │                   │
 │                      │   Authorization: JWT  │                   │
 │                      │  }                    │                   │
 │                      ├─────────────────────>│                    │
 │                      │                      │                    │
 │                      │               3. authMiddleware           │
 │                      │                  jwt.verify(token)        │
 │                      │                      │                    │
 │                      │               4. Extract userId           │
 │                      │                  req.userId = decoded.id  │
 │                      │                      │                    │
 │                      │               5. Update resume            │
 │                      │                      ├───────────────────>│
 │                      │                      │                    │
 │                      │  6. Response         │                    │
 │                      │  {message, resume}   │                    │
 │                      │<─────────────────────┤                    │
 │                      │                      │                    │
 │ 7. Success toast     │                      │                    │
 │<─────────────────────┤                      │                    │
```

---

## 🎨 Component Hierarchy

```
App.jsx (Root)
│
├─── BrowserRouter
│    │
│    ├─── Redux Provider (store)
│    │    │
│    │    └─── Routes
│    │         │
│    │         ├─── Route: /
│    │         │    └─── Home.jsx
│    │         │         ├─── Banner.jsx
│    │         │         ├─── Hero.jsx
│    │         │         ├─── Features.jsx
│    │         │         ├─── Testimonial.jsx
│    │         │         ├─── CallToAction.jsx
│    │         │         └─── Footer.jsx
│    │         │
│    │         ├─── Route: /app
│    │         │    └─── Layout.jsx
│    │         │         ├─── Navbar.jsx
│    │         │         └─── Outlet
│    │         │              │
│    │         │              ├─── Index Route
│    │         │              │    └─── Dashboard.jsx
│    │         │              │         ├─── Create Resume Modal
│    │         │              │         ├─── Upload Resume Modal
│    │         │              │         └─── Resume Cards
│    │         │              │
│    │         │              └─── Route: builder/:resumeId
│    │         │                   └─── ResumeBuilder.jsx
│    │         │                        ├─── Left Panel (Forms)
│    │         │                        │    ├─── TemplateSelector.jsx
│    │         │                        │    ├─── ColorPicker.jsx
│    │         │                        │    ├─── PersonalInfoForm.jsx
│    │         │                        │    ├─── ProfessionalSummaryForm.jsx
│    │         │                        │    ├─── ExperienceForm.jsx
│    │         │                        │    ├─── EducationForm.jsx
│    │         │                        │    ├─── ProjectForm.jsx
│    │         │                        │    └─── SkillsForm.jsx
│    │         │                        │
│    │         │                        └─── Right Panel (Preview)
│    │         │                             └─── ResumePreview.jsx
│    │         │                                  ├─── ClassicTemplate.jsx
│    │         │                                  ├─── ModernTemplate.jsx
│    │         │                                  ├─── MinimalTemplate.jsx
│    │         │                                  └─── MinimalImageTemplate.jsx
│    │         │
│    │         └─── Route: /view/:resumeId
│    │              └─── Preview.jsx
│    │                   └─── ResumePreview.jsx
│    │
│    └─── Toaster (react-hot-toast)
```

---

## 💾 Database Schema Relationships

```
┌────────────────────────────────────┐
│          Users Collection          │
├────────────────────────────────────┤
│  _id: ObjectId                     │
│  name: String                      │
│  email: String (unique)            │
│  password: String (hashed)         │
│  createdAt: Date                   │
│  updatedAt: Date                   │
└────────────┬───────────────────────┘
             │
             │ One-to-Many Relationship
             │ (One User → Many Resumes)
             │
             ↓
┌────────────────────────────────────┐
│        Resumes Collection          │
├────────────────────────────────────┤
│  _id: ObjectId                     │
│  userId: ObjectId ───────────────► (References User._id)
│  title: String                     │
│  public: Boolean                   │
│  template: String                  │
│  accent_color: String              │
│  professional_summary: String      │
│  skills: [String]                  │
│                                    │
│  personal_info: {                  │
│    image: String,                  │
│    full_name: String,              │
│    profession: String,             │
│    email: String,                  │
│    phone: String,                  │
│    location: String,               │
│    linkedin: String,               │
│    website: String                 │
│  }                                 │
│                                    │
│  experience: [{                    │
│    company: String,                │
│    position: String,               │
│    start_date: String,             │
│    end_date: String,               │
│    description: String,            │
│    is_current: Boolean             │
│  }]                                │
│                                    │
│  project: [{                       │
│    name: String,                   │
│    type: String,                   │
│    description: String             │
│  }]                                │
│                                    │
│  education: [{                     │
│    institution: String,            │
│    degree: String,                 │
│    field: String,                  │
│    graduation_date: String,        │
│    gpa: String                     │
│  }]                                │
│                                    │
│  createdAt: Date                   │
│  updatedAt: Date                   │
└────────────────────────────────────┘

Example Query:
Resume.find({ userId: "507f1f77..." })
└─→ Returns all resumes for specific user
```

---

## 🔄 Real-Time Preview Flow

```
┌──────────────────────────────────────────────────────────────────┐
│              How Live Preview Works                              │
└──────────────────────────────────────────────────────────────────┘

ResumeBuilder.jsx (Parent Component)
│
├─── State: const [resumeData, setResumeData] = useState({...})
│
├─── Left Side: Forms                    Right Side: Preview
│    │                                   │
│    ├─── PersonalInfoForm              └─── ResumePreview
│    │    │                                   │
│    │    └─── <input                        └─── ClassicTemplate
│    │          value={data.full_name}            │
│    │          onChange={(e) =>                  └─── Displays:
│    │            onChange({                           {resumeData.personal_info.full_name}
│    │              ...data,
│    │              full_name: e.target.value
│    │            })
│    │          }/>
│    │
│    └─── Callback: onChange={(data) =>
│              setResumeData(prev => ({
│                ...prev,
│                personal_info: data
│              }))
│            }
│
│
│ Flow:
│ 1. User types "John" in input field
│ 2. onChange event fires
│ 3. PersonalInfoForm calls onChange callback
│ 4. ResumeBuilder updates resumeData state
│ 5. React re-renders both components
│ 6. ResumePreview receives new resumeData prop
│ 7. Template displays "John" immediately
│
│ This happens for every keystroke! (Real-time)
```

---

## 🖼️ Image Upload & Processing Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Image Upload with Background Removal               │
└─────────────────────────────────────────────────────────────────┘

USER                FRONTEND           BACKEND            IMAGEKIT
 │                     │                  │                  │
 │ 1. Select image     │                  │                  │
 │    from device      │                  │                  │
 ├────────────────────>│                  │                  │
 │                     │                  │                  │
 │                2. Store in state       │                  │
 │                   as File object       │                  │
 │                     │                  │                  │
 │ 3. Toggle           │                  │                  │
 │    "Remove BG"      │                  │                  │
 ├────────────────────>│                  │                  │
 │                     │                  │                  │
 │ 4. Click "Save"     │                  │                  │
 ├────────────────────>│                  │                  │
 │                     │                  │                  │
 │                 5. Create FormData     │                  │
 │                   - resumeId           │                  │
 │                   - resumeData         │                  │
 │                   - image file         │                  │
 │                   - removeBackground   │                  │
 │                     │                  │                  │
 │                     │ 6. PUT /update   │                  │
 │                     │   (multipart)    │                  │
 │                     ├─────────────────>│                  │
 │                     │                  │                  │
 │                     │          7. Multer processes file   │
 │                     │             (saves temporarily)     │
 │                     │                  │                  │
 │                     │          8. Read file stream        │
 │                     │                  │                  │
 │                     │          9. Upload to ImageKit      │
 │                     │                  ├─────────────────>│
 │                     │                  │                  │
 │                     │                  │  10. ImageKit    │
 │                     │                  │      processes:  │
 │                     │                  │      • Resize    │
 │                     │                  │        300x300   │
 │                     │                  │      • Crop face │
 │                     │                  │      • Remove BG │
 │                     │                  │        (if true) │
 │                     │                  │                  │
 │                     │          11. Returns image URL      │
 │                     │                  │<─────────────────┤
 │                     │                  │                  │
 │                     │          12. Update MongoDB         │
 │                     │              with image URL         │
 │                     │                  │                  │
 │                     │  13. Response    │                  │
 │                     │   {resume}       │                  │
 │                     │<─────────────────┤                  │
 │                     │                  │                  │
 │  14. Display        │                  │                  │
 │      new image      │                  │                  │
 │<────────────────────┤                  │                  │
```

---

## 🤖 AI Enhancement Flow

```
┌─────────────────────────────────────────────────────────────────┐
│          AI-Powered Content Enhancement                         │
└─────────────────────────────────────────────────────────────────┘

USER                FRONTEND           BACKEND            OPENAI
 │                     │                  │                  │
 │ 1. Write rough      │                  │                  │
 │    summary:         │                  │                  │
 │    "I am a dev      │                  │                  │
 │     who codes"      │                  │                  │
 ├────────────────────>│                  │                  │
 │                     │                  │                  │
 │ 2. Click            │                  │                  │
 │    "Enhance"        │                  │                  │
 ├────────────────────>│                  │                  │
 │                     │                  │                  │
 │                     │ 3. POST /enhance │                  │
 │                     │   {userContent}  │                  │
 │                     ├─────────────────>│                  │
 │                     │                  │                  │
 │                     │          4. Prepare AI prompt       │
 │                     │             System: "Expert..."    │
 │                     │             User: "Enhance..."     │
 │                     │                  │                  │
 │                     │          5. Call OpenAI API         │
 │                     │                  ├─────────────────>│
 │                     │                  │                  │
 │                     │                  │  6. GPT-4        │
 │                     │                  │     processes    │
 │                     │                  │                  │
 │                     │          7. Enhanced text           │
 │                     │             "Results-driven..."    │
 │                     │                  │<─────────────────┤
 │                     │                  │                  │
 │                     │  8. Response     │                  │
 │                     │   {enhancedText} │                  │
 │                     │<─────────────────┤                  │
 │                     │                  │                  │
 │  9. Display         │                  │                  │
 │     enhanced text   │                  │                  │
 │     in textarea     │                  │                  │
 │<────────────────────┤                  │                  │
 │                     │                  │                  │
 │ 10. User can        │                  │                  │
 │     accept or edit  │                  │                  │
```

---

## 📱 Responsive Design Structure

```
┌────────────────────────────────────────────────────────────────┐
│                    Desktop View (1024px+)                      │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                        Navbar                             │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌────────────────────┬────────────────────────────────────┐  │
│  │                    │                                    │  │
│  │   Form Panel       │      Preview Panel                │  │
│  │   (40% width)      │      (60% width)                  │  │
│  │                    │                                    │  │
│  │  • Template        │      ┌──────────────────┐         │  │
│  │  • Color           │      │                  │         │  │
│  │  • Forms           │      │   Live Preview   │         │  │
│  │    - Personal      │      │   of Resume      │         │  │
│  │    - Summary       │      │                  │         │  │
│  │    - Experience    │      │                  │         │  │
│  │    - Education     │      │                  │         │  │
│  │    - Projects      │      │                  │         │  │
│  │    - Skills        │      │                  │         │  │
│  │                    │      └──────────────────┘         │  │
│  │  • Save Button     │                                    │  │
│  │                    │                                    │  │
│  └────────────────────┴────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘


┌────────────────────────────────────────────────────────────────┐
│                    Mobile View (<1024px)                       │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                        Navbar                             │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                                                           │ │
│  │               Form Panel                                  │ │
│  │               (Full width)                                │ │
│  │                                                           │ │
│  │  • Template Selector                                      │ │
│  │  • Color Picker                                           │ │
│  │  • Forms                                                  │ │
│  │    - Personal Info                                        │ │
│  │    - Summary                                              │ │
│  │    - Experience                                           │ │
│  │    - Education                                            │ │
│  │    - Projects                                             │ │
│  │    - Skills                                               │ │
│  │                                                           │ │
│  │  • Save Button                                            │ │
│  │                                                           │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                                                           │ │
│  │             Preview Panel                                 │ │
│  │             (Full width, below forms)                     │ │
│  │                                                           │ │
│  │  ┌────────────────────────────────────────────────────┐  │ │
│  │  │                                                     │  │ │
│  │  │            Live Preview                             │  │ │
│  │  │                                                     │  │ │
│  │  └────────────────────────────────────────────────────┘  │ │
│  │                                                           │ │
│  └──────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘

Tailwind CSS classes used:
- lg:grid-cols-12  → Desktop: 12-column grid
- lg:col-span-5    → Form takes 5 columns
- lg:col-span-7    → Preview takes 7 columns
- max-lg:mt-6      → Mobile: margin top
```

---

This architecture ensures:
✅ Scalability
✅ Maintainability  
✅ Security
✅ Performance
✅ User Experience
