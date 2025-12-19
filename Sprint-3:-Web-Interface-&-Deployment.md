## [Issue 9: Develop HTML/JS Frontend](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/9)

Description:
Create a web interface to display PLC inputs and provide buttons to control outputs.

Definition of Done (DoD):
Inputs are displayed in real time on the web page.
User can toggle PLC outputs via interface buttons.
Web interface is responsive and user-friendly.

Blockers:
JSON data not updating correctly from backend.
Cross-origin or network issues between frontend and backend.

## [Issue 10: Connect Frontend to Python Backend via JSON API](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/10)

Description:
Implement a communication layer so the frontend can send commands and receive PLC state updates from Python backend.

Definition of Done (DoD):
Frontend can send output commands to backend.
Frontend updates input states in real time using backend data.

Blockers:
Backend API endpoints not working.
JSON formatting or parsing errors.

## [Issue 11: Test Full System](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/11)

Description:
Perform full integration testing of the system: PLC ↔ CM5 ↔ Website.

Definition of Done (DoD):
Inputs and outputs sync correctly between PLC, backend, and frontend.
User can reliably control PLC outputs from the website.
No crashes or disconnections observed during extended testing.

Blockers:
Network instability.
MQTT disconnections or latency.

## [Issue 12: Deploy Frontend on GitHub Pages](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/12)

Description:
Publish the web interface on GitHub Pages for remote access.

Definition of Done (DoD):
Website is publicly accessible.
Web interface connects successfully to backend and controls PLC outputs.

Blockers:
Incorrect GitHub Pages configuration.
networking issues between GitHub Pages and CM5 backend.