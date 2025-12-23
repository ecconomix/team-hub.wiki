# TeamHub – Product Requirements & Acceptance Criteria

## 1. Product Overview

**TeamHub** is a workspace-first collaboration application for small teams.  
It enables users to organize work within isolated workspaces, manage members with role-based access, and create projects in a structured and secure environment.

---

## 2. Core Concepts

### 2.1 Domain Model

```
User
└─ Workspace (many-to-many)
├─ Members
│ └─ Role (Owner | Member)
├─ Projects
└─ Activity (future)
```


---

## 3. User Roles

### 3.1 Owner
- Full administrative access to the workspace
- Can manage members, roles, and workspace settings

### 3.2 Member
- Can access workspace content
- Has restricted administrative permissions

---

## 4. Functional Requirements

---

### 4.1 Authentication & Authorization

#### Requirements
- Users can sign up and sign in using:
  - Email and password
  - Google OAuth
- Authentication is handled via a session-based mechanism
- Authentication state persists across browser sessions
- Protected routes are inaccessible to unauthenticated users

#### Acceptance Criteria
- User remains authenticated after page reload
- Unauthenticated users are redirected to the login page
- Logout fully invalidates the session
- OAuth users are not required to create a password
- Authorization checks are enforced server-side

---

### 4.2 Workspace Creation & Management

#### Requirements
- A user with no existing workspaces must be prompted to create one
- Workspace creation is available only when the user has no workspaces
- The user who creates a workspace is assigned the **Owner** role
- Users can belong to multiple workspaces
- One workspace is always selected as the active workspace

#### Acceptance Criteria
- User without a workspace is redirected to workspace creation
- Workspace creation succeeds only in the initial empty state
- Owner role is assigned automatically on creation
- Workspace switcher updates application state and data
- Users can only access workspaces they belong to

---

### 4.3 Role-Based Access Control (RBAC)

#### Roles
- Owner
- Member

#### Permissions Matrix

| Action               | Owner | Member |
|----------------------|-------|--------|
| Create workspace     | ✅    | ❌     |
| Invite members       | ✅    | ❌     |
| Remove members       | ✅    | ❌     |
| Change member roles  | ✅    | ❌     |
| View members         | ✅    | ✅     |
| Create projects      | ✅    | ✅     |

#### Acceptance Criteria
- Unauthorized actions are hidden in the UI
- Server independently validates all permissions
- Forbidden actions return HTTP 403
- Role changes apply immediately without reload

---

### 4.4 Member Invitations

#### Requirements
- Owners can invite users to a workspace via email
- Invitations use secure, single-use tokens
- Invitation tokens expire after a defined time period
- Invited users can accept invitations without prior registration

#### Acceptance Criteria
- Invitation email contains a valid secure token
- Expired or invalid tokens are rejected
- Existing users are linked to the workspace automatically
- Duplicate active invitations are prevented
- Accepted invitation adds the user to the correct workspace

---

### 4.5 Project Management (v1)

#### Requirements
- Each workspace can contain multiple projects
- Project fields:
  - Name (required)
  - Description (optional)
  - Created date
- All workspace members can view projects

#### Acceptance Criteria
- Projects are scoped to the active workspace
- Owners and Members can create projects
- Project list updates after creation
- Empty state is displayed when no projects exist

---

### 4.6 Application Layout & Navigation

#### Requirements
- Global application layout includes:
  - Sidebar navigation
  - Workspace switcher
  - User menu
- Clear separation between:
  - Public pages
  - Authentication pages
  - Application pages

#### Acceptance Criteria
- Layout persists across route changes
- Active workspace is reflected in navigation
- Navigation is keyboard accessible
- No layout shift during navigation

---

### 4.7 UX & Performance

#### Requirements
- Fast initial page load
- Loading skeletons for async data
- Clear empty and error states
- Graceful error handling

#### Acceptance Criteria
- No blocking loaders for primary navigation
- Skeletons are shown during data fetching
- Errors display meaningful messages
- Lighthouse score ≥ 85 for Performance and Accessibility

---

### 4.8 Technical Requirements

#### Application Architecture
- Single Next.js application using App Router
- Backend-for-Frontend implemented via Route Handlers (`app/api/**/route.ts`)
- Server Components used for data fetching where appropriate
- Client Components used for interactivity

#### Authentication
- NextAuth (Auth.js) for session management
- OAuth providers (Google)
- Secure HTTP-only cookies

#### Data & Validation
- TypeScript with strict typing
- Zod for request and environment validation
- Workspace-scoped data access in all server routes

#### Acceptance Criteria
- No usage of `any` in core application logic
- Route handlers validate authentication and authorization
- Frontend never assumes permissions without server confirmation
- Environment variables are validated at startup

---

## 5. Non-Functional Requirements

### Security
- Secure cookies for authentication
- CSRF protection
- OAuth best practices

### Scalability
- Workspace-scoped queries
- Pagination for lists

### Maintainability
- Clear folder and domain separation
- Predictable state management
- Consistent error handling

---

## 6. Definition of Done (v1)

- Users can authenticate and manage sessions
- Workspaces can be created, selected, and isolated
- Role-based access is enforced server-side
- Members can be invited securely
- Projects can be created and viewed per workspace
- UI is stable, accessible, and performant
