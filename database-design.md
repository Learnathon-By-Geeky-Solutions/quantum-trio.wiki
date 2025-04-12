# 🗄️ Database Design

CareHub's database is structured to support a scalable, multi-role platform that connects users and shops through service bookings. Below is a breakdown of key models and their relationships.

---

## 🧑 User System

### `MyUser`
Handles authentication and role separation: `user`, `shop`, or `admin`.

- `email`, `password`, `user_type`
- Custom manager for user/superuser creation

### `UserProfile`
Extends `MyUser` with additional user info.

- One-to-One with `MyUser`
- Fields: first_name, last_name, gender, DOB, phone, address, coordinates, profile_picture

### `ShopProfile`
Represents a shop and its public/business details.

- One-to-One with `MyUser`
- Fields: shop_name, shop_title, shop_info, shop_rating, shop_owner, contact, website, location, picture, gender, status, landmarks
- `member_since` records registration date

---

## 🏪 Shop System

### `ShopWorker`
Each shop can have many workers.

- Linked to `ShopProfile`
- Includes name, email, phone, profile_pic, experience, rating
- Many-to-Many with `Item` for expertise

### `ShopService`
Links `ShopProfile` with services (`Item`) they offer.

- Includes `price` per item for each shop

### `ShopGallery`
Images uploaded by a shop with optional descriptions.

- Linked to `ShopProfile`
- Fields: image, description, uploaded_at

### `ShopReview`
Ratings & reviews submitted by users for shops.

- Linked to `ShopProfile`
- Includes rating, optional review text, timestamp

### `ShopSchedule`
Weekly availability schedule for each shop.

- Fields: day_of_week, start, end
- Linked to `ShopProfile`

### `ShopNotification`
Sends notifications to shops.

- Linked to `ShopProfile`
- Fields: title, message, type (booking/payment/message/general), is_read, created_at

---

## 📦 Service & Item System

### `Service`
High-level service categories like "Haircut", "Makeup", etc.

### `Item`
Specific services offered under a `Service`.

- Fields: name, service_type, gender_preference
- Connected to `ShopService`, `BookingSlot`, `ShopWorker`

---

## 📅 Booking System

### `BookingSlot`
Tracks service appointments.

- Linked to: `UserProfile`, `ShopProfile`, `ShopWorker`, `Item`
- Fields: date, time, notes, status, payment_status
- Can be marked `completed` when finished

---

## 🌍 Location Hierarchy

Hierarchical location models help accurately tag users and shops:

- `Division` > `District` > `Upazilla` > `Area` > `Landmark`
- Shops and users can be associated with these for filtering/searching

---

## ⭐ Reviews

### `ReviewCarehub`
Generic reviews using Django's `GenericForeignKey`.

- Can be attached to users, shops, workers, services, etc.

---

## 🔄 Entity Relationships Overview

- One `MyUser` → One `UserProfile` or `ShopProfile`
- One `ShopProfile` → Many `ShopWorker`, `ShopService`, `ShopGallery`, `BookingSlot`
- One `UserProfile` → Many `BookingSlot`
- One `Item` → Many `BookingSlot`, `ShopService`, `ShopWorker` (expertise)

---

## 📊 ER Diagram Suggestion

To visually represent this design, consider generating an ER diagram using tools like [dbdiagram.io](https://dbdiagram.io), [draw.io](https://draw.io), or [Django Graph Models](https://github.com/django-extensions/django-extensions).

```md
![Database ER Diagram](https://github.com/your-repo/wiki-assets/er-diagram.png)
