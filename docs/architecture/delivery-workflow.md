# FoodBridge – Donation and Delivery Workflow

## Purpose

This document describes the intended coordination flow from a donor's food offer through NGO acceptance and volunteer-assisted delivery.

## Workflow

```mermaid
flowchart TD
    A[Donor creates food donation] --> B[Backend validates and stores donation]
    B --> C[Matching process identifies eligible NGO]
    C --> D[NGO reviews donation]
    D --> E{NGO accepts?}
    E -- No --> F[Offer remains available for other eligible NGOs]
    F --> C
    E -- Yes --> G[Backend confirms one acceptance]
    G --> H[Delivery task is created or made available]
    H --> I[Volunteer accepts / is assigned]
    I --> J[Volunteer collects food from donor]
    J --> K[Volunteer transports food to NGO]
    K --> L[NGO confirms receipt]
    L --> M[Donation and delivery status updated]
```

## Suggested lifecycle states

Use the exact state names already defined in the application. A typical lifecycle may include:

- Available
- Accepted
- Awaiting volunteer
- Assigned
- Picked up
- In transit
- Delivered
- Expired
- Cancelled

Do not add these states to documentation as implemented unless they match the backend enums, entities and API behavior.

## Responsibilities

| Participant | Responsibility |
|---|---|
| Donor | Provides accurate food details, quantity, pickup location and availability deadline |
| NGO | Reviews the offer and confirms acceptance / receipt |
| Volunteer | Coordinates pickup and delivery and updates delivery progress |
| Backend | Validates state transitions and stores authoritative status |
| Admin | Monitors platform activity and resolves operational issues |

## Tracking and maps

The frontend includes Leaflet according to the supplied package information. Describe live GPS tracking only if the application actually obtains and updates volunteer location and exposes that information to the relevant users. A map displaying fixed locations or a route is not, by itself, proof of live GPS tracking.

## Verification note

This workflow is a documentation model. Confirm the actual delivery assignment rules, status transitions, map behavior and receipt confirmation in the code before describing them as completed features.
