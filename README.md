# CHI 2027 Attendee Companion (Pittsburgh)

A mobile-first, accessible web companion designed for the **CHI 2027 Digital Experience** in Pittsburgh, PA (David L. Lawrence Convention Center).

## Key Features
* **Privacy-First Keyword Personalization:** Attendees select research topics on arrival (saved locally via `localStorage` with no account or sign-in required).
* **Live Indoor Context & Multi-Day Schedule:** Displays current indoor location (`Main Lobby • Level 1 Atrium`), horizontally scrollable **Today** sessions, and tabbed **Next Sessions** (**Tomorrow**, `05/13/2027`, `05/14/2027`).
* **Voice-Enabled Search & Autocomplete:** Instant keyword, presenter, and session suggestions paired with Web Speech voice input.
* **Indoor Wayfinding & Step-Free Options:** One-tap **Locate Venue** opens walking directions, an interactive indoor floor map, and **Use Map / Use Elevator** route options.
* **Comfort & Amenities Locator:** Dedicated tabbed directory for **Rest Areas**, **Water Spots**, **Food & Snacks**, and **Vending** with individual **Locate** routing and smart back navigation.
* **Direct ACM Digital Library Integration:** Clicking any paper title opens an abstract summary and links directly to the ACM Digital Library in a new browser tab.
* **Inclusion & Accessibility Support:** Semantic HTML/ARIA screen-reader support, keyboard navigation, on-demand **Request Volunteer Support**, and geofence-ready **Locate Event Center** and **Exit Event** actions.

## Tech Stack & License
* Built with vanilla HTML5, CSS3, and JavaScript (connected to the live SIGCHI program dataset with offline fallback).
* Licensed under the **MIT License**.
