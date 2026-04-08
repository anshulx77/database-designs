# clinic-workflow-er-model

This is a database design for a modern clinic workflow system.

Initially, everything happens manually or through scattered tools; but as patients, doctors and tests increase, managing appointments, consultations and reports becomes messy.

so this is an attempt to structure that workflow.

---

## What this solves

* Who are the doctors and what are their specializations
* Which patient booked which appointment
* Whether an appointment resulted in a consultation
* What tests were prescribed
* What reports were generated
* How payments are tracked
* How one patient can have multiple visits

---

## Core Idea

Instead of mixing everything into one flow, the design separates each step clearly:

* `appointment` : booking between patient and doctor
* `consultation` : actual visit after appointment
* `test` : diagnostic tests prescribed
* `report` : results generated from tests
* `payment` : financial record linked to tests

---

## Entities

* users
* doctor
* specialization
* appointment
* consultation
* test
* report
* payment

---

## Relationships (simple view)

* one user : one doctor profile (if role = doctor)
* one specialization : many doctors
* one patient : many appointments
* one doctor : many appointments
* one appointment : one consultation
* one consultation : one report
* one report : many tests

---

## ER-Diagram

![clinic-workflow-er-model](./clinic-workflow-er-model.png)

---

## Small Decisions that Matter

* specialization separated from doctor, avoids rigid ENUM
* appointment and consultation treated differently
* tests linked to reports, not directly to users
* payment linked to test, not appointment
