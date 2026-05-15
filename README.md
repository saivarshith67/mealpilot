# MealPilot

AI-powered meal automation platform built using Swiggy MCP.

## Overview

MealPilot is a mobile-first automation platform that proactively schedules and places food orders based on user routines such as:

* Office commute timing
* Workout schedules
* Daily meal plans
* Live ETA and traffic conditions
* Recurring family meal routines

Instead of manually opening a food delivery app every day, MealPilot predicts the right ordering time and automatically places food orders so meals arrive exactly when needed.

---

# Problem

Food ordering today is reactive.

Users usually:

* Order only after becoming hungry
* Wait long delivery times after reaching home
* Forget meal schedules during work or workouts
* Struggle to maintain consistent nutrition routines

MealPilot solves this using proactive AI-driven meal automation.

---

# Solution

MealPilot combines:

* AI workflow orchestration
* Commute-aware scheduling
* Nutrition planning
* Automated delivery coordination

The system analyzes user context and triggers food orders automatically using Swiggy MCP APIs.

Example:

1. User leaves office
2. Google Maps provides live ETA
3. AI calculates ideal order timing
4. Swiggy order is automatically placed
5. Food arrives shortly after user reaches home

---

# Tech Stack

## Frontend

* Flutter

## Backend

* Python
* FastAPI

## Database

* PostgreSQL

## AI Workflow Engine

* LangGraph

## Integrations

* Swiggy MCP APIs
* Google Maps APIs
* Notification Services

---

# Architecture Overview

```mermaid
flowchart TD
    A[Flutter Mobile App] --> B[FastAPI Backend]
    B --> C[LangGraph AI Workflow Engine]
    C --> D[User Context Analysis]
    D --> E[ETA + Schedule Prediction]
    E --> F[Swiggy MCP APIs]
    F --> G[Restaurant + Delivery Partner]

    H[Google Maps APIs] --> D
    I[Workout / Calendar Data] --> D
    J[User Preferences] --> D
```

---

# MCP Integration

MealPilot uses Swiggy MCP APIs as the execution layer for:

* Automated food ordering
* Dynamic delivery coordination
* Recurring meal workflows
* Real-time order tracking
* Smart destination updates

The AI workflow determines:

* What to order
* When to order
* Where the food should be delivered

based on real-time contextual signals.

---

# Key Features

## Commute-Aware Ordering

Automatically places food orders based on office exit timing and travel ETA.

## Gym Meal Automation

Schedules high-protein or calorie-controlled meals after workouts.

## Smart Meal Scheduling

Creates recurring breakfast, lunch, and dinner workflows.

## Dynamic Delivery Coordination

Future scope includes live destination updates using real-time user movement.

## Mobile-First Experience

Built primarily for mobile automation workflows and notifications.

---

# Future Scope

* AI-powered nutrition recommendations
* Enterprise office meal automation
* Family meal coordination
* Grocery automation via Instamart
* Adaptive learning based on user behavior
* Smart recurring subscriptions

---

# Why This Project

MealPilot aims to transform food delivery from a reactive action into a proactive intelligent system.

The goal is to reduce decision fatigue, improve meal consistency, and create a seamless food automation experience for busy users.

---

# Status

Currently in prototype and architecture planning phase.

Initial focus areas:

* MCP integration workflows
* AI scheduling logic
* ETA prediction system
* Mobile automation experience

