## 1. Executive Summary
Epic **KAN-43 (Complete Booking Lifecycle & Trust Features)** will enhance the current hotel-management app by adding: **booking cancellation with status tracking (KAN-44)**, **server-side enforcement to prevent overlapping bookings (KAN-45)**, and **hotel reviews/ratings (KAN-46)**. Delivery will be completed in **max 3 sprints** using the approved stack: **
React + TypeScript + Vite**, **Spring Boot (Java)**, **H2**, **JWT**, **REST**, **local deployment**.

---

## 2. Implementation Plan

### 2.1 Scope Breakdown (by story)

"*KAN-44: Cancel a Booking"*
* Backend
  * Add `status` field to `Booking` (e.g., `CONFIRMED`, `CANCELLED`)
  * DB migration strategy for H2 (schema update + seed adjustments if needed)
  * Implement `PATCH /api/bookings/{id}/cancel` (or similar) in `BookingController`
  * Authorization: ensure the authenticated user owns the booking
  * Business rules: only cancel `CONFIRMED` bookings; idempotent behavior optional
* Frontend
  * Add “Cancel” action in Booking History for cancellable bookings
  * Display booking status badges (CONFIRMED/CANCELLED)
  * Handle API errors (not found, forbidden, already cancelled)

*+KAN-45: Prevent Overlapping Bookings**

* Backend
  * Implement repository query to detect overlaps for *same hotel* and **non-cancelled bookings**
  * Add service-level validation before saving booking
  * Return clear error payload for “dates not available”
  * Ensure date logic is consistent: `[checkIn, checkOut)` (check-out is non-inclusive) or explicitly defined
* Frontend
  * Show “dates not available” error on Booking page
  * Optional: disable submit while validation fails client-side (server remains source of truth)

"*+KAN-46: Add Hotel Reviews & Ratings**

* Backend
  * New entity: `Review` (id, hotelId, userId, rating 1–5, comment, createdAt)
  * Endpoints:
    * `GET /api/hotels/{hotelId}/reviews`
    * `POST /api/hotels/{hotelId}/reviews` (JWT required)
  * Aggregation:
    * Compute average rating per hotel (on details endpoint or reviews endpoint; optionally enrich hotel list)
  * Validation: rating bounds, comment length; one review per user per hotel optional (confirm in review)
* Frontend
  * Hotel Details: render reviews list + average rating
  * Review submission form for logged-in users
  * Update UI after successful submit

### 2.2 Cross-cutting Technical Tasks
* Standardize API error format (e.g., `{ code, message, details }`)
* Ensure JWT authentication/authorization applies to booking/review creation and cancellation
  Update/extend DTOs to avoid exposing internal entities directly
 * Add automated tests (backend unit/integration + frontend e2e/smoke where appropriate)

K--

## 3. Sprint Plan (Max 3 Sprints)

### Sprint 1 — Environment Setup, Authentication, Database Setup
**Goal:** Ensure dev environment is stable; extend DB model safely; confirm JWT flows for new endpoints.