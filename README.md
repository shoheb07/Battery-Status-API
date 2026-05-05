# Battery-Status-API
A complete web app to check battery status using the Battery Status API (works in some browsers like Chrome/Edge on Android; not supported in many desktop browsers).

Battery Status Web App

Overview

This project is a simple web application that displays the device’s battery level and charging status in real time. It uses the browser’s Battery Status API to fetch battery information and updates the UI dynamically.


Features

- Displays current battery percentage
- Shows charging / not charging status
- Visual battery bar indicator
- Dynamic color changes:
  - Green → High battery
  - Orange → Medium battery
  - Red → Low battery
- Real-time updates when battery level or charging state changes


Technologies Used

- HTML
- CSS
- JavaScript (Battery Status API)


How It Works

The app uses:

navigator.getBattery()

This returns a battery object with:

- "battery.level" → battery percentage (0 to 1)
- "battery.charging" → boolean (true/false)

Event listeners are used:

- "levelchange"
- "chargingchange"

These ensure the UI updates automatically when the battery status changes.


Installation / Setup

1. Download or copy the project files
2. Save the code as:

index.html

3. Open the file in a browser


Usage

- Open the app in a supported browser
- The battery status will be displayed automatically
- No user interaction required


Browser Support

The Battery Status API is not supported in all browsers due to privacy concerns.

Works Best On:

- Google Chrome (Android)
- Chromium-based browsers

Limited / Not Supported:

- Safari
- Firefox
- Most desktop browsers


Limitations

- May not work on all devices or browsers
- Requires browser permission (in some cases)
- Cannot access battery health (only level and charging status)


Future Improvements

- Add battery time remaining (if available)
- Convert into a Progressive Web App (PWA)
- Add notifications for low battery
- Improve UI with animations and themes


License

This project is open-source and free to use for learning purposes.
