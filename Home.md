# Agri Management App

**Agri Management** is a custom Frappe application designed to streamline and manage agricultural operations. It includes features like plantation tracking, fertilizer planning, and calendar-based fertilizer event management.

---

## Features

- **Plantation Master** with an integrated button to create fertilizer records.
- **Fertilizer Event Doctype** with calendar view support for visual scheduling.
- **Fertilizer Plan** as a child table to manage fertilizer schedules within master records.
- User-friendly structure for managing farms, crops, plantations, and fertilization activities.

---

## Doctypes

- **Farm Master**  
  Manage details related to farms.

- **Crop Master**  
  Manage crop varieties and related information.

- **Plantation Master**  
  Track plantation details with the ability to directly create linked fertilizer events.

- **Fertilizer Event**  
  Record and track fertilizer application schedules, viewable in a calendar format.

- **Fertilizer Plan** *(Child Doctype)*  
  Used as a child table inside **Crop Master** and **Plantation Master** to plan fertilizer schedules.

---

## Calendar View

The `Fertilizer Event` doctype includes a custom calendar view using `fertilizer_event_calendar.js`, allowing users to visualize fertilizer application timelines efficiently.

---

## Installation

1. Clone the app into your bench instance:
   ```bash
   cd frappe-bench/apps
   git clone https://github.com/Apeksha-Raut/agri_management.git