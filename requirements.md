# Requirements Specification — Airbnb Clone (Backend)

Below are detailed specs for three core features: User Authentication, Property Management, and Booking System.

---

## 1. User Authentication

**Endpoints**
- `POST /api/auth/register`  
  - Input: `{ first_name, last_name, email, password, role }`
  - Output: `201 Created` + `{ user_id, email, role }`
  - Validation: email format, password length >= 8, role in [guest,host]
- `POST /api/auth/login`
  - Input: `{ email, password }`
  - Output: `200 OK` + `{ access_token, refresh_token, expires_in }`
- `POST /api/auth/oauth` (Google/Facebook)
  - Input: `{ provider, token }`
  - Output: `200 OK` + `{ access_token }`
- `GET /api/users/{user_id}`
  - Auth: Bearer JWT
  - Output: `200 OK` user profile
- `PUT /api/users/{user_id}`
  - Auth: Bearer JWT, allowed for same user or admin
  - Input: `{ first_name?, last_name?, phone_number?, profile_image_url? }`

**Security**
- Passwords hashed (bcrypt/argon2).
- JWT access token expiry short (e.g., 15m), refresh tokens for sessions.
- Rate limit auth endpoints (e.g., 5 attempts / 10 minutes).

**Performance**
- Profile reads cached (Redis) for heavy read patterns.

---

## 2. Property Management

**Endpoints**
- `POST /api/properties/`
  - Auth: Host
  - Input: `{ name, description, location, price_per_night, amenities[], capacity, images[] }`
  - Output: `201 Created` + property metadata
- `GET /api/properties/`
  - Public
  - Query params: `?location=&min_price=&max_price=&guests=&amenities=&page=&limit=`
  - Output: paginated list
- `GET /api/properties/{property_id}`
  - Output: property detail + availability summary + reviews
- `PUT /api/properties/{property_id}`
  - Auth: Host (owner) or admin
- `DELETE /api/properties/{property_id}`
  - Auth: Host (owner) or admin

**Validation**
- price_per_night > 0
- required fields: name, description, location, price_per_night

**Performance**
- Index on `location`, `price_per_night`, and full-text index for `name/description`.
- Cache search results for common queries (Redis) with short TTL.

---

## 3. Booking System

**Endpoints**
- `POST /api/bookings/`
  - Auth: Guest
  - Input: `{ property_id, start_date, end_date, guest_count }`
  - Process:
    1. Validate date format and that `end_date > start_date`.
    2. Check property availability (no overlapping confirmed bookings).
    3. Calculate total_price = nights * price_per_night + fees.
    4. Create booking with status `pending`.
    5. Return booking summary and payment instructions.
- `POST /api/bookings/{booking_id}/pay`
  - Auth: guest
  - Input: payment token / method
  - Process: call payment gateway; on success update booking -> `confirmed`.
- `PATCH /api/bookings/{booking_id}/cancel`
  - Auth: guest (owner of booking) or host (depending on policy)
  - Process: apply cancellation policy rules, issue refund if applicable, update status.

**Validation & Business Rules**
- Prevent double-booking: atomic availability check + create in a transaction or use DB-level constraint/philosophy.
- Max booking length and min booking notice enforced by policy.
- Link reviews to completed bookings only.

**Performance**
- Frequent availability checks should use indexed queries on `bookings(property_id, start_date, end_date, status)`.
- Implement optimistic checks and short-term caching for availability UI (but validate on final booking).

---

## Operational & Non-Functional Notes

- **Logging & Error Handling**: Centralized structured logging (JSON logs), global error handler returning consistent API error format.
- **Testing**: Unit tests for validation logic, integration tests for booking/payments, end-to-end tests for critical flows.
- **Scaling**: Stateless API servers behind a load balancer; DB scaling read-replicas for reads.
- **Security**: PCI-DSS compliance for payment handling (use tokenized payments via Stripe/PayPal), HTTPS enforced, CORS rules configured.

