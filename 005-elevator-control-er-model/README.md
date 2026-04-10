# elevator-control-er-model

This is a database design for a smart elevator control system used in large multi-building environments.

In high-rise buildings, multiple elevators operate together across many floors; managing requests, assignments, movement and maintenance manually becomes complex.

so this is an attempt to structure that system.

---

## What this solves

* How many elevators exist in a building
* Which floors belong to which building
* Which elevators serve which floors
* What requests were generated from floors
* Which elevator handled a request
* How many rides an elevator completed
* What is the current status of each elevator
* Maintenance history for each elevator

---

## Core Idea

Instead of mixing real-time and static data, the design separates responsibilities clearly:

* `floor_request` : user intent (request from floor)
* `ride_assignment` : which elevator handles it
* `ride_log` : actual movement of elevator
* `elevator_status` : real-time state tracking
* `maintenance` : historical maintenance records

---

## Entities

* building
* floor
* elevator_shaft
* elevator
* elevator_floor_map
* floor_request
* ride_assignment
* ride_log
* elevator_status
* maintenance

---

## Relationships (simple view)

* one building : many floors
* one building : many shafts
* one shaft : one elevator
* one elevator : many rides
* one floor : many requests
* one request : one assignment
* one elevator : many assignments
* one elevator : many maintenance records
* elevators and floors have many-to-many mapping

---

## ER-Diagram

![elevator-control-er-model](./elevator-control-er-model.png)

---

## Small Decisions that Matter

* request, assignment and ride are separated
* mapping table allows flexible floor coverage
* status is tracked separately for real-time updates
* maintenance history is preserved independently

