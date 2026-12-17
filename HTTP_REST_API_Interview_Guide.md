# HTTP Requests & RESTful APIs - Complete Interview Guide

## Table of Contents
1. [HTTP Protocol - Core Concepts](#http-protocol---core-concepts)
2. [HTTP Methods/Verbs](#http-methodsverbs)
3. [HTTP Status Codes](#http-status-codes)
4. [HTTP Headers](#http-headers)
5. [RESTful API Principles](#restful-api-principles)
6. [API Design Best Practices](#api-design-best-practices)
7. [Authentication & Authorization](#authentication--authorization)
8. [Interview Questions & Answers](#interview-questions--answers)

---

## HTTP Protocol - Core Concepts

### What is HTTP?
**HTTP (HyperText Transfer Protocol)** is an application-layer protocol used for transmitting hypermedia documents (like HTML). It's the foundation of data communication on the World Wide Web.

### Key Characteristics:
- **Stateless**: Each request is independent; the server doesn't retain session information between requests
- **Client-Server Architecture**: Clear separation between client (requester) and server (responder)
- **Text-Based**: Human-readable format (though HTTP/2 uses binary)
- **Request-Response Model**: Client sends request, server sends response

### HTTP Request Structure:
```
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Length: 45

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Components:**
1. **Request Line**: Method, URI, HTTP Version
2. **Headers**: Metadata about the request
3. **Empty Line**: Separator
4. **Body**: Optional data payload

### HTTP Response Structure:
```
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/123
Content-Length: 78

{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

**Components:**
1. **Status Line**: HTTP Version, Status Code, Reason Phrase
2. **Headers**: Metadata about the response
3. **Empty Line**: Separator
4. **Body**: Response data

---

## HTTP Methods/Verbs

### 1. GET
**Purpose**: Retrieve data from the server

**Characteristics:**
- Safe: Doesn't modify server state
- Idempotent: Multiple identical requests have the same effect
- Cacheable: Responses can be cached
- No request body (data passed via URL parameters)

**Syntax Examples:**
```http
GET /api/users HTTP/1.1
Host: api.example.com

GET /api/users/123 HTTP/1.1
Host: api.example.com

GET /api/users?role=admin&page=2&limit=10 HTTP/1.1
Host: api.example.com
```

**JavaScript (Fetch API):**
```javascript
fetch('https://api.example.com/api/users/123', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN',
    'Accept': 'application/json'
  }
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

**Node.js (Axios):**
```javascript
const axios = require('axios');

axios.get('https://api.example.com/api/users/123', {
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN'
  }
})
  .then(response => console.log(response.data))
  .catch(error => console.error('Error:', error));
```

---

### 2. POST
**Purpose**: Create new resources on the server

**Characteristics:**
- Not safe: Modifies server state
- Not idempotent: Multiple requests create multiple resources
- Not cacheable by default
- Has request body with data

**Syntax Examples:**
```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 67

{
  "name": "Jane Smith",
  "email": "jane@example.com",
  "role": "admin"
}
```

**JavaScript (Fetch API):**
```javascript
fetch('https://api.example.com/api/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: JSON.stringify({
    name: 'Jane Smith',
    email: 'jane@example.com',
    role: 'admin'
  })
})
  .then(response => response.json())
  .then(data => console.log('Created:', data))
  .catch(error => console.error('Error:', error));
```

**Node.js (Express Server):**
```javascript
app.post('/api/users', (req, res) => {
  const { name, email, role } = req.body;
  
  // Create user in database
  const newUser = {
    id: generateId(),
    name,
    email,
    role,
    createdAt: new Date().toISOString()
  };
  
  // Save to database
  database.users.push(newUser);
  
  res.status(201).json(newUser);
});
```

---

### 3. PUT
**Purpose**: Update/replace an entire resource

**Characteristics:**
- Not safe: Modifies server state
- Idempotent: Multiple identical requests have the same effect
- Replaces entire resource
- Requires complete resource representation

**Syntax Examples:**
```http
PUT /api/users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "id": 123,
  "name": "John Updated",
  "email": "john.updated@example.com",
  "role": "admin",
  "active": true
}
```

**JavaScript:**
```javascript
fetch('https://api.example.com/api/users/123', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: JSON.stringify({
    name: 'John Updated',
    email: 'john.updated@example.com',
    role: 'admin',
    active: true
  })
})
  .then(response => response.json())
  .then(data => console.log('Updated:', data));
```

---

### 4. PATCH
**Purpose**: Partially update a resource

**Characteristics:**
- Not safe: Modifies server state
- Not necessarily idempotent (depends on implementation)
- Updates only specified fields
- More efficient than PUT for partial updates

**Syntax Examples:**
```http
PATCH /api/users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "email": "newemail@example.com"
}
```

**JavaScript:**
```javascript
fetch('https://api.example.com/api/users/123', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_TOKEN'
  },
  body: JSON.stringify({
    email: 'newemail@example.com'
  })
})
  .then(response => response.json())
  .then(data => console.log('Patched:', data));
```

**Express Implementation:**
```javascript
app.patch('/api/users/:id', (req, res) => {
  const userId = req.params.id;
  const updates = req.body;
  
  const user = database.users.find(u => u.id == userId);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  // Apply partial updates
  Object.assign(user, updates);
  
  res.json(user);
});
```

---

### 5. DELETE
**Purpose**: Remove a resource from the server

**Characteristics:**
- Not safe: Modifies server state
- Idempotent: Deleting same resource multiple times has same effect
- May or may not have a response body

**Syntax Examples:**
```http
DELETE /api/users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_TOKEN
```

**JavaScript:**
```javascript
fetch('https://api.example.com/api/users/123', {
  method: 'DELETE',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN'
  }
})
  .then(response => {
    if (response.status === 204) {
      console.log('Deleted successfully');
    }
  });
```

---

### 6. HEAD
**Purpose**: Same as GET but retrieves only headers, no body

**Use Cases:**
- Check if resource exists
- Get metadata without downloading full content
- Check resource modification date

**Syntax:**
```http
HEAD /api/users/123 HTTP/1.1
Host: api.example.com
```

---

### 7. OPTIONS
**Purpose**: Describe communication options for target resource

**Use Cases:**
- CORS preflight requests
- Discover allowed methods on a resource

**Syntax:**
```http
OPTIONS /api/users HTTP/1.1
Host: api.example.com
```

**Response:**
```http
HTTP/1.1 200 OK
Allow: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Origin: *
```

---

## HTTP Status Codes

### 1xx - Informational
- **100 Continue**: Client should continue with request
- **101 Switching Protocols**: Server switching protocols per request

### 2xx - Success
- **200 OK**: Request succeeded (GET, PUT, PATCH)
- **201 Created**: Resource created successfully (POST)
- **202 Accepted**: Request accepted for processing (async operations)
- **204 No Content**: Success but no content to return (DELETE)

### 3xx - Redirection
- **301 Moved Permanently**: Resource permanently moved to new URL
- **302 Found**: Temporary redirect
- **304 Not Modified**: Cached version is still valid
- **307 Temporary Redirect**: Temporary redirect, preserve method
- **308 Permanent Redirect**: Permanent redirect, preserve method

### 4xx - Client Errors
- **400 Bad Request**: Invalid request syntax/data
- **401 Unauthorized**: Authentication required or failed
- **403 Forbidden**: Client authenticated but lacks permission
- **404 Not Found**: Resource doesn't exist
- **405 Method Not Allowed**: HTTP method not supported for resource
- **409 Conflict**: Request conflicts with current state (duplicate entry)
- **422 Unprocessable Entity**: Valid syntax but semantic errors
- **429 Too Many Requests**: Rate limit exceeded

### 5xx - Server Errors
- **500 Internal Server Error**: Generic server error
- **501 Not Implemented**: Server doesn't support functionality
- **502 Bad Gateway**: Invalid response from upstream server
- **503 Service Unavailable**: Server temporarily unavailable
- **504 Gateway Timeout**: Upstream server timeout

**Example Usage:**
```javascript
app.post('/api/users', async (req, res) => {
  try {
    const { email } = req.body;
    
    // Validation error
    if (!email) {
      return res.status(400).json({ 
        error: 'Email is required' 
      });
    }
    
    // Check if exists
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(409).json({ 
        error: 'User already exists' 
      });
    }
    
    // Create user
    const user = await User.create(req.body);
    res.status(201).json(user);
    
  } catch (error) {
    res.status(500).json({ 
      error: 'Internal server error' 
    });
  }
});
```

---

## HTTP Headers

### Request Headers

**1. Content-Type**
Indicates the media type of request body
```http
Content-Type: application/json
Content-Type: application/x-www-form-urlencoded
Content-Type: multipart/form-data
Content-Type: text/html
```

**2. Authorization**
Contains credentials for authentication
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
Authorization: API-Key YOUR_API_KEY
```

**3. Accept**
Tells server what content types client can handle
```http
Accept: application/json
Accept: text/html, application/xml
Accept: */*
```

**4. User-Agent**
Identifies the client application
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/91.0
```

**5. Cache-Control**
Directives for caching mechanisms
```http
Cache-Control: no-cache
Cache-Control: max-age=3600
Cache-Control: no-store
```

**6. Cookie**
Contains stored HTTP cookies
```http
Cookie: sessionId=abc123; userId=456
```

### Response Headers

**1. Content-Type**
Indicates media type of response body
```http
Content-Type: application/json; charset=utf-8
```

**2. Content-Length**
Size of response body in bytes
```http
Content-Length: 1234
```

**3. Set-Cookie**
Sends cookies to client
```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict
```

**4. Location**
Used with 3xx redirects or 201 Created
```http
Location: /api/users/123
```

**5. Access-Control-Allow-Origin (CORS)**
Specifies allowed origins for cross-origin requests
```http
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Origin: *
```

**6. ETag**
Identifier for specific version of resource
```http
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
```

**7. Cache-Control**
Caching directives
```http
Cache-Control: public, max-age=3600
```

---

## RESTful API Principles

### What is REST?
**REST (Representational State Transfer)** is an architectural style for designing networked applications. It relies on stateless, client-server communication using standard HTTP methods.

### Six Guiding Constraints of REST:

#### 1. Client-Server Architecture
Separation of concerns: UI and data storage are independent

**Benefits:**
- Independent evolution of client and server
- Improved portability
- Scalability

#### 2. Stateless
Each request contains all information needed to process it

**Example:**
```javascript
// Bad - Stateful (server remembers state)
POST /api/login
POST /api/get-user-data  // Relies on previous login

