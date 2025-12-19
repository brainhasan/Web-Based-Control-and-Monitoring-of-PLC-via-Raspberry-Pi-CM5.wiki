## [Issue 5: Implement Python Scripts to Read PLC Inputs](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/5)

Description:
Write Python scripts that subscribe to PLC MQTT topics and read input states.

Definition of Done (DoD):
Python backend reads PLC input states correctly via MQTT.
Input values are logged or stored locally for testing.

Blockers:
Incorrect topic names or payload format from PLC.
Network issues between CM5 and PLC.

## [Issue 6: Implement Python Scripts to Control PLC Outputs](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/6)

Description:
Develop Python scripts to send MQTT messages that control PLC outputs based on commands.

Definition of Done (DoD):
Python scripts can toggle PLC outputs reliably.
Output states match commands sent from Python backend.

Blockers:
Incorrect PLC configuration for output control.
MqTT broker issues.

## [ Issue 7: Test End-to-End Communication with PLC](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/7)

Description:
Ensure that the Python backend can read inputs and control outputs successfully with the PLC.

Definition of Done (DoD):
Inputs read from PLC are accurate.
Outputs controlled from Python backend respond correctly.
System can run continuously without crashes or disconnections.

Blockers:
MQTT latency or disconnections.
PLC hardware communication errors.

## [Issue 8: Integrate GitHub Gist JSON Storage](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/8)

Description:
Store PLC input/output states in a JSON file on GitHub Gist for remote monitoring.

Definition of Done (DoD):
Python backend updates Gist with PLC input states.
Changes on Gist can be read by the frontend or other systems.

Blockers:
GitHub API rate limits.
Authentication or network issues.