## [Issue 1: Configure Buildroot for CM5](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/1)

Description:
Install and configure Buildroot on the CM5 hardware platform. Ensure the environment is ready for building and deploying a minimal Linux system image with Python3 and networking utilities.

Definition of Done (DoD):
Buildroot is successfully installed on the development machine.
Minimal Linux image can be built without errors.
The image boots on CM5 hardware.

Blockers:
Missing dependencies on the host system.
CM5 hardware not available or not connected.

## [Issue 2: Cross-compile and Deploy Linux Image](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/2)
Description:
Use Buildroot to cross-compile a Linux image and deploy it on the Raspberry Pi CM5. Verify that the system boots and basic networking is functional.

Definition of Done (DoD):
Linux image is compiled successfully.
Image is transferred to CM5 storage (SD/eMMC).
CM5 boots and networking utilities are functional.

Blockers:
Bootloader issues or improper image flashing.
Missing kernel modules required for networking.

## [Issue 3: Install and Configure Mosquitto MQTT Broker](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/3)

Description:
Install the Mosquitto MQTT broker on the CM5 to enable communication with the PLC.

Definition of Done (DoD):
Mosquitto broker is installed and running on CM5.
Configuration allows publishing and subscribing to topics locally.
Broker starts automatically on system boot.

Blockers :
Missing dependencies for Mosquitto.
Firewall or networking issues preventing MQTT connections.


## [Issue 4: Test MQTT Communication with PLC](https://github.com/brainhasan/Web-Based-Control-and-Monitoring-of-PLC-via-Raspberry-Pi-CM5/issues/4)

Description:
Verify that CM5 can publish and subscribe to topics with the Siemens LOGO! PLC via MQTT.

Definition of Done (DoD):
Python test scripts can read PLC inputs via MQTT.
Python test scripts can send output commands to PLC via MQTT.
Communication is stable and consistent.

Blockers:
PLC not configured for MQTT or network unreachable.
Incorrect MQTT topic configuration.