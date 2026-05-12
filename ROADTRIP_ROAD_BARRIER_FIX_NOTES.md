# RoadTrip Road Barrier Fix

Changes made in this version:

- Replaced the previous fallen-road-sign visual with a clearer road barrier / road block.
- The obstacle now uses a yellow/orange horizontal board with black diagonal warning stripes, support legs, feet, outline, and shadow.
- Internal enum name `OBS_FALLEN_SIGN` is kept to avoid unnecessary project-wide refactoring, but the LCD visual is now a road barrier.
- Other obstacle logic is unchanged.
