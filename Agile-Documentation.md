# Agile Documentation

This page contains the agile documentation for the user registration and login functionality, including initiatives, epics, user stories, and acceptance criteria. Each section provides the necessary context for understanding the objectives and the technical requirements.

# Initiative: User Authentication System

* **Objective**: As a new user I want to create an account, log in, reset my passwords, and manage my profile securely.

## Epic 1: User Registration
#### 1. Story 1.1: Register a New User
* **Description**: As a new user, I want to be able to register for an account by providing the necessary information, so that I can gain access to the platform. 


 **Acceptance Criteria:**

* Users can submit an email, password, and profile details (e.g., first name, last name).
* Password complexity: at least 8 characters, 1 uppercase, 1 number, 1 special character.
* Users receive a confirmation email after registering.
* Error handling: Registration form must display validation errors for incorrect input (e.g., invalid email, weak password).
* Prevent duplicate registration (e.g., email already in use).
* Users cannot proceed without agreeing to the Terms and Conditions.

 **Technical Acceptance Criteria:**

* Frontend and backend input validation.
* Successful registration triggers email service to send a verification link.
* API responses include status codes (e.g., 201 for success, 400 for bad input).
* Unit tests for validation, database operations, and email service integration.


***

#### 2. Story 1.2: Verify Email After Registration
* **Description**: As a user, I want to verify my email address to activate my account after registration.

**Acceptance Criteria:**

* Users receive a verification email with a unique token.
* Clicking the verification link activates the account.
* Success and error messages are displayed based on token validity.
* Users cannot log in without verifying their email.

**Technical Acceptance Criteria:**
* Verification tokens have an expiration time (e.g., 24 hours).
* Database operations check token validity and activate the account.
* Server returns appropriate status codes (200 for success, 401 for expired/invalid token).
* Unit tests for expired token handling, token validation, and successful account activation.

## Epic 2: User Login
#### 1. Story 2.1: User Login
* **Description**: As a registered user, I want to log in using my email and password, so I can access my account securely.

**Acceptance Criteria:**
* Users can log in by submitting valid credentials (email and password).
* Successful login redirects the user to their dashboard.
* Error message is displayed for incorrect credentials.  
* "Remember me" option is available to keep users logged in.
* Users are locked out after 5 failed login attempts within 15 minutes.

**Technical Acceptance Criteria:**
* Password hashing and secure session management (e.g., JWT tokens).
* Proper error handling with HTTP status codes (200 for success, 401 for unauthorized).
* Unit tests for successful and failed logins, session creation, and lockout.

***
#### 2. Story 2.2: Password Reset
* **Description**: As a user, I want to reset my password in case I forget it, so I can regain access to my account.

**Acceptance Criteria:**
* Users can request a password reset by entering their email.
* A password reset link is emailed to the user
* New password must meet the complexity criteria.
* Users can log in with the new password after resetting it.

**Technical Acceptance Criteria:**
* Password reset tokens have an expiration time (e.g., 1 hour).
* Password reset form validates the new password.
* Proper error handling with HTTP status codes (200 for success, 400 for invalid requests).
* Unit tests cover password reset request, token validation, and new password submission.

## Epic 3: Profile Management
#### 1. Story 3.1: Update Profile Information
* **Description**: As a logged-in user, I want to update my profile information (e.g., name, profile picture, contact details), so my account details remain current.

**Acceptance Criteria:**
* Users can update their profile information, including name, profile picture, and other personal details.
* Error handling: Form validation displays errors for invalid input (e.g., invalid file type for profile picture).
* Success message is displayed after profile updates are saved.

**Technical Acceptance Criteria:**
* File upload validation (e.g., image size and format for profile picture).
* Database operations for updating user information.
* Unit tests covering form validation, file uploads, and database updates.