// Good - Stateless
POST /api/login  // Returns token
GET /api/users/123
Authorization: Bearer TOKEN  // Each request is self-contained
```

#### 3. Cacheable
Responses must define themselves as cacheable or non-cacheable

**Example:**
```http
HTTP/1.1 200 OK
Cache-Control: max-age=3600
ETag: "abc123"
```

#### 4. Uniform Interface
Consistent, standardized way of communicating

**Four Sub-Constraints:**
- Resource identification (URIs)
- Resource manipulation through representations
- Self-descriptive messages
- HATEOAS (Hypermedia as the Engine of Application State)

#### 5. Layered System
Client doesn't know if connected to end server or intermediary

**Benefits:**
- Load balancing
- Shared caching
- Security layers

#### 6. Code on Demand (Optional)
Server can extend client functionality by transferring executable code

---

## API Design Best Practices

### 1. Resource Naming

**Use Nouns, Not Verbs:**
```
✅ Good:
GET    /api/users
POST   /api/users
GET    /api/users/123
PUT    /api/users/123
DELETE /api/users/123

❌ Bad:
GET    /api/getUsers
POST   /api/createUser
GET    /api/getUserById/123
```

**Use Plural Nouns:**
```
✅ Good: /api/users
❌ Bad:  /api/user
```

**Use Hierarchical Structure:**
```
GET /api/users/123/orders
GET /api/users/123/orders/456
GET /api/companies/789/employees
```

**Use Lowercase and Hyphens:**
```
✅ Good: /api/user-profiles
❌ Bad:  /api/UserProfiles, /api/user_profiles
```

### 2. Versioning

**URL Versioning (Most Common):**
```
https://api.example.com/v1/users
https://api.example.com/v2/users
```

**Header Versioning:**
```http
GET /api/users HTTP/1.1
Accept: application/vnd.example.v1+json
```

**Query Parameter:**
```
https://api.example.com/users?version=1
```

### 3. Filtering, Sorting, Pagination

**Filtering:**
```
GET /api/users?role=admin&status=active
GET /api/products?category=electronics&price_min=100&price_max=500
```

**Sorting:**
```
GET /api/users?sort=createdAt:desc
GET /api/products?sort=price:asc,name:asc
```

**Pagination:**
```
GET /api/users?page=2&limit=20
GET /api/users?offset=40&limit=20
```

**Complete Example:**
```javascript
app.get('/api/users', async (req, res) => {
  const {
    page = 1,
    limit = 10,
    sort = 'createdAt:desc',
    role,
    status
  } = req.query;

  const skip = (page - 1) * limit;
  const [sortField, sortOrder] = sort.split(':');

  const query = {};
  if (role) query.role = role;
  if (status) query.status = status;

  const users = await User.find(query)
    .sort({ [sortField]: sortOrder === 'desc' ? -1 : 1 })
    .skip(skip)
    .limit(parseInt(limit));

  const total = await User.countDocuments(query);

  res.json({
    data: users,
    pagination: {
      page: parseInt(page),
      limit: parseInt(limit),
      total,
      pages: Math.ceil(total / limit)
    }
  });
});
```

### 4. Error Handling

**Consistent Error Format:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      },
      {
        "field": "age",
        "message": "Age must be greater than 0"
      }
    ]
  }
}
```

**Implementation:**
```javascript
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  
  res.status(statusCode).json({
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message,
      details: err.details || [],
      ...(process.env.NODE_ENV === 'development' && { 
        stack: err.stack 
      })
    }
  });
});
```

### 5. HATEOAS (Hypermedia)

**Include Links to Related Resources:**
```json
{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "_links": {
    "self": { "href": "/api/users/123" },
    "orders": { "href": "/api/users/123/orders" },
    "profile": { "href": "/api/users/123/profile" }
  }
}
```

---

## Authentication & Authorization

### 1. API Keys
Simple but less secure, used for public APIs

**Usage:**
```http
GET /api/users HTTP/1.1
X-API-Key: your_api_key_here
```

```javascript
app.use('/api', (req, res, next) => {
  const apiKey = req.headers['x-api-key'];
  if (apiKey !== process.env.API_KEY) {
    return res.status(401).json({ error: 'Invalid API key' });
  }
  next();
});
```

### 2. Bearer Token (JWT)
Most common for modern APIs

**Flow:**
1. User logs in with credentials
2. Server generates JWT token
3. Client includes token in subsequent requests

**Implementation:**
```javascript
// Login endpoint
app.post('/api/auth/login', async (req, res) => {
  const { email, password } = req.body;
  
  const user = await User.findOne({ email });
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  const token = jwt.sign(
    { userId: user.id, email: user.email },
    process.env.JWT_SECRET,
    { expiresIn: '24h' }
  );
  
  res.json({ token, user: { id: user.id, email: user.email } });
});

// Middleware
const authenticate = (req, res, next) => {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.substring(7);
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Protected route
app.get('/api/users/me', authenticate, (req, res) => {
  res.json({ user: req.user });
});
```

**Client Usage:**
```javascript
const token = localStorage.getItem('token');

fetch('https://api.example.com/api/users/me', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
  .then(response => response.json())
  .then(data => console.log(data));
```

### 3. OAuth 2.0
Used for third-party authentication (Google, Facebook, GitHub)

**Flow:**
1. User clicks "Login with Google"
2. Redirect to Google authorization
3. User approves
4. Google redirects back with authorization code
5. Exchange code for access token
6. Use access token to access resources

### 4. Basic Authentication
Sends username:password encoded in Base64 (not recommended for production)

```http
GET /api/users HTTP/1.1
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

---

## Interview Questions & Answers

### **Q1: What is the difference between REST and RESTful?**

**Answer:**
REST is the architectural style/set of principles defined by Roy Fielding, while RESTful refers to APIs that follow REST principles. An API is RESTful when it adheres to REST constraints like statelessness, client-server architecture, uniform interface, etc.

Example: An API at `https://api.example.com/users` that uses HTTP methods (GET, POST, PUT, DELETE) and returns JSON is a RESTful API because it follows REST principles.

