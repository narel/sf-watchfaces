# SF Light privacy notice

Version 0.1.0, 20 December 2026 · [Polski](prywatnosc-light.md)

SF Light displays data available on your watch. It has no user accounts, advertising or analytics. It makes no internet requests and sends no data to the developer.

- **SensorHistory** supplies the last heart rate sample when the watch has no current reading, and fallback readings for Body Battery and altitude. On the fēnix 5 family it also gives air pressure and sensor temperature, and on the fēnix 5 Plus also stress.
- **ComplicationSubscriber** lets the face read system values and open the corresponding watch features on a long press. These include weekly running and cycling distance, floors, intensity minutes, Pulse Ox, respiration, Body Battery, stress, calories, altitude, sleep score, VO2 max, sunrise and sunset.
- **Positioning** lets the face use the weather observation location to calculate upcoming sunrise and sunset times, including tomorrow's events. It may use that location after the weather readings expire. It does not activate GPS, save coordinates to persistent storage or record a route. The fēnix 5 family has no weather, so there the face computes sunrise and sunset from the last position that the system keeps, for example after an activity with GPS. Without a location it uses available system times or displays dashes.

The face uses health, recovery time, activity, battery, connectivity, weather, alarm count, Do Not Disturb and notification count data for display. It does not read message contents. It keeps readings in memory for a short time and creates no permanent measurement history. Diagnostics identify unavailable field types without logging measurement values.

Connect IQ stores the five field selections, daily resting calorie setting, theme, battery display (not on the fēnix 5 family) and the switch for heart rate every 30 seconds at rest (shown only on MIP watches) as watch face properties. You can change them on the watch and, after store installation, in the Connect IQ app. On the fēnix 5, 5X, quatix 5 and tactix Charlie only in the Connect IQ app. Garmin's own policies apply to Garmin services and synchronization.
