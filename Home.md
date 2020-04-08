Welcome to the WLED Doorbell usermod wiki!

This repo has modifications to make the WLED project work as a doorbell button, and doorbell chime.

The button will post a MQTT message to the MQTT server configured.

The chime side will see that MQTT message and play a little tune.  The chime side is configured to use IO pins to momentarly trigger solenoids matching the state of the first 3 LED's

This allows chimes to be played remotely using E1.31, or using some of the built in sequences, or any other feature that WLED support for turning on and off LED's

Each LED must be reset to off before the solenoid can be triggered again.

One key thing that had to be added outside of the usermod section, was the user mqtt subscription and notifications.
