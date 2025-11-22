# Data Model Specification (v1)

## Overview

This document defines the first version of the data model.  
It includes all core entities, their attributes, and the relationships between them.  
This specification will serve as the foundation for the application’s **database schema** and system architecture.

Domains covered:

- Users & profiles  
- Travel content  
- Bookings & custom travel  
- Social & community  
- Coupons & promotions  
- Payments  

---

# 1. User & Profile Domain

## 1.1 **User**
**Description:**  
Base account representing any platform user (admin, traveler, guide, agency manager...).

**Attributes:**  
- `id`  
- `name`  
- `email`  
- `password`  
- `role`  
- `phone`  
- `profile_photo`  
- `created_at`

**Relationships:**  
- 1:1 → Agency (if role = agency_admin)
- 1:1 → Guide (if role = guide)
- 1:1 → Traveler (if role = traveler)
- 1:N → Review  
- 1:N → Comment  
- 1:N → Favorite  
- N:N → Authority (through pivot table : jhi_user_authority)

---

## 1.2 **Agency**
**Description:**  
Represents a travel agency.

**Attributes:**  
- `id`  
- `user_id`  
- `description`  
- `address`  
- `website`  
- `verification_status`  
- `rating_average`

**Relationships:**  
- 1:1 → User  
- 1:N → Trip  
- 1:N → AgencyProposal  
- 1:N → Coupon (optional)

---

## 1.3 **Guide**
**Description:**  
Represents a certified local guide offering services.

**Attributes:**  
- `id`  
- `user_id`  
- `bio`  
- `languages`  
- `price`  
- `period` (the price is : DAILY, HOURLY,...)  
- `verification_status`

**Relationships:**  
- 1:1 → User  
- M:N → Region (via GuideRegion)  
- 1:N → Booking

---

## 1.4 **Region**
**Description:**  
Represents a geographic region covered by guides.

**Attributes:**  
- `id`  
- `name`

**Relationships:**  
- M:N → Guide (via GuideRegion)

---

## 1.5 **GuideRegion**
**Description:**  
Pivot table linking guides to regions they operate in.

**Attributes:**  
- `guide_id`  
- `region_id`

**Relationships:**  
- N:1 → Guide  
- N:1 → Region

---

## 1.6 **Traveler**
**Description:**  
Profile for travelers who book or request custom trips.

**Attributes:**  
- `id`  
- `user_id`  
- `preferences`  
- `loyalty_points` (Optional)

**Relationships:**  
- 1:N → Booking  
- 1:N → CustomTrip

## 1.6 **Authority**
**Description:**  
Define the role of the user.

**Attributes:**  
- `id`  
- `name`  
- `isPersisted`  

**Relationships:**  
- N:N → User


---

# 2. Travel Content Domain

## 2.1 **Destination**
**Description:**  
Represents a geographical location or region.

**Attributes:**  
- `id`  
- `name`  
- `region`  
- `country`  
- `description`  
- `average_cost`
- `userId`

