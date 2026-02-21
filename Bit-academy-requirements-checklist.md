# Checklists

These checklists are used to keep track of if issues are created for these topics in github. This way I can work with a planned flow.

# Backend Checklist

## Project Structure
- [ ] Maven-based Spring Boot application
- [ ] Multi-module architecture (front-end, back-end)

## API & Code Generation
- [ ] Schema-first approach using Swagger/OpenAPI
- [ ] DTOs generated for both backend and frontend from schema

## Code Quality & Build
- [ ] Modernizer Maven Plugin (must run without errors)
- [ ] Error-Prone Maven Plugin (must run without errors)
- [ ] Static code analysis integrated into build process

## Database
- [ ] Postgres database set up (Docker optional)
- [ ] Flyway migrations for database versioning

## Testing
- [ ] At least 80% code coverage met
- [ ] Minimum of 5 unit tests written
- [ ] Minimum of 2 integration tests written
- [ ] Minimum of 1 end-to-end test written

## Deployment & Profiles
- [ ] Environment-specific configurations for local
- [ ] Environment-specific configurations for test

## Authentication & Authorization
- [ ] Spring Security integration
- [ ] Session-based authentication
- [ ] Role-based access control

## User Management
- [ ] User registration with email verification
- [ ] Magic link activation via email
- [ ] User data: username, email, password
- [ ] User account management (CRUD operations on own packages)

## Package Management
- [ ] Owner(s) support
- [ ] Package versions with version number
- [ ] Package versions with description
- [ ] Package versions with publication date
- [ ] Package versions with download count
- [ ] Package versions with file size
- [ ] Package versions with license information
- [ ] ZIP file upload support
- [ ] README support
- [ ] Changelog support

## Search & Discovery
- [ ] Package search with server-side implementation
- [ ] Pagination support

## Administrative Features
- [ ] Admin user role with full CRUD permissions
- [ ] User account blocking/management
- [ ] Package deletion (makes packages unavailable for download)

## Technical Constraints
- [ ] Only approved libraries from provided list are used
- [ ] Instructor contacted for any additional library requests

# Frontend Checklist

## General / Clean Code & Security
- [ ] React-based user interface
- [ ] No unnecessary re-renders
- [ ] Proper component breakdown
- [ ] Optimised performance
- [ ] Mobile-responsive design (desktop, tablets and phones)
- [ ] Proper semantic HTML structure
- [ ] Proper state management
- [ ] Loading states and skeleton screens for better UX
- [ ] Error handling and user-friendly error messages
- [ ] Form validation with real-time feedback
- [ ] Debounced search input to reduce API calls
- [ ] Client-side input validation and sanitisation
- [ ] CSRF token handling in forms
- [ ] Secure file upload interface with type/size validation
- [ ] Session timeout handling and automatic logout

## Pages

### Homepage
- [ ] Search bar (accessible from all pages, incorporated in layout)
- [ ] Trending packages (based on downloads, with a given limit)
- [ ] Search results with sorting options (downloads, date published) and pagination controls

### Package Page
- [ ] Markdown preview for README files (use suggested package, no custom parser)
- [ ] Detailed package view showing all metadata
- [ ] Package version history and changelog display
- [ ] Download button with download count tracking
- [ ] Transition to edit page if admin or owner
- [ ] Quick actions for package management (edit, delete, upload new version)
- [ ] Confirmation dialogs for destructive actions (delete package, etc.)

### Edit Package Page
- [ ] Change metadata with form
- [ ] Create new version with changelog
- [ ] Markdown editor with preview for README files (use suggested package, no custom parser)
- [ ] Drag-and-drop file upload interface
- [ ] Upload progress indicators
- [ ] Image preview for package logos/screenshots
- [ ] Toast notifications for actions (update success, errors, etc.)

### Create Package Page
- [ ] Create a package via validated form
- [ ] Drag-and-drop file upload interface
- [ ] Upload progress indicators
- [ ] Toast notifications for actions (created success, errors, etc.)

### User Page
- [ ] Personal dashboard showing user's uploaded packages
- [ ] User profile management (edit username, email, change password)
- [ ] Change ownership
- [ ] Email verification status display and resend functionality
- [ ] Account activation via magic link handling
- [ ] Toast notifications for actions (email send, user activated, changed info, errors, etc.)

### Login Page
- [ ] Login with credentials (with proper validation)
- [ ] Logout button in navigation bar if logged in (no separate page needed)

### Admin Page
- [ ] Admin dashboard for user management
- [ ] User blocking/unblocking interface