# 1.Achievements
* Completed major front-end modules: login/registration, map display, scooter availability status, booking interface, and order display.
* Integrated Leaflet-based map to show real-time scooter locations.
* Implemented user role-based interfaces for both web and mobile: admin dashboard and user app.
* Developed scooter management module with battery level tracking, maintenance status, and edit functions.
* Finalized order management module with rental duration tracking, time stamps, and status update logic.
* Enabled core functionality for mobile app including scooter listing, rental initiation, and real-time battery status updates.
# 2.Challenges Encountered
* Mobile map initially failed to render due to incorrect Leaflet map container settings.
* Inconsistent order status updates caused bugs in the real-time order page view.
* Long text inputs in mobile registration forms led to UI overflow.
* Session persistence on mobile client was unstable, occasionally reverting to default user after logout.
# 3.Bug Fixes and Improvements
* Fixed mobile map rendering by adjusting Leaflet initialization based on container lifecycle.
* Improved order page logic to correctly update views based on current vs. history mode.
* Added front-end validation to limit registration input length and format.
* Refactored token storage and login flow for stable user session handling.
* Optimized scooter availability update after order submission.、
# 4.Work Carried to Next Sprint
* Fixing time synchronization issues between server and client-side rental time stamps.
* Implementing real-time updates via WebSocket for scooter location and status.
* Enhancing analytics dashboard in admin panel (e.g., revenue, usage trend graphs).
