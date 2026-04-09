# event-parking-er-model

This is a database design for a multi-zone event parking system.

During large events like Comic-Con, thousands of vehicles arrive across different days; managing entry, spot allocation, reservations and payments manually becomes chaotic.

so this is an attempt to structure that system.

---

## What this solves

* What vehicles entered the parking facility
* What type of vehicle entered
* Which parking spot was assigned
* Which zone and level the spot belongs to
* Whether the spot was reserved for a category
* When the vehicle entered and exited
* What ticket was issued
* How parking charges are calculated
* Payment status for each session

---

## Core Idea

Instead of handling everything in one flow, the design separates key responsibilities:

* `vehicle` : stores vehicle details
* `parking_ticket` : generated at entry
* `parking_session` : tracks entry to exit lifecycle
* `parking_spot` : allocated space inside zones
* `payment` : records transaction after session

---

## Entities

* vehicle
* vehicle_category
* parking_zone
* parking_spot
* spot_category
* reservation_type
* spot_reservation
* parking_ticket
* parking_session
* price_rate
* payment

---

## Relationships (simple view)

* one vehicle : many sessions
* one vehicle : many tickets
* one parking zone : many spots
* one spot : many sessions over time
* one session : one payment
* one category : many vehicles
* one spot category : many spots
* one reservation type : many reserved spots

---

## ER-Diagram

![event-parking-er-model](./event-parking-er-model.png)

---

## Small Decisions that Matter

* ticket and session are separated (entry vs full lifecycle)
* spot is reusable across multiple sessions
* reservation handled separately for flexibility
* pricing linked to vehicle category
* payment tied to session, not vehicle
