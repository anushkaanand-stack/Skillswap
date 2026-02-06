# Skill Swap Platform - Design Document

## 1. System Architecture

### 1.1 Architecture Overview

The Skill Swap Platform follows a **three-tier architecture**:

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│              (React + TypeScript + Vite)                 │
│                   Tailwind CSS Styling                   │
└─────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────┐
│                    Application Layer                     │
│           (Node.js + Express + TypeScript)               │
│              RESTful API + WebSocket (Socket.io)         │
└─────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│              (PostgreSQL + Prisma ORM)                   │
│                  File Storage (Local/Cloud)              │
└─────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

**Frontend:**
- React 18.2 - UI library
- TypeScript - Type safety
- Vite - Build tool and dev server
- React Router DOM - Client-side routing
- Zustand - State management
- Axios - HTTP client
- Socket.io Client - Real-time communication
- Tailwind CSS - Styling framework
- React Hook Form - Form handling
- date-fns - Date manipulation

**Backend:**
- Node.js - Runtime environment
- Express - Web framework
- TypeScript - Type safety
- Prisma - ORM and database toolkit
- PostgreSQL - Relational database
- JWT - Authentication tokens
- bcryptjs - Password hashing
- Socket.io - WebSocket server
- Nodemailer - Email service
- Multer - File upload handling
- Express Validator - Input validation

**Development Tools:**
- tsx - TypeScript execution
- ESLint - Code linting
- Prettier - Code formatting

---

## 2. Database Design

### 2.1 Entity Relationship Diagram

```
┌──────────────┐         ┌──────────────┐
│     User     │────1:1──│   Profile    │
└──────────────┘         └──────────────┘
       │                        
       │ 1:N                    
       ├──────────────┐         
       │              │         
       ↓              ↓         
┌──────────────┐  ┌──────────────┐
│OfferedSkill  │  │ WantedSkill  │
└──────────────┘  └──────────────┘
       
       │ 1:N (sender)
       │ 1:N (receiver)
       ↓
┌──────────────┐
│ SwapRequest  │
└──────────────┘
       │ 1:N
       ↓
┌──────────────┐
│   Session    │
└──────────────┘

┌──────────────┐
│    Rating    │  (User 1:N giver, User 1:N receiver)
└──────────────┘

┌──────────────┐
│   Message    │  (User 1:N sender, User 1:N receiver)
└──────────────┘

┌──────────────┐
│ Notification │  (User 1:N)
└──────────────┘
```

### 2.2 Database Schema

#### User Table
```sql
- id: UUID (PK)
- email: String (Unique)
- password: String (Hashed)
- role: Enum (USER, ADMIN)
- isVerified: Boolean
- verificationToken: String (Nullable)
- resetToken: String (Nullable)
- resetTokenExpiry: DateTime (Nullable)
- createdAt: DateTime
- updatedAt: DateTime
```

#### Profile Table
```sql
- id: UUID (PK)
- userId: UUID (FK → User, Unique)
- name: String
- bio: String (Nullable)
- location: String (Nullable)
- availability: String (Nullable)
- experience: String (Nullable)
- profileImage: String (Nullable)
- createdAt: DateTime
- updatedAt: DateTime
```

#### OfferedSkill Table
```sql
- id: UUID (PK)
- userId: UUID (FK → User)
- name: String
- category: String
- proficiency: Enum (BEGINNER, INTERMEDIATE, ADVANCED, EXPERT)
- description: String (Nullable)
- createdAt: DateTime
- updatedAt: DateTime
- Index: userId, category
```

#### WantedSkill Table
```sql
- id: UUID (PK)
- userId: UUID (FK → User)
- name: String
- category: String
- description: String (Nullable)
- createdAt: DateTime
- updatedAt: DateTime
- Index: userId, category
```

#### SwapRequest Table
```sql
- id: UUID (PK)
- senderId: UUID (FK → User)
- receiverId: UUID (FK → User)
- offeredSkill: String
- requestedSkill: String
- message: String (Nullable)
- status: Enum (PENDING, ACCEPTED, REJECTED, CANCELLED)
- createdAt: DateTime
- updatedAt: DateTime
- Index: senderId, receiverId, status
```

#### Session Table
```sql
- id: UUID (PK)
- requestId: UUID (FK → SwapRequest)
- userId: UUID (FK → User)
- title: String
- description: String (Nullable)
- sessionType: Enum (ONLINE, OFFLINE)
- status: Enum (SCHEDULED, IN_PROGRESS, COMPLETED, CANCELLED)
- scheduledAt: DateTime
- completedAt: DateTime (Nullable)
- location: String (Nullable)
- notes: String (Nullable)
- createdAt: DateTime
- updatedAt: DateTime
- Index: requestId, userId, status
```

#### Rating Table
```sql
- id: UUID (PK)
- giverId: UUID (FK → User)
- receiverId: UUID (FK → User)
- rating: Integer (1-5)
- feedback: String (Nullable)
- createdAt: DateTime
- Index: giverId, receiverId
```

#### Message Table
```sql
- id: UUID (PK)
- senderId: UUID (FK → User)
- receiverId: UUID (FK → User)
- content: String
- isRead: Boolean
- createdAt: DateTime
- Index: senderId, receiverId
```

#### Notification Table
```sql
- id: UUID (PK)
- userId: UUID (FK → User)
- type: String
- title: String
- message: String
- isRead: Boolean
- createdAt: DateTime
- Index: userId, isRead
```

### 2.3 Indexing Strategy

**Primary Indexes:**
- All primary keys (id fields)
- Unique constraints (email, userId in Profile)

**Secondary Indexes:**
- User queries: userId in all related tables
- Search optimization: category in skill tables
- Status filtering: status in SwapRequest and Session
- Message queries: senderId, receiverId combinations
- Notification queries: userId + isRead

---

## 3. API Design

### 3.1 RESTful API Architecture

**Base URL:** `/api`

**Authentication:** JWT Bearer Token in Authorization header

### 3.2 API Endpoints Structure

```
/api
├── /auth
│   ├── POST /register
│   ├── POST /verify-email
│   ├── POST /login
│   ├── POST /forgot-password
│   └── POST /reset-password
│
├── /profile
│   ├── GET /me
│   ├── POST /me
│   └── GET /:userId
│
├── /skills
│   ├── GET /offered
│   ├── POST /offered
│   ├── PUT /offered/:id
│   ├── DELETE /offered/:id
│   ├── GET /wanted
│   ├── POST /wanted
│   └── DELETE /wanted/:id
│
├── /match
│   ├── GET /search
│   └── GET /recommendations
│
├── /requests
│   ├── POST /
│   ├── GET /received
│   ├── GET /sent
│   ├── POST /:id/accept
│   └── POST /:id/reject
│
├── /sessions
│   ├── POST /
│   ├── GET /
│   ├── PATCH /:id/status
│   ├── PUT /:id
│   └── DELETE /:id
│
├── /ratings
│   ├── POST /
│   └── GET /user/:userId
│
├── /messages
│   ├── GET /conversations
│   ├── GET /:userId
│   └── POST /
│
└── /admin
    ├── GET /users
    ├── PATCH /users/:id/block
    ├── GET /requests
    ├── DELETE /skills/:id
    └── GET /stats
```

### 3.3 API Response Format

**Success Response:**
```json
{
  "data": { ... },
  "message": "Success message"
}
```

**Error Response:**
```json
{
  "error": "Error message",
  "details": [ ... ]
}
```

### 3.4 HTTP Status Codes

- 200: Success
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Internal Server Error

---

## 4. Frontend Architecture

### 4.1 Component Structure

```
src/
├── components/
│   ├── Layout.tsx           # Main layout with navigation
│   ├── ProtectedRoute.tsx   # Route guard
│   └── common/              # Reusable components
│
├── pages/
│   ├── Login.tsx
│   ├── Register.tsx
│   ├── Dashboard.tsx
│   ├── Profile.tsx
│   ├── Skills.tsx
│   ├── Discover.tsx
│   ├── Requests.tsx
│   ├── Sessions.tsx
│   ├── Messages.tsx
│   └── Admin.tsx
│
├── store/
│   └── authStore.ts         # Zustand state management
│
├── api/
│   └── client.ts            # Axios configuration
│
├── types/
│   └── index.ts             # TypeScript interfaces
│
├── utils/
│   └── helpers.ts           # Utility functions
│
├── App.tsx                  # Main app component
├── main.tsx                 # Entry point
└── index.css                # Global styles
```

### 4.2 State Management

**Zustand Store Structure:**

```typescript
// Auth Store
{
  token: string | null,
  user: User | null,
  setAuth: (token, user) => void,
  logout: () => void
}

// Persisted in localStorage
```

**Component State:**
- Local state for form inputs
- API response data
- UI state (loading, errors)

### 4.3 Routing Structure

```
/                    → Redirect to /dashboard
/login               → Login page (public)
/register            → Register page (public)
/dashboard           → Dashboard (protected)
/profile             → User profile (protected)
/skills              → Skill management (protected)
/discover            → Skill discovery (protected)
/requests            → Swap requests (protected)
/sessions            → Session management (protected)
/messages            → Chat interface (protected)
/admin               → Admin panel (protected, admin only)
```

---

## 5. Backend Architecture

### 5.1 Project Structure

```
backend/
├── src/
│   ├── routes/
│   │   ├── auth.ts
│   │   ├── profile.ts
│   │   ├── skills.ts
│   │   ├── match.ts
│   │   ├── requests.ts
│   │   ├── sessions.ts
│   │   ├── ratings.ts
│   │   ├── messages.ts
│   │   └── admin.ts
│   │
│   ├── middleware/
│   │   └── auth.ts          # JWT authentication
│   │
│   ├── utils/
│   │   └── email.ts         # Email service
│   │
│   ├── socket/
│   │   └── handlers.ts      # WebSocket handlers
│   │
│   └── server.ts            # Express app setup
│
├── prisma/
│   └── schema.prisma        # Database schema
│
├── uploads/                 # File storage
│   └── profiles/
│
├── .env                     # Environment variables
└── package.json
```

### 5.2 Middleware Chain

```
Request → CORS → JSON Parser → Authentication → Route Handler → Response
```

### 5.3 Authentication Flow

```
1. User submits credentials
2. Server validates credentials
3. Server generates JWT token
4. Token sent to client
5. Client stores token
6. Client includes token in subsequent requests
7. Server validates token on protected routes
```

**JWT Payload:**
```json
{
  "userId": "uuid",
  "role": "USER|ADMIN",
  "iat": timestamp,
  "exp": timestamp
}
```

---

## 6. Real-time Communication Design

### 6.1 WebSocket Architecture

**Socket.io Events:**

**Client → Server:**
- `sendMessage`: Send chat message
- `typing`: User is typing
- `stopTyping`: User stopped typing

**Server → Client:**
- `newMessage`: New message received
- `newRequest`: New swap request
- `requestAccepted`: Request accepted
- `userTyping`: Other user typing
- `userStoppedTyping`: Other user stopped typing

### 6.2 Socket Connection Flow

```
1. Client connects with JWT token
2. Server validates token
3. User joins personal room (userId)
4. Server emits events to specific rooms
5. Client listens for events
6. Client updates UI in real-time
```

---

## 7. Security Design

### 7.1 Authentication Security

- Passwords hashed with bcrypt (10 rounds)
- JWT tokens with expiration
- Secure token storage (httpOnly cookies in production)
- Token refresh mechanism
- Rate limiting on auth endpoints

### 7.2 Authorization

**Role-Based Access Control (RBAC):**
- USER: Standard user permissions
- ADMIN: Full platform access

**Resource-Level Authorization:**
- Users can only modify their own data
- Admins can access all resources

### 7.3 Input Validation

- Express Validator for request validation
- Prisma schema validation
- File upload restrictions (size, type)
- SQL injection prevention (Prisma ORM)
- XSS prevention (input sanitization)

### 7.4 API Security

- CORS configuration
- Rate limiting
- Request size limits
- HTTPS in production
- Security headers (Helmet.js)

---

## 8. Matching Algorithm Design

### 8.1 Recommendation Logic

```typescript
function getRecommendations(userId) {
  // 1. Get user's wanted skills
  const wantedSkills = getUserWantedSkills(userId);
  
  // 2. Get user's offered skills
  const offeredSkills = getUserOfferedSkills(userId);
  
  // 3. Find users who offer what I want
  const potentialMatches = findUsersWithSkills(wantedSkills);
  
  // 4. Filter for mutual compatibility
  const mutualMatches = potentialMatches.filter(user => 
    userWantsMySkills(user, offeredSkills)
  );
  
  // 5. Sort by rating and compatibility score
  return sortByScore(mutualMatches);
}
```

### 8.2 Compatibility Score

```
Score = (Mutual Skills × 2) + (Average Rating × 1) + (Availability Match × 1)
```

---

## 9. UI/UX Design Principles

### 9.1 Design System

