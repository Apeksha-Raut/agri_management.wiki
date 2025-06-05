# Agri Management App

A Frappe app designed to manage agricultural processes including fertilizer scheduling and plantation management.

## Features

- **Fertilizer Event Doctype:** Manage fertilizer application records.
- **Plantation Master:** Track plantation details with a custom button to quickly create fertilizer events.
- **Calendar View:** Visualize fertilizer events using a custom calendar interface (`fertilizer_event_calendar.js`).

## Doctypes

- **Farm Master**  
  Manage details related to farms.

- **Crop Master**  
  Manage crop varieties and related info.

- **Fertilizer Plan** *(Child Doctype)*  
  Used as a child table inside **Crop Master** and **Plantation Master** to plan fertilizer schedules.

- **Plantation Master**  
  Manage plantation details with quick access to fertilizer events.

- **Fertilizer Event**  
  Record and track fertilizer events to show in calendar view.