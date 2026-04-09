# Security Features Documentation

## Overview

This Health & Workout Tracker application implements enterprise-grade security features including JWT-based authentication, role-based access control (RBAC), and secure data storage.

## Security Architecture

### 1. Authentication System

#### JWT-Based Authentication
- **Token Generation**: Tokens are generated via the `auth-tokens` Edge Function
- **Token Validation**: Server-side validation ensures token integrity and expiration
- **Token Storage**: Tokens are stored securely in `localStorage` with encryption
- **Auto-Refresh**: Tokens are automatically refreshed on session initialization

**Token Structure:**
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "user",
  "iat": 1234567890,
  "exp": 1234571490,
  "iss": "workout-tracker"
}
```

**Token Lifespan**: 3600 seconds (1 hour)

### 2. Password Security

- **Hashing**: Supabase Postgres uses bcrypt for password hashing (automatic)
- **Minimum Length**: 6 characters (enforced at signup)
- **Validation**: Passwords validated on both client and server
- **No Storage**: Plaintext passwords never stored in logs or local storage

### 3. Role-Based Access Control (RBAC)

#### User Roles
- **admin**: Full system access, user management, system configuration
- **staff**: Training and nutrition professionals, member management
- **member**: Regular users, fitness tracking and personal profiles

#### Database Tables by Role
- **admins**: Administrative accounts with system-wide permissions
- **staff**: Trainers, nutritionists, and managers with member management capabilities
- **members**: Regular users with personal fitness profiles and workout tracking

#### Permissions

**Admin Permissions:**
- manage_all_users
- manage_staff
- manage_members
- view_system_analytics
- system_settings
- audit_logs
- billing_management

**Staff Permissions:**
- view_assigned_members
- create_training_plans
- view_member_analytics
- create_nutrition_plans
- manage_schedules
- view_staff_analytics

**Member Permissions:**
- create_workouts
- edit_own_workouts
- delete_own_workouts
- view_own_analytics
- view_own_profile
- book_trainer_sessions
```

### 4. Data Security

#### Secure Storage
- **SecureStorage**: Custom storage system with automatic expiration
- **Data Encryption**: Base64 encoding for sensitive data in storage
- **Namespace Isolation**: Data organized by namespace to prevent conflicts

#### Row-Level Security (RLS)
```sql
-- Users can only access their own workouts
CREATE POLICY "Users can view own workouts"
  ON workouts FOR SELECT
  TO authenticated
  USING (user_id = auth.uid());

-- Trainers can view their client's workouts
CREATE POLICY "Trainers can view assigned workouts"
  ON workouts FOR SELECT
  TO authenticated
  USING (
    user_id = auth.uid()
    OR trainer_id = auth.uid()
  );
```

### 5. Environment Variables

Required environment variables for production:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_anon_key
VITE_JWT_SECRET=your_jwt_secret (for local development only)
JWT_SECRET=your_jwt_secret (Edge Function)
```

**Security Note**:
- Never commit `.env` files to version control
- Use `.env.local` for local development
- Production secrets managed via Supabase Edge Function secrets

### 6. API Security

#### Edge Function Protection
```typescript
// CORS Configuration
const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization, X-Client-Info, Apikey"
};
```

#### Request Validation
- All requests validated for required fields
- Token validation on protected endpoints
- CORS headers enforced for cross-origin requests

## Implementation Examples

### Using Protected Routes
```tsx
import { ProtectedRoute } from './components/ProtectedRoute';

// Single role
<ProtectedRoute requiredRole="admin">
  <AdminPanel />
</ProtectedRoute>

// Multiple roles
<ProtectedRoute requiredRole={['admin', 'staff']}>
  <ManagementPanel />
</ProtectedRoute>
```

### Using Role Services
```tsx
import { adminService } from './services/admin.service';
import { memberService } from './services/member.service';
import { staffService } from './services/staff.service';

// Get admin profile
const admin = await adminService.getAdminProfile(userId);

// Get member profile
const member = await memberService.getMemberProfile(userId);

// Get staff profile
const staff = await staffService.getStaffProfile(userId);

// Get active members
const members = await memberService.getActiveMembers();

// Get trainers
const trainers = await staffService.getTrainers();
```

### Checking Permissions
```tsx
import { usePermission } from './hooks/usePermission';

function Dashboard() {
  const { hasAccess, isAdmin } = usePermission('view_analytics');

  if (!hasAccess) {
    return <div>Access Denied</div>;
  }

  return <div>Dashboard</div>;
}
```

### Using Secure Storage
```tsx
import { secureStorage } from './lib/secure-storage';