**Color Palette:**
- Primary: Indigo (#4F46E5)
- Success: Green (#10B981)
- Warning: Yellow (#F59E0B)
- Danger: Red (#EF4444)
- Neutral: Gray shades

**Typography:**
- Font Family: System fonts (-apple-system, BlinkMacSystemFont, Segoe UI)
- Headings: Bold, larger sizes
- Body: Regular weight, readable size

**Spacing:**
- Consistent spacing scale (4px base unit)
- Tailwind spacing utilities

### 9.2 Responsive Design

**Breakpoints:**
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

**Mobile-First Approach:**
- Design for mobile first
- Progressive enhancement for larger screens

### 9.3 User Flows

**Onboarding Flow:**
```
Register → Verify Email → Complete Profile → Add Skills → Discover Matches
```

**Swap Flow:**
```
Search/Discover → View Profile → Send Request → Chat → Schedule Session → Complete → Rate
```

---

## 10. Performance Optimization

### 10.1 Frontend Optimization

- Code splitting with React.lazy
- Image optimization
- Lazy loading for lists
- Debouncing for search inputs
- Caching API responses
- Memoization for expensive computations

### 10.2 Backend Optimization

- Database query optimization
- Proper indexing
- Connection pooling
- Caching frequently accessed data
- Pagination for large datasets
- Compression for responses

### 10.3 Database Optimization

- Indexed columns for frequent queries
- Efficient join operations
- Query result caching
- Database connection pooling
- Regular VACUUM and ANALYZE

---

## 11. Error Handling

### 11.1 Frontend Error Handling

- Try-catch blocks for async operations
- Error boundaries for React components
- User-friendly error messages
- Fallback UI for errors
- Error logging to console

### 11.2 Backend Error Handling

- Global error handler middleware
- Specific error types (ValidationError, AuthError, etc.)
- Error logging
- Appropriate HTTP status codes
- Sanitized error messages to client

---

## 12. Testing Strategy

### 12.1 Testing Levels

**Unit Tests:**
- Utility functions
- API route handlers
- React components

**Integration Tests:**
- API endpoint flows
- Database operations
- Authentication flows

**End-to-End Tests:**
- Complete user workflows
- Critical paths

### 12.2 Testing Tools

- Jest - Unit testing
- React Testing Library - Component testing
- Supertest - API testing
- Cypress - E2E testing (future)

---

## 13. Deployment Architecture

### 13.1 Development Environment

```
Local Machine
├── Frontend: localhost:5173
├── Backend: localhost:3000
└── Database: localhost:5432
```

### 13.2 Production Environment

```
Cloud Infrastructure
├── Frontend: Vercel/Netlify (Static hosting)
├── Backend: AWS EC2/Heroku/Railway (Node.js hosting)
├── Database: AWS RDS/Heroku Postgres (Managed PostgreSQL)
└── File Storage: AWS S3/Cloudinary (Cloud storage)
```

### 13.3 CI/CD Pipeline

```
Code Push → GitHub → CI Tests → Build → Deploy → Health Check
```

---

## 14. Monitoring & Logging

### 14.1 Application Monitoring

- Error tracking (Sentry)
- Performance monitoring
- User analytics
- API usage metrics

### 14.2 Logging Strategy

- Application logs (Winston/Pino)
- Access logs
- Error logs
- Audit logs for admin actions

---

## 15. Scalability Considerations

### 15.1 Horizontal Scaling

- Stateless backend servers
- Load balancer distribution
- Session management with Redis
- Database read replicas

### 15.2 Vertical Scaling

- Increase server resources
- Database optimization
- Caching layer (Redis)

### 15.3 Future Scalability

- Microservices architecture
- Message queue (RabbitMQ/Kafka)
- CDN for static assets
- Database sharding
- Elasticsearch for search

---

## 16. Maintenance & Updates

### 16.1 Version Control

- Git for source control
- Semantic versioning
- Feature branches
- Pull request reviews

### 16.2 Database Migrations

- Prisma migrations
- Version-controlled schema changes
- Rollback capability
- Migration testing

### 16.3 Dependency Management

- Regular dependency updates
- Security vulnerability scanning
- Automated dependency updates (Dependabot)

---

## 17. Documentation

### 17.1 Code Documentation

- JSDoc comments for functions
- README files for modules
- Inline comments for complex logic

### 17.2 API Documentation

- OpenAPI/Swagger specification
- Endpoint descriptions
- Request/response examples
- Authentication requirements

### 17.3 User Documentation

- User guide
- FAQ section
- Video tutorials
- Help center
