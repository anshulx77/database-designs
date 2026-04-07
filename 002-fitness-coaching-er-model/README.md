# fitness-coaching-er-model

This is a database design for an online fitness coaching platform.

Initially, coaching was happening through Instagram DMs and video calls; but as the number of clients grows, managing plans, sessions and progress like that becomes difficult.

so this is an attempt to structure that system properly.

---

## What this solves

* Who are trainers and who are clients
* Which plans are available
* Which client is subscribed to which plan
* When a subscription starts and ends
* How sessions are scheduled
* How progress and check-ins are tracked
* Payment status for subscriptions

---

## Core Idea

Instead of putting everything inside one table, the design separates responsibilities:

* `users` : base entity (client and trainer)
* `trainer` : trainer-specific details
* `subscription` : connects user and plan over time
* `sessions` : scheduled interaction between trainer and client
* `progress` : stores check-ins and body metrics

this makes the system flexible enough to handle:

* one trainer : many clients
* one client : multiple plans over time

---

## Entities

* users
* trainer
* fitness_plan
* subscription
* payment
* sessions
* progress
* trainer_report
* diet
* activity

---

## Relationships (simple view)

* one user : one trainer profile (if role = trainer)
* one trainer : many fitness plans
* one user : many subscriptions
* one trainer : many sessions
* one user : many sessions
* one user : many progress records

---

## ER-Diagram

![fitness-coaching-er-model](./fitness-coaching-er-model.png)

---

## Small Decisions that Matter

* trainer is separated from user, keeps base table clean