---

### **Q2: What is the difference between PUT and PATCH?**

**Answer:**
- **PUT**: Replaces the entire resource. You must send the complete resource representation. If you omit fields, they might be set to null/default.
- **PATCH**: Partially updates a resource. You only send the fields that need to be changed.

**Example:**
```javascript
// PUT - Must send complete object
PUT /api/users/123
{
  "name": "John",
  "email": "john@example.com",
  "age": 30,
  "address": "123 Street"
}

// PATCH - Only send what changes
PATCH /api/users/123
{
  "email": "newemail@example.com"
}
```

**PUT is idempotent** (calling it multiple times produces the same result), while **PATCH may not be** depending on the implementation.

---

### **Q3: Explain HTTP status codes. What's the difference between 401 and 403?**

**Answer:**
- **401 Unauthorized**: The client must authenticate itself to get the requested response. The user hasn't provided valid credentials or no credentials at all.
- **403 Forbidden**: The client is authenticated but doesn't have permission to access the resource. The server understood the request but refuses to authorize it.

**Example:**
```javascript
// 401 - Not logged in
GET /api/admin/users
Response: 401 Unauthorized - "No token provided"

// 403 - Logged in as regular user trying to access admin resource
GET /api/admin/users
Authorization: Bearer USER_TOKEN
Response: 403 Forbidden - "Insufficient permissions"
```

**Other important codes:**
- 400: Bad Request (invalid data)
- 404: Not Found
- 409: Conflict (duplicate entry)
- 500: Internal Server Error

---

### **Q4: What is idempotency in REST APIs?**

**Answer:**
An operation is idempotent if calling it multiple times produces the same result as calling it once. The state of the system doesn't change after the first successful request.

**Idempotent Methods:**
- **GET**: Reading data multiple times doesn't change it
- **PUT**: Updating a resource with same data multiple times results in same state
- **DELETE**: Deleting a resource multiple times results in it being deleted (subsequent calls return 404 but don't cause additional changes)

**Non-Idempotent Methods:**
- **POST**: Creating a resource multiple times creates multiple resources

**Example:**
```javascript
// Idempotent - calling 3 times has same effect as 1 time
DELETE /api/users/123
// First call: 204 No Content (deleted)
// Second call: 404 Not Found (already deleted)
// Third call: 404 Not Found (still deleted)

// Non-idempotent - calling 3 times creates 3 users
POST /api/users
{ "name": "John" }
// Creates user with id 1
// Creates user with id 2
// Creates user with id 3
```

---

### **Q5: What is CORS and how do you handle it?**

**Answer:**
**CORS (Cross-Origin Resource Sharing)** is a security mechanism that allows or restricts resources on a web page to be requested from another domain outside the domain from which the resource originated.

**When CORS is needed:**
When your frontend (http://localhost:3000) tries to call an API on a different origin (http://localhost:8000), the browser blocks it by default for security reasons.

**Solution - Server Side:**
```javascript
// Express.js with CORS middleware
const cors = require('cors');

// Allow all origins (development only)
app.use(cors());

// Allow specific origins (production)
app.use(cors({
  origin: ['https://example.com', 'https://app.example.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));

// Manual CORS headers
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'https://example.com');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  res.header('Access-Control-Allow-Credentials', 'true');
  
  if (req.method === 'OPTIONS') {
    return res.sendStatus(200);
  }
  next();
});
```

**Preflight Request:**
For certain requests (PUT, DELETE, custom headers), the browser sends an OPTIONS preflight request first to check if the actual request is safe to send.

---

### **Q6: What is the difference between authentication and authorization?**

**Answer:**
- **Authentication**: Verifying **who you are** (identity verification). Like showing your ID card.
- **Authorization**: Verifying **what you can access** (permission verification). Like checking if your ID gives you access to VIP area.

**Example:**
```javascript
// Authentication - Verifies user identity
app.post('/api/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email });
  
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  const token = jwt.sign({ userId: user.id, role: user.role }, SECRET);
  res.json({ token });
});

// Authorization - Verifies user permissions
const authorize = (allowedRoles) => {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
};

// Only admins can access this
app.delete('/api/users/:id', authenticate, authorize(['admin']), (req, res) => {
  // Delete user logic
});
```

---

### **Q7: What is REST API versioning and why is it important?**

**Answer:**
API versioning allows you to make changes to your API without breaking existing clients. When you need to change the API structure, you create a new version while keeping the old version running.

**Why Important:**
- Backward compatibility
- Gradual migration for clients
- Different clients can use different versions

**Versioning Strategies:**

**1. URL Versioning (Most Common):**
```
https://api.example.com/v1/users
https://api.example.com/v2/users
```

```javascript
// Express implementation
const v1Router = require('./routes/v1');
const v2Router = require('./routes/v2');

app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

**2. Header Versioning:**
```http
GET /api/users HTTP/1.1
Accept: application/vnd.example.v1+json
```

**3. Query Parameter:**
```
https://api.example.com/users?version=1
```

**Example Scenario:**
```javascript
// v1 - returns user with 'name' field
GET /api/v1/users/123
{
  "id": 123,
  "name": "John Doe"
}

// v2 - splits name into firstName and lastName
GET /api/v2/users/123
{
  "id": 123,
  "firstName": "John",
  "lastName": "Doe"
}
```

---

### **Q8: How do you handle pagination in REST APIs?**

**Answer:**
Pagination divides large datasets into smaller chunks to improve performance and user experience.

**Common Approaches:**

**1. Offset-Based (Page-Based):**
```
GET /api/users?page=2&limit=20
```

```javascript
app.get('/api/users', async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  const skip = (page - 1) * limit;

  const users = await User.find()
    .skip(skip)
    .limit(limit);

  const total = await User.countDocuments();

  res.json({
    data: users,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit),
      hasNext: page < Math.ceil(total / limit),
      hasPrev: page > 1
    }
  });
});
```

**2. Cursor-Based (Better for large datasets):**
```
GET /api/users?cursor=eyJpZCI6MTIzfQ&limit=20
```

```javascript
app.get('/api/users', async (req, res) => {
  const { cursor, limit = 10 } = req.query;
  
  const query = {};
  if (cursor) {
    const decodedCursor = Buffer.from(cursor, 'base64').toString();
    const cursorId = JSON.parse(decodedCursor).id;
    query._id = { $gt: cursorId };
  }

  const users = await User.find(query)
    .limit(limit + 1);

  const hasNext = users.length > limit;
  const data = hasNext ? users.slice(0, -1) : users;

  const nextCursor = hasNext
    ? Buffer.from(JSON.stringify({ id: data[data.length - 1]._id })).toString('base64')
    : null;

  res.json({
    data,
    pagination: {
      nextCursor,
      hasNext
    }
  });
});
```

**3. Link Header (GitHub-style):**
```http
Link: <https://api.example.com/users?page=3>; rel="next",
      <https://api.example.com/users?page=1>; rel="prev",
      <https://api.example.com/users?page=10>; rel="last"
```

---

### **Q9: What is Content Negotiation in REST APIs?**

**Answer:**
Content negotiation is the mechanism where the server serves different representations of a resource based on the client's preference, specified in request headers.

**Example:**
```http
// Client wants JSON
GET /api/users/123 HTTP/1.1
Accept: application/json

Response:
Content-Type: application/json
{ "id": 123, "name": "John" }

// Client wants XML
GET /api/users/123 HTTP/1.1
Accept: application/xml

Response:
Content-Type: application/xml
<user><id>123</id><name>John</name></user>
```

**Implementation:**
```javascript
app.get('/api/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  
  if (req.accepts('json')) {
    res.json(user);
  } else if (req.accepts('xml')) {
    res.type('xml').send(`
      <user>
        <id>${user.id}</id>
        <name>${user.name}</name>
      </user>
    `);
  } else {
    res.status(406).json({ error: 'Not Acceptable' });
  }
});
```

---

### **Q10: What is the difference between synchronous and asynchronous APIs?**

**Answer:**

**Synchronous API:**
- Client sends request and waits for response
- Server processes and returns result immediately
- Simple but can block client if processing takes time

**Example:**
```javascript
// Synchronous
POST /api/users
{ "name": "John" }

Response (immediate):
201 Created
{ "id": 123, "name": "John" }
```

**Asynchronous API:**
- Client sends request
- Server returns immediately with job ID
- Client polls or receives webhook when job completes
- Better for long-running operations

**Example:**
```javascript
// Step 1: Create job
POST /api/reports/generate
{ "type": "monthly", "month": "January" }

Response (immediate):
202 Accepted
{
  "jobId": "job_123",
  "status": "processing",
  "statusUrl": "/api/jobs/job_123"
}

// Step 2: Poll for status
GET /api/jobs/job_123

Response (while processing):
{
  "jobId": "job_123",
  "status": "processing",
  "progress": 45
}

Response (when complete):
{
  "jobId": "job_123",
  "status": "completed",
  "resultUrl": "/api/reports/report_456"
}
```

**Implementation:**
```javascript
const jobs = new Map();

app.post('/api/reports/generate', async (req, res) => {
  const jobId = generateId();
  
  jobs.set(jobId, { status: 'processing', progress: 0 });
  
  // Start async processing
  processReport(jobId, req.body).catch(err => {
    jobs.set(jobId, { status: 'failed', error: err.message });
  });
  
  res.status(202).json({
    jobId,
    status: 'processing',
    statusUrl: `/api/jobs/${jobId}`
  });
});

app.get('/api/jobs/:jobId', (req, res) => {
  const job = jobs.get(req.params.jobId);
  if (!job) {
    return res.status(404).json({ error: 'Job not found' });
  }
  res.json(job);
});

async function processReport(jobId, data) {
  // Simulate long processing
  for (let i = 0; i <= 100; i += 10) {
    await sleep(1000);
    jobs.set(jobId, { status: 'processing', progress: i });
  }
  
  const result = await generateReport(data);
  jobs.set(jobId, { 
    status: 'completed', 
    resultUrl: `/api/reports/${result.id}` 
  });
}
```

---

### **Q11: What is rate limiting and why is it important?**

**Answer:**
Rate limiting restricts the number of API requests a client can make within a time period to prevent abuse, ensure fair usage, and protect server resources.

**Common Strategies:**
- Fixed window: 100 requests per hour
- Sliding window: 100 requests in any 1-hour period
- Token bucket: Allows bursts but averages out

**Implementation:**
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests, please try again later',
  standardHeaders: true, // Return rate limit info in headers
  legacyHeaders: false
});

app.use('/api/', limiter);

// Different limits for different endpoints
const strictLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 5
});

app.post('/api/auth/login', strictLimiter, loginHandler);
```

**Response Headers:**
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642089600

HTTP/1.1 429 Too Many Requests
Retry-After: 3600
```

---

### **Q12: How do you handle file uploads in REST APIs?**

**Answer:**

**Using multipart/form-data:**
```javascript
const multer = require('multer');

// Configure storage
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'uploads/');
  },
  filename: (req, file, cb) => {
    const uniqueName = `${Date.now()}-${file.originalname}`;
    cb(null, uniqueName);
  }
});

// File filter
const fileFilter = (req, file, cb) => {
  if (file.mimetype.startsWith('image/')) {
    cb(null, true);
  } else {
    cb(new Error('Only image files allowed'), false);
  }
};

const upload = multer({ 
  storage,
  fileFilter,
  limits: { fileSize: 5 * 1024 * 1024 } // 5MB
});

// Single file upload
app.post('/api/upload', upload.single('file'), (req, res) => {
  res.json({
    message: 'File uploaded successfully',
    file: {
      filename: req.file.filename,
      path: req.file.path,
      size: req.file.size,
      mimetype: req.file.mimetype
    }
  });
});

// Multiple files
app.post('/api/upload-multiple', upload.array('files', 5), (req, res) => {
  res.json({
    message: 'Files uploaded successfully',
    files: req.files.map(f => ({
      filename: f.filename,
      size: f.size
    }))
  });
});
```

**Client Side:**
```javascript
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('description', 'Profile picture');

fetch('/api/upload', {
  method: 'POST',
  body: formData
  // Don't set Content-Type header, browser sets it with boundary
})
  .then(res => res.json())
  .then(data => console.log(data));
```

---

### **Q13: What is the difference between HTTP/1.1 and HTTP/2?**

**Answer:**

**HTTP/1.1:**
- Text-based protocol
- One request per TCP connection (or sequential with keep-alive)
- Header redundancy (sent with every request)
- No request prioritization

**HTTP/2:**
- Binary protocol (more efficient parsing)
- **Multiplexing**: Multiple requests/responses over single connection
- **Server Push**: Server can send resources before client requests
- **Header Compression**: Reduces overhead
- **Stream Prioritization**: Important resources loaded first

**Performance Impact:**
```
HTTP/1.1 (sequential):
Request 1 →  ← Response 1
Request 2 →  ← Response 2
Request 3 →  ← Response 3

HTTP/2 (multiplexed):
Request 1 →     ← Response 1
Request 2 →  ← Response 3
Request 3 →  ← Response 2
(All simultaneously on one connection)
```

**Express HTTP/2 Server:**
```javascript
const http2 = require('http2');
const fs = require('fs');

const server = http2.createSecureServer({
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
});

server.on('stream', (stream, headers) => {
  stream.respond({
    'content-type': 'application/json',
    ':status': 200
  });
  stream.end(JSON.stringify({ message: 'Hello HTTP/2' }));
});

server.listen(443);
```

---

### **Q14: Explain the concept of HATEOAS with an example.**

**Answer:**
**HATEOAS (Hypermedia As The Engine Of Application State)** means the API response includes links to related resources, allowing clients to navigate the API dynamically without hardcoding URLs.

**Without HATEOAS:**
```json
{
  "id": 123,
  "name": "John Doe",
  "orderId": 456
}
// Client must know: "To get orders, I call /api/orders/456"
```

**With HATEOAS:**
```json
{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "_links": {
    "self": {
      "href": "/api/users/123"
    },
    "orders": {
      "href": "/api/users/123/orders"
    },
    "edit": {
      "href": "/api/users/123",
      "method": "PUT"
    },
    "delete": {
      "href": "/api/users/123",
      "method": "DELETE"
    }
  },
  "_actions": {
    "deactivate": {
      "href": "/api/users/123/deactivate",
      "method": "POST"
    }
  }
}
```

**Benefits:**
- Client doesn't need to hardcode URLs
- API changes don't break clients
- Self-documenting API

**Implementation:**
```javascript
app.get('/api/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  
  res.json({
    ...user.toJSON(),
    _links: {
      self: { href: `/api/users/${user.id}` },
      orders: { href: `/api/users/${user.id}/orders` },
      edit: { href: `/api/users/${user.id}`, method: 'PUT' },
      delete: { href: `/api/users/${user.id}`, method: 'DELETE' }
    }
  });
});
```

---

### **Q15: How do you secure REST APIs?**

**Answer:**

**1. Use HTTPS**
Always use TLS/SSL to encrypt data in transit

**2. Authentication & Authorization**
```javascript
// JWT authentication
const jwt = require('jsonwebtoken');

const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};
```

**3. Input Validation**
```javascript
const { body, validationResult } = require('express-validator');

app.post('/api/users',
  body('email').isEmail(),
  body('age').isInt({ min: 0, max: 120 }),
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    // Process request
  }
);
```

**4. Rate Limiting**
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});

app.use('/api/', limiter);
```

**5. CORS Configuration**
```javascript
app.use(cors({
  origin: ['https://example.com'],
  credentials: true
}));
```

**6. SQL Injection Prevention**
```javascript
// Bad - SQL Injection vulnerable
const query = `SELECT * FROM users WHERE id = ${req.params.id}`;

// Good - Parameterized query
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [req.params.id]);
```

**7. Helmet (Security Headers)**
```javascript
const helmet = require('helmet');
app.use(helmet());
```

**8. API Key Rotation**
Regularly rotate secrets and keys

**9. Logging & Monitoring**
```javascript
const winston = require('winston');

logger.info('User login attempt', { 
  userId: user.id, 
  ip: req.ip, 
  timestamp: new Date() 
});
```

---

### **Q16: What is the difference between query parameters and path parameters?**

**Answer:**

**Path Parameters:**
- Part of the URL path
- Identify specific resource
- Required
- Used for resource identification

```
GET /api/users/123        ← 123 is path parameter
GET /api/users/123/orders/456    ← 123 and 456 are path parameters
```

```javascript
app.get('/api/users/:userId/orders/:orderId', (req, res) => {
  const { userId, orderId } = req.params;
  // userId = "123", orderId = "456"
});
```

**Query Parameters:**
- After `?` in URL
- Optional filtering/options
- Not part of resource identity
- Used for filtering, sorting, pagination

```
GET /api/users?role=admin&status=active&page=2
```

```javascript
app.get('/api/users', (req, res) => {
  const { role, status, page } = req.query;
  // role = "admin", status = "active", page = "2"
});
```

**When to Use What:**
```
✅ Good:
GET /api/users/123              (path - specific user)
GET /api/users?role=admin       (query - filter users)
GET /api/products/456/reviews   (path - reviews of specific product)
GET /api/products?category=electronics&sort=price  (query - filter)

❌ Bad:
GET /api/users?id=123           (should be path parameter)
GET /api/filter/admin/active    (should be query parameters)
```

---

### **Q17: What is webhooks and how is it different from APIs?**

**Answer:**

**Regular API (Pull Model):**
- Client requests data from server
- Client must poll to check for updates
- Client-initiated

```javascript
// Client keeps polling
setInterval(() => {
  fetch('/api/order/status/123')
    .then(res => res.json())
    .then(data => {
      if (data.status === 'completed') {
        // Handle completion
      }
    });
}, 5000); // Poll every 5 seconds
```

**Webhook (Push Model):**
- Server sends data to client when event occurs
- Server-initiated
- More efficient (no polling needed)
- Real-time updates

```javascript
// Your server receives webhook
app.post('/webhooks/payment', (req, res) => {
  const { orderId, status, amount } = req.body;
  
  if (status === 'completed') {
    // Update order in database
    // Send email to customer
    // etc.
  }
  
  res.sendStatus(200); // Acknowledge receipt
});
```

**Webhook Flow:**
1. You register webhook URL with third-party service
2. Event occurs (payment completed, user signed up, etc.)
3. Third-party service sends HTTP POST to your webhook URL
4. Your server processes the data and responds with 200 OK

**Example - Stripe Webhook:**
```javascript
app.post('/webhooks/stripe', async (req, res) => {
  const sig = req.headers['stripe-signature'];
  
  let event;
  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  switch (event.type) {
    case 'payment_intent.succeeded':
      const paymentIntent = event.data.object;
      await handlePaymentSuccess(paymentIntent);
      break;
    case 'payment_intent.failed':
      const failedPayment = event.data.object;
      await handlePaymentFailure(failedPayment);
      break;
  }

  res.json({ received: true });
});
```

**Key Differences:**
| API | Webhook |
|-----|---------|
| Client pulls data | Server pushes data |
| Client-initiated | Server-initiated |
| Requires polling | Real-time |
| Client controls timing | Server controls timing |

---

### **Q18: What is GraphQL and how is it different from REST?**

**Answer:**

**REST:**
- Multiple endpoints for different resources
- Fixed data structure per endpoint
- Over-fetching or under-fetching data
- Multiple requests for related data

```
GET /api/users/123
GET /api/users/123/posts
GET /api/users/123/followers
```

**GraphQL:**
- Single endpoint (`/graphql`)
- Client specifies exact data needed
- No over-fetching or under-fetching
- Get related data in single request

```graphql
query {
  user(id: 123) {
    name
    email
    posts {
      title
      createdAt
    }
    followers {
      name
    }
  }
}
```

**REST Example:**
```javascript
// Need to make 3 requests
const user = await fetch('/api/users/123').then(r => r.json());
const posts = await fetch('/api/users/123/posts').then(r => r.json());
const followers = await fetch('/api/users/123/followers').then(r => r.json());

// Response includes fields you don't need
{
  "id": 123,
  "name": "John",
  "email": "john@example.com",
  "address": "...",        // Don't need
  "phone": "...",          // Don't need
  "createdAt": "...",      // Don't need
  "updatedAt": "..."       // Don't need
}
```

**GraphQL Example:**
```javascript
// Single request, exact data
const query = `
  query {
    user(id: 123) {
      name
      email
      posts { title }
    }
  }
`;

const response = await fetch('/graphql', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ query })
}).then(r => r.json());

// Response contains only what you asked for
{
  "data": {
    "user": {
      "name": "John",
      "email": "john@example.com",
      "posts": [
        { "title": "Post 1" },
        { "title": "Post 2" }
      ]
    }
  }
}
```

**When to Use REST:**
- Simple, standard CRUD operations
- Caching is important
- File uploads/downloads
- Server-driven responses

**When to Use GraphQL:**
- Complex, nested data requirements
- Mobile apps (minimize requests)
- Multiple clients with different needs
- Rapid frontend development

---

### **Q19: How do you implement caching in REST APIs?**

**Answer:**

**Types of Caching:**

**1. Client-Side Caching (HTTP Headers):**
```javascript
app.get('/api/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  
  // Cache for 1 hour
  res.set('Cache-Control', 'public, max-age=3600');
  
  // ETag for validation
  const etag = generateETag(user);
  res.set('ETag', etag);
  
  // Check if client has valid cache
  if (req.headers['if-none-match'] === etag) {
    return res.sendStatus(304); // Not Modified
  }
  
  res.json(user);
});
```

**Cache-Control Values:**
```javascript
// No caching
res.set('Cache-Control', 'no-store');

// Cache but always validate
res.set('Cache-Control', 'no-cache');

// Cache for 1 hour (public proxies can cache)
res.set('Cache-Control', 'public, max-age=3600');

// Cache for 1 hour (only client can cache)
res.set('Cache-Control', 'private, max-age=3600');
```

**2. Server-Side Caching (Redis):**
```javascript
const redis = require('redis');
const client = redis.createClient();

app.get('/api/users/:id', async (req, res) => {
  const userId = req.params.id;
  const cacheKey = `user:${userId}`;
  
  // Check cache first
  const cached = await client.get(cacheKey);
  if (cached) {
    return res.json(JSON.parse(cached));
  }
  
  // Cache miss - fetch from database
  const user = await User.findById(userId);
  
  // Store in cache for 1 hour
  await client.setEx(cacheKey, 3600, JSON.stringify(user));
  
  res.json(user);
});

// Invalidate cache on update
app.put('/api/users/:id', async (req, res) => {
  const userId = req.params.id;
  const updated = await User.findByIdAndUpdate(userId, req.body);
  
  // Invalidate cache
  await client.del(`user:${userId}`);
  
  res.json(updated);
});
```

**3. CDN Caching:**
```javascript
// Set headers for CDN
app.get('/api/static/countries', (req, res) => {
  res.set('Cache-Control', 'public, max-age=86400'); // 24 hours
  res.set('CDN-Cache-Control', 'max-age=604800'); // 7 days on CDN
  res.json(countries);
});
```

**4. In-Memory Caching (Node-Cache):**
```javascript
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 600 }); // 10 minutes default

app.get('/api/stats', async (req, res) => {
  const cached = cache.get('stats');
  if (cached) {
    return res.json(cached);
  }
  
  const stats = await calculateStats(); // Expensive operation
  cache.set('stats', stats);
  
  res.json(stats);
});
```

**Cache Invalidation Strategies:**
```javascript
// Time-based (TTL)
cache.set('key', value, 3600); // Expires in 1 hour

// Event-based
eventEmitter.on('user.updated', (userId) => {
  cache.del(`user:${userId}`);
});

// Pattern-based
app.delete('/api/users/:id', async (req, res) => {
  // Delete all caches related to user
  await client.del(`user:${req.params.id}`);
  await client.del(`user:${req.params.id}:orders`);
  await client.del(`user:${req.params.id}:profile`);
});
```

---

### **Q20: What are some common API design mistakes to avoid?**

**Answer:**

**1. Using Verbs in URLs:**
```
❌ Bad:
POST /api/createUser
GET  /api/getAllUsers
POST /api/updateUser/123

✅ Good:
POST   /api/users
GET    /api/users
PUT    /api/users/123
```

**2. Not Using Proper HTTP Status Codes:**
```javascript
❌ Bad:
app.post('/api/users', async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.status(200).json({ success: true, user }); // Should be 201
  } catch (error) {
    res.status(200).json({ success: false, error }); // Should be 4xx/5xx
  }
});

✅ Good:
app.post('/api/users', async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.status(201).json(user);
  } catch (error) {
    if (error.code === 'DUPLICATE_EMAIL') {
      res.status(409).json({ error: 'Email already exists' });
    } else {
      res.status(500).json({ error: 'Internal server error' });
    }
  }
});
```

**3. Not Implementing Pagination:**
```
❌ Bad:
GET /api/users  // Returns all 1 million users

✅ Good:
GET /api/users?page=1&limit=20
```

**4. Inconsistent Naming:**
```
❌ Bad:
GET /api/users
GET /api/product
GET /api/orderList

✅ Good:
GET /api/users
GET /api/products
GET /api/orders
```

**5. Ignoring Security:**
```javascript
❌ Bad:
app.delete('/api/users/:id', (req, res) => {
  // Anyone can delete any user!
  User.deleteOne({ _id: req.params.id });
});

✅ Good:
app.delete('/api/users/:id', authenticate, authorize(['admin']), (req, res) => {
  User.deleteOne({ _id: req.params.id });
});
```

**6. Not Versioning APIs:**
```
❌ Bad:
Making breaking changes to /api/users

✅ Good:
/api/v1/users (old clients)
/api/v2/users (new structure)
```

**7. Poor Error Messages:**
```javascript
❌ Bad:
res.status(400).json({ error: 'Error' });

✅ Good:
res.status(400).json({
  error: {
    code: 'VALIDATION_ERROR',
    message: 'Invalid input data',
    details: [
      { field: 'email', message: 'Email is required' },
      { field: 'age', message: 'Age must be positive' }
    ]
  }
});
```

**8. Returning Too Much Data:**
```javascript
❌ Bad:
{
  "id": 123,
  "password": "hashed_password",  // Don't expose
  "creditCard": "1234-5678-...",   // Don't expose
  "internalNotes": "..."           // Don't expose
}

✅ Good:
{
  "id": 123,
  "name": "John",
  "email": "john@example.com"
}
```

**9. Not Using HTTPS:**
Always use HTTPS in production to encrypt data in transit.

**10. Nesting Too Deeply:**
```
❌ Bad:
GET /api/companies/123/departments/456/teams/789/members/111

✅ Good:
GET /api/team-members/111?teamId=789
```

---

## Summary

This guide covers the essential concepts for HTTP and REST API interviews. Practice implementing these patterns, understand the "why" behind each design decision, and be ready to discuss tradeoffs.

**Key Takeaways:**
- Use correct HTTP methods and status codes
- Design clean, intuitive URL structures
- Implement proper authentication and security
- Handle errors consistently
- Version your APIs
- Implement pagination for large datasets
- Use caching strategically
- Follow REST principles for predictable APIs

Good luck with your interview preparation!
