This page contains information on hardware configuration for sensors such as wiring and physical layout.


# Ultrasonic

The CRUES robots use three HC-SR04 ultrasonic range sensors each. A tutorial for using this sensor can be found [here](https://tutorials-raspberrypi.com/raspberry-pi-ultrasonic-sensor-hc-sr04/). A very basic datasheet can be found [here](https://www.mouser.com/ds/2/813/HCSR04-1022824.pdf), but [this one](https://www.electroschematics.com/wp-content/uploads/2013/07/HC-SR04-datasheet-version-2.pdf) is slightly better.


## Pins

The sensor has 4 pins. Vcc and Gnd for power supply which can be connected to the Vreg output of the power distribution board. When the Trig pin receives a high pulse, the sensor activates. The Echo pin then outputs high until the sensor receives a response, so the duration of the high signal can be used to calculate the range.

The HC-SR04 uses 5V logic, but the Raspberry Pi's GPIO logic level is 3.3V. There for a 2:1 voltage divider is required on the Echo pin. 3.3V is above the activation threshold for the Trig pin, so this pin can be connected directly to the Pi.

Ultrasonic sensors need a few seconds after powering up to settle, so initial readings may not be accurate and should be ignored.


## Placement

The sensors have a minimum range of 2cm (confirmed by testing in the lab). Therefore they need to be offset from the edge of the robot by this distance so as to be able to sense objects directly adjacent to the robot.

The sensors cover a measuring angle of 15°. Sensors should be spaced at angles of around 30°.

The nominal maximum range is 4m, but this can vary depending on the size and material of the sensed object. Within the maze, this is unlikely to be an issue. However, if the sensor returns a range of around 4m, it is possible the actual distance is more than this.


## Timing and synchronisation

The datasheet recommends a cycle period of at least 50 ms. With three sensors synchronised, that means a cycle of 150 ms, or a maximum rate of 6.7 Hz. If three robots are synchronised, a maximum rate of 2 Hz is probably realistic. Synchronisation works by starting a scan at an offset from an integer number of seconds in Posix time. This requires all robots to have a shared global clock, which can be obtained by syncing time using NTP, as explained [here](https://www.dyclassroom.com/reference-server/how-to-sync-linux-server-time-with-ntp-network-time-protocol-server).