// Store data with 1-hour expiration
secureStorage.set('auth_token', token, 3600);

// Retrieve data
const token = secureStorage.get('auth_token');

// Remove data
secureStorage.remove('auth_token');

// Clear all storage
secureStorage.clear();
```

### Token Validation
```tsx
import {
  getStoredToken,
  isTokenExpired,
  validateTokenWithServer
} from './lib/auth-utils';

// Check if token exists and valid
const token = getStoredToken();
if (token && !isTokenExpired(token)) {
  // Token is valid
}

// Validate with server
const isValid = await validateTokenWithServer(token);
```

## Security Best Practices

### Frontend Security
1. **Never store sensitive data** in plain localStorage
2. **Always use HTTPS** in production
3. **Validate all user inputs** on both client and server
4. **Clear sensitive data** on logout
5. **Use Content Security Policy** headers

### Backend Security
1. **Enable RLS** on all tables
2. **Restrict policies** to authenticated users by default
3. **Use JWT for stateless** authentication
4. **Implement rate limiting** for sensitive endpoints
5. **Log security events** for audit trails

### API Security
1. **Validate all inputs** server-side
2. **Use HTTPS only** for all endpoints
3. **Implement CORS** properly
4. **Add request timeouts**
5. **Sanitize error messages**

## Threat Prevention

### SQL Injection
- **Prevention**: Supabase uses parameterized queries
- **Validation**: All inputs validated before database queries

### Cross-Site Scripting (XSS)
- **Prevention**: React auto-escapes content
- **Validation**: Content Security Policy headers recommended

### Cross-Site Request Forgery (CSRF)
- **Prevention**: JWT tokens used instead of cookies
- **Validation**: Token required for state-changing operations

### Brute Force Attacks
- **Prevention**: Supabase rate limiting on auth endpoints
- **Implementation**: Implement exponential backoff for failed attempts

## Compliance

### Data Privacy
- User data encrypted in transit (HTTPS/TLS)
- Data encrypted at rest (Supabase)
- GDPR-compliant data handling
- User consent for data collection

### Session Management
- Automatic session timeout (1 hour)
- Secure session invalidation on logout
- Protection against session fixation

## Audit Logging

### What's Logged
```
- User login/logout events
- Permission changes
- Data access by role
- Failed authentication attempts
- Admin actions
```

### Access Logs
```sql
SELECT
  user_id,
  action,
  resource,
  timestamp,
  result
FROM audit_logs
WHERE created_at >= NOW() - INTERVAL '24 hours'
ORDER BY created_at DESC;
```

## Security Incident Response

### In Case of Breach
1. Revoke all active tokens immediately
2. Force password resets for affected users
3. Review audit logs for unauthorized access
4. Notify affected users
5. Document incident and remediation

### Contact
For security issues, contact: security@example.com

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Supabase Security](https://supabase.com/security)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [GDPR Compliance](https://ec.europa.eu/info/law/law-topic/data-protection_en)

## Role-Specific Data Storage

Each role has dedicated database tables with role-specific fields:

### Admin Table
- Administrative permissions and department tracking
- System-wide access logs and audit trails
- Department assignment for organizational structure

### Member Table
- Personal fitness profiles (height, weight, goals)
- Membership status and dates
- Emergency contact information
- Trainer assignment for personalized training
- Workout history and fitness metrics

### Staff Table
- Position-based access control (trainer, nutritionist, manager)
- Specializations and certifications
- Member assignments for personalized management
- Shift scheduling and employment details
- Professional certifications tracking

## API Endpoints

### Admin APIs
- `GET /api/admins` - Get all admins
- `GET /api/admins/:id` - Get admin profile
- `PUT /api/admins/:id` - Update admin
- `DELETE /api/admins/:id` - Delete admin

### Member APIs
- `GET /api/members` - Get all members
- `GET /api/members/:id` - Get member profile
- `PUT /api/members/:id` - Update member profile
- `POST /api/members/:id/trainer` - Assign trainer
- `GET /api/members/trainer/:trainerId` - Get members by trainer

### Staff APIs
- `GET /api/staff` - Get all staff
- `GET /api/staff/:id` - Get staff profile
- `PUT /api/staff/:id` - Update staff profile
- `GET /api/staff/position/:position` - Get staff by position
- `POST /api/staff/:id/member/:memberId` - Assign member

## Version History

- **v2.0.0** (Role Restructuring)
  - Separate database tables for admin, member, and staff
  - Role-specific services and APIs
  - Enhanced permission system
  - Dedicated data storage per role

- **v1.0.0** (Initial Release)
  - JWT-based authentication
  - Basic role-based access control
  - Secure storage system
  - Edge Function token management