**Relationships:**  
- 1:N → Trip  
- 1:N → CustomTrip
- N:1 → User (Agency or Traveler if it's a costum trip)
- 1:N → Media (entity_type = destination)


---

## 2.2 **Trip**
**Description:**  
A travel package offered by an agency.

**Attributes:**  
- `id`  
- `agency_id`  
- `destination_id`  
- `title`  
- `description`  
- `price`  
- `duration_days`  
- `capacity`  
- `type`  (Culture & History, Beach & Relax,...)
- `is_active`

**Relationships:**  
- N:1 → Agency  
- N:1 → Destination  
- 1:N → TripSchedule  
- M:N → TripActivity (via TripActivityMapping)  
- 1:N → Booking  
- 1:N → Favorite
- 1:N → Media (entity_type = trip)

---

## 2.3 **TripActivity**
**Description:**  
Type or category of activity (e.g., desert tour, hiking, culture).

**Attributes:**  
- `id`  
- `name`
- `description` (Optional)

**Relationships:**  
- M:N → Trip

---

## 2.4 **TripSchedule**
**Description:**  
Daily itinerary for a trip.

**Attributes:**  
- `id`  
- `trip_id`  
- `day_number`  
- `title`  
- `description`

**Relationships:**  
- N:1 → Trip

# 3. Booking & Custom Travel Domain

## 3.1 **Booking**
**Description:**  
A reservation made by a traveler for a trip.

**Attributes:**  
- `id`  
- `trip_id`  
- `traveler_id`  
- `guide_id` (optional)  
- `booking_date`  
- `start_date`  
- `status`  
- `total_price`  
- `quotion`  
- `coupon_id` (optional)

**Relationships:**  
- N:1 → Trip  
- N:1 → Traveler  
- N:1 → Guide (optional)  
- 1:1 → Review  
- 1:N → Payment  
- N:1 → Coupon (optional)

---

## 3.2 **CustomTrip**
**Description:**  
A custom travel request created by a traveler.

**Attributes:**  
- `id`  
- `traveler_id`  
- `destination_id`  
- `max_budget`  
- `start_date`  
- `end_date`  
- `description`  
- `status`

**Relationships:**  
- N:1 → Traveler  
- N:1 → Destination  
- 1:N → AgencyProposal

---

## 3.3 **AgencyProposal**
**Description:**  
Proposal submitted by an agency for a custom trip.

**Attributes:**  
- `id`  
- `custom_trip_id`  
- `agency_id`  
- `proposed_price`  
- `itinerary_details`  
- `status`

**Relationships:**  
- N:1 → CustomTrip  
- N:1 → Agency

---

# 4. Social & Community Domain

## 4.1 **Review**
**Description:**  
User review created after a booking is completed.

**Attributes:**  
- `id`  
- `booking_id`  
- `user_id`  
- `rating`  
- `comment`   
- `created_at`

**Relationships:**  
- 1:1 → Booking  
- N:1 → User  
- 1:N → Comment
- 1:N → Media (entity_type = review)

---

## 4.2 **Comment**
**Description:**  
Comment on a review.

**Attributes:**  
- `id`  
- `user_id`  
- `review_id`  
- `content`  
- `created_at`

**Relationships:**  
- N:1 → Review  
- N:1 → User

---

## 4.3 **Favorite**
**Description:**  
Trip saved by a user in their favorites.

**Attributes:**  
- `id`  
- `user_id`  
- `trip_id`  
- `created_at`

**Relationships:**  
- M:N → User ↔ Trip

---

# 5. Coupons & Promotions Domain

## 5.1 **Coupon**
**Description:**  
Discount code that can be used for bookings.

**Attributes:**  
- `id`  
- `code`  
- `type`  
- `value`  
- `expiry_date`  
- `max_uses`  
- `agency_id` (optional)

**Relationships:**  
- 1:N → CouponUsage  
- 1:N → Booking 

---

## 5.2 **CouponUsage**
**Description:**  
Logs every use of a coupon by a user.

**Attributes:**  
- `id`  
- `coupon_id`  
- `user_id`  
- `booking_id`  
- `used_at`

**Relationships:**  
- N:1 → Coupon  
- N:1 → User  
- N:1 → Booking

---

# 6. Payment Domain

## 6.1 **Payment**
**Description:**  
Payment record associated with a booking.

**Attributes:**  
- `id`  
- `booking_id`  
- `amount`  
- `method`  
- `status`  
- `transaction_reference`  
- `created_at`

**Relationships:**  
- N:1 → Booking

---

# 7. Media / Images Domain (NEW)

## 7.1 **Media**
**Description:** Stores images linked to destinations and trips.

**Attributes:**
- `id`
- `url` (or BLOB)
- `entity_type` (ENUM: `trip`, `destination`)
- `entity_id`
- `created_at`

**Relationships:**
- N:1 → Trip (when entity_type = "trip")  
- N:1 → Destination (when entity_type = "destination")  

---

# ✔ End of Specification
