Project Overview

CovidTracker is a minimal, modular command-line application that demonstrates:

User and admin registration / login

Admin CRUD operations over user COVID data

Self-assessment for users using configurable risk factors

Zone classification (RED / ORANGE / GREEN) computed from pincode-level cases

The code is intentionally kept modular, testable and extensible to allow small additions during an interview/assessment.

Features

Register and Login (Admin & Regular users)

Admin can add / update / delete COVID records for users

Users can perform a self-assessment composed of boolean factors

Compute zone (RED/ORANGE/GREEN) for a pincode using percentage thresholds

Simple CLI command processor (sample commands included)

Clear separation of concerns following SOLID principles and common design patterns