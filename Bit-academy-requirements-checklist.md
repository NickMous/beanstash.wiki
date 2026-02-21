# Checklists

These checklists are used to keep track of if issues are created for these topics in github. This way I can work with a planned flow.

# Backend Checklist

## Project Structure
- [x] Maven-based Spring Boot application
- [x] Multi-module architecture (front-end, back-end)

## API & Code Generation
- [ ] Schema-first approach using Swagger/OpenAPI
- [ ] DTOs generated for both backend and frontend from schema

## Code Quality & Build
- [x] Modernizer Maven Plugin (must run without errors)
- [x] Error-Prone Maven Plugin (must run without errors)
- [x] Static code analysis integrated into build process

## Database
- [x] Postgres database set up (Docker optional)
- [x] Flyway migrations for database versioning

## Testing
- [x] At least 80% code coverage met
- [x] Minimum of 5 unit tests written
- [x] Minimum of 2 integration tests written
- [x] Minimum of 1 end-to-end test written

## Deployment & Profiles
- [x] Environment-specific configurations for local
- [x] Environment-specific configurations for test

## Authentication & Authorization
- [x] Spring Security integration
- [x] Session-based authentication
- [x] Role-based access control

## User Management
- [x] User registration with email verification
- [x] Magic link activation via email
- [x] User data: username, email, password
- [x] User account management (CRUD operations on own packages)

## Package Management
- [x] Owner(s) support
- [x] Package versions with version number
- [x] Package versions with description
- [x] Package versions with publication date
- [x] Package versions with download count
- [x] Package versions with file size
- [x] Package versions with license information
- [x] ZIP file upload support
- [x] README support
- [x] Changelog support

## Search & Discovery
- [x] Package search with server-side implementation
- [x] Pagination support

## Administrative Features
- [x] Admin user role with full CRUD permissions
- [x] User account blocking/management
- [x] Package deletion (makes packages unavailable for download)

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
- [x] Search bar (accessible from all pages, incorporated in layout)
- [x] Trending packages (based on downloads, with a given limit)
- [x] Search results with sorting options (downloads, date published) and pagination controls

### Package Page
- [x] Markdown preview for README files (use suggested package, no custom parser)
- [x] Detailed package view showing all metadata
- [x] Package version history and changelog display
- [x] Download button with download count tracking
- [ ] Transition to edit page if admin or owner
- [x] Quick actions for package management (edit, delete, upload new version)
- [x] Confirmation dialogs for destructive actions (delete package, etc.)

### Edit Package Page
- [x] Change metadata with form
- [x] Create new version with changelog
- [x] Markdown editor with preview for README files (use suggested package, no custom parser)
- [x] Drag-and-drop file upload interface
- [x] Upload progress indicators
- [x] Image preview for package logos/screenshots
- [x] Toast notifications for actions (update success, errors, etc.)

### Create Package Page
- [x] Create a package via validated form
- [x] Drag-and-drop file upload interface
- [x] Upload progress indicators
- [x] Toast notifications for actions (created success, errors, etc.)

### User Page
- [x] Personal dashboard showing user's uploaded packages
- [x] User profile management (edit username, email, change password)
- [ ] Change ownership
- [x] Email verification status display and resend functionality
- [x] Account activation via magic link handling
- [x] Toast notifications for actions (email send, user activated, changed info, errors, etc.)

### Login Page
- [x] Login with credentials (with proper validation)
- [x] Logout button in navigation bar if logged in (no separate page needed)

### Admin Page
- [x] Admin dashboard for user management
- [x] User blocking/unblocking interface