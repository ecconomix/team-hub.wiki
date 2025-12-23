# TeamHub – RBAC Middleware (v1)

This document defines **server-side RBAC enforcement** for TeamHub using **Next.js App Router Route Handlers** (`app/api/**/route.ts`).

RBAC must be enforced **on the server**, independent of the UI.

---

## 1. Roles

### Workspace Roles

* `OWNER`
* `MEMBER`

> Roles are scoped **per workspace**, not global.

---

## 2. Core Rules

### Authentication

* If no valid session: return **401 UNAUTHORIZED**

### Membership

* For any endpoint under `/api/workspaces/:workspaceId/**`, the user must be a member of `:workspaceId`.
* If not a member: return **404 WORKSPACE_NOT_FOUND** (recommended to reduce workspace enumeration)
  *(Alternative: return 403 FORBIDDEN if explicit membership errors are preferred.)*

### Authorization

* If the user is a member but lacks permission: return **403 FORBIDDEN**

---

## 3. Permissions Map

| Capability                | OWNER |       MEMBER      |
| ------------------------- | :---: | :---------------: |
| View workspace            |   ✅   |         ✅         |
| View members              |   ✅   |         ✅         |
| Create projects           |   ✅   |         ✅         |
| Update projects           |   ✅   | ✅ *(optional v1)* |
| Delete projects           |   ✅   | ✅ *(optional v1)* |
| Invite members            |   ✅   |         ❌         |
| List invitations          |   ✅   |         ❌         |
| Revoke invitation         |   ✅   |         ❌         |
| Change member roles       |   ✅   |         ❌         |
| Remove member             |   ✅   |         ❌         |
| Update workspace settings |   ✅   |         ❌         |
| Delete workspace          |   ✅   |    ❌ *(future)*   |

> Keep this map as a single source of truth in code.

---

## 4. Middleware Responsibilities (Route Handler Helpers)

RBAC middleware/helpers should provide:

1. **Require Session**

   * Resolve session user
   * If missing: return 401

2. **Require Workspace Membership**

   * Validate `workspaceId` parameter exists
   * Fetch membership record for `(userId, workspaceId)`
   * If not found: return 404 (or 403)

3. **Require Permission**

   * Check membership role against permission requirements
   * If insufficient: return 403

4. **Return Context**

   * Return an `authContext` object for route handlers to use (user + workspace + role)

---

## 5. Standard Error Shape

All RBAC failures return the standard error format:

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to perform this action",
    "details": {}
  }
}
```

### Required Status Codes

* **401** `UNAUTHORIZED`
* **403** `FORBIDDEN`
* **404** `WORKSPACE_NOT_FOUND` *(or 403 for membership failures, if chosen)*

---

## 6. Code-Level Contract (Proposed)

This is a contract for how route handlers should call RBAC helpers. Naming can vary, but behavior must match.

### 6.1 `requireSession()`

**Input:** none
**Output:** `{ userId, email, name }`
**Failure:** 401

### 6.2 `requireWorkspaceMember(workspaceId)`

**Input:** `workspaceId: string`
**Output:** `{ workspaceId, role }`
**Failure:** 404 *(recommended)* if not a member

### 6.3 `requireRole(allowedRoles)`

**Input:** `allowedRoles: Array<'OWNER' | 'MEMBER'>`
**Output:** none (assertion)
**Failure:** 403

### 6.4 `requirePermission(capability)`

**Input:** `capability: string`
**Output:** none (assertion)
**Failure:** 403

### 6.5 `getAuthContext({ workspaceId, capability? })`

**Input:**

* `workspaceId: string`
* optional `capability: string`

**Output:**

```json
{
  "user": {
    "id": "usr_123",
    "email": "user@example.com",
    "name": "User Name"
  },
  "workspace": {
    "id": "ws_123"
  },
  "membership": {
    "role": "OWNER"
  }
}
```

---

## 7. Capability Naming (Suggested)

Define capabilities as constants or enums:

* `workspace:read`
* `workspace:update`
* `members:read`
* `members:invite`
* `members:remove`
* `members:role:update`
* `invitations:read`
* `invitations:create`
* `invitations:revoke`
* `projects:read`
* `projects:create`
* `projects:update`
* `projects:delete`

---

## 8. Acceptance Criteria

* RBAC is enforced on the server for every protected endpoint
* A user cannot access workspace data without membership
* Members cannot perform Owner-only actions
* Non-members receive 404 (or chosen alternative)
* Last-owner safeguards prevent orphaned workspaces
* Route handlers use a consistent authorization context
