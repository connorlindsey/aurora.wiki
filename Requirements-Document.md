# Requirements
## Features
1. Activity and completion management
    * CRUD activities. Activities are tracked by users and will include other data like days active (allowing for off-days).
    * CRUD completion. Users can track which activities they've completed each day and view their progress over time. This will start as a simple dot calendar. 
1. User Accounts
    * Users can sign up with an email/password. 
    * System for permissions which is easily extensible.
1. Billing
    * Handle payments via Stripe to monetize the platform (one-time, subscription, freemium, etc.)
    * Payment information, especially in the case of subscriptions, will be synced to the user, which may impact permissions in the app if we have tiered subscriptions or otherwise restrict access to features.
1. Notification system
    * One of of the following to remind users of their daily tracked activities: Push notifications, SMS, or email. 
1. Landing page
    * Set up a landing page to collect emails and promote the app before launch. 

## Non-Feature Requirements
1. Simple Development Environment
    * Runs frontend, backend, and database locally via Docker for easy development and consistent environment.
1. Testing and QA
    * Unit and E2E tests using Jest and Cypress. Tests focus on complex interactions or vital components
    * Run tests using CI tool (most likely GitHub Actions) on each pull request.
1. Postgresql database
    * We'd like to learn more about Postgres and are choosing it as our datastore primarily for this reason.

# Out of Scope - Stretch Goals
1. Multiple clients
    * Although the frontend is relatively simple and we'd like to offer more clients (web app, mobile, browser extension, etc.), we will stick with a web app because it is the simplest to develop for. As we're using React, we can reuse a large amount of our code base in the future on say a mobile version of the app. 
1. Advanced tracking and analytics
    * If all other requirements are completed, we would like to explore other ways to visualize completed activities and trends to provide more insights to users.
1. Sentry error and exception handling
1. Theming
    * Allows users to select a light/dark theme and one of several primary colors

# Milestones
## November Demo
1. Landing page
1. CRUD activities and tracking
    * The basic UI interactions work
1. Architecture
    * The app is easy to develop locally, is tested with our CI/CD, and is hosted (frontend, backend, and database)
1. User accounts

## December Demo
1. Billing
1. Notification System
