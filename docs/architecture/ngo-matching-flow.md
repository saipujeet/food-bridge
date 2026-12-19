# FoodBridge – Time-Aware NGO Matching Flow

## Purpose

This document describes the intended matching concept: prioritize eligible nearby NGOs first, then widen the search area as the food's remaining availability time decreases.

## Conceptual flow

```mermaid
flowchart TD
    A[Donor submits food donation] --> B[Validate donation details and availability window]
    B --> C[Find eligible NGOs]
    C --> D[Search initial radius: 5 km]
    D --> E{Eligible NGO found?}
    E -- Yes --> F[Rank eligible NGOs]
    F --> G[Present / notify matching NGO candidates]
    G --> H[NGO accepts donation]
    H --> I[Confirm acceptance atomically]
    I --> J[Proceed to delivery coordination]
    E -- No --> K[Check remaining food time]
    K --> L{More time available?}
    L -- Yes --> M[Expand search radius according to configured policy]
    M --> C
    L -- No --> N[Mark offer expired or unavailable]
```

## Matching considerations

A robust matching decision can consider:

1. Distance between the donor and NGO.
2. NGO eligibility and operating availability.
3. Remaining NGO food-receiving capacity.
4. Food type and quantity compatibility, if supported.
5. Donation expiry / collection deadline.
6. Whether the donation is still available and has not already been accepted.

## Radius policy

The project's stated concept starts with a 5 km radius and expands the search area as the available time decreases. If the deployed application uses specific steps (for example, 5 km, 10 km, 15 km and 20 km), document those exact configured values after confirming them in the matching service.

## Concurrency and duplicate acceptance

The backend should ensure that only one NGO can successfully accept a particular donation. This should be enforced server-side using a transactional state change or equivalent concurrency-safe mechanism. A frontend button being disabled is not sufficient protection.

## Verification note

This is a design-level description of the matching concept. Before claiming every step as implemented, verify the matching service, radius configuration, eligibility filters, expiry handling and concurrent acceptance logic in the backend source code.
