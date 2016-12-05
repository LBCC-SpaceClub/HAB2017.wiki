This page will outline some thoughts about the stabilized ship station.  It's purpose is to accurately point the video receiver at our HAB payload throughout the flight, using GPS coordinates from a combination of inputs including iridium satellite, serial data included in the network link, aprs packets from aprs.fi, aprs packets from Direwolf, and possibly reported signal strength from the video receiver itself.  The software will run on a laptop (probably win 10 or linux) connected to the ground station.

The current plan is to use an arduino or raspberry pi on the ground station, which will accept two gps locations from the laptop and perform the task of pointing the antenna array.  Another possible input would be to point using signal strength from the receiver, which would probably look like x,y coordinates.  It's probably a good idea to plan for BOTH types of inputs from the beginning, so we can add a manual tracking mode as well.

The ship station will use two motors to point the array.  Stepper motors have been suggested instead of servos, which are what the current ground station version uses.  These motors will perform pitch and yaw motions, ignoring roll.  That's because our receiver is round and will not be affected by roll.  The yaw will need to be able to move at least 360 degrees, and pitch will need to range from 0 up to at least 90 degrees.

The calculations will need to account for the roll, pitch, and yaw of the ship itself, as well as the distance and altitude difference between the receiver and transmitter.

The ship itself is likely to be moving forward, as well as roll, pitch, and yawing in the water.  The roll, pitch and yaw will need to be accounted for because each of these will change the relative angles of the receiver, compared to the deck of the ship.  The ship isn't very fast, so it's location can be averaged out over several GPS readings, to improve accuracy.

Laptop tasks:
***

Use a GUI to select between several reception sources.  Different sources will have different connection characteristics such as polling frequency and reception source.  A manual input option will also be useful.

Once an input source has been selected, watch that source for new GPS signals and send a signal via serial message to the arduino, with the target coordinates.

Arduino tasks:
***

Listen to serial input from the PC, which will contain GPS coordinates of the target.

Poll the GPS shield every 3 seconds for the current ship station location (and speed?).  If unavailable, use old info.

Poll the BN055 IMU every x milliseconds for the current angle and compass heading.  Feed this info into a PID routine to constantly adjust the two stepper motors.