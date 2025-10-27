# Features & Functionalities — Airbnb Clone (Backend)

This document lists the backend features and functionalities required for the Airbnb Clone.

## Core Functionalities
1. **User Management**
   - User registration (guest or host), login (email/password), OAuth (Google, Facebook).
   - JWT authentication and role-based access (guest, host, admin).
   - Profile management (update profile, profile photo, contact info, preferences).

2. **Property Listings Management**
   - Hosts can create, edit, delete property listings with title, description, location, price, amenities, images, availability calendar.
   - Property metadata (capacity, rules, house manual).

3. **Search & Filtering**
   - Search by location, price range, number of guests, amenities, date availability.
   - Sorting (price, rating, distance) and pagination.

4. **Booking Management**
   - Create bookings for date ranges with availability checks to prevent double-booking.
   - Booking lifecycle: pending → confirmed → canceled → completed.
   - Booking cancellation rules and refunds.

5. **Payment Processing**
   - Integrate Stripe/PayPal for payments and payouts.
   - Multi-currency support, payment records, refunds, and payout schedule for hosts.

6. **Reviews & Ratings**
   - Guest reviews tied to bookings; hosts can respond to reviews.
   - Rating aggregation per property.

7. **Notifications**
   - Email + in-app notifications for booking confirmations, payment updates, cancellations, messages.

8. **Admin Dashboard**
   - Manage users, listings, bookings, payments, site moderation, reporting.

## Technical Requirements
- **Database:** PostgreSQL (relational).
- **API:** RESTful endpoints (Django + DRF), optional GraphQL for complex queries.
- **Auth:** JWT tokens, OAuth, RBAC.
- **File Storage:** Cloud storage (AWS S3 or Cloudinary) for images.
- **Background jobs:** Celery + Redis for async jobs (emails, payouts).
- **Monitoring & Logging:** Centralized logs, health checks, alerts.

## Non-Functional Requirements
- **Scalability:** Modular architecture, horizontal scaling via load balancers.
- **Security:** Encryption for sensitive data, rate limiting, OWASP best practices.
- **Performance:** Caching (Redis), DB indexing, query optimization.
- **Testing:** Unit and integration tests (pytest), automated API tests.

