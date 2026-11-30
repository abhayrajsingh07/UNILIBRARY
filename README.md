# UNILIBRARY
Reserve seats in library

UniLibrary is a simple library seat and room reservation demo. Students can browse resource availability, reserve a seat or room for a time slot, and manage their bookings. Administrators can review bookings and block resources for maintenance.

## Run locally

No build tools or dependencies are required. Clone or download the repository, then open `index.html` in a browser.

## Demo sign-in

- **Student:** Choose **Student** and enter any name and ID.
- **Administrator:** Choose **Administrator** and use:
  - Username: `admin`
  - Password: `admin123`

## Features

- Seat map for Silent Hall, Study Lounge, Computer Corner, Reading Rooms, and Discussion Rooms
- Booking slots of 4, 8, or 10 hours
- Live resource availability and occupancy indicators
- Booking history, cancellation, and notifications
- Admin dashboard for active bookings and maintenance blocks
- Responsive layout with light and dark color themes

Demo data is stored in the browser's `localStorage`. Use **Reset demo data** in the administrator dashboard to restore the sample data for that browser.

## Project files

- `index.html` — page structure
- `style.css` — layout and styling
- `script.js` — booking and application behavior
