This page will outline some thoughts about the stabilized ship station.  It's purpose is to accurately point the video receiver at our HAB payload throughout the flight, using GPS coordinates from a combination of inputs including iridium satellite, serial data included in the network link, aprs packets from aprs.fi, aprs packets from Direwolf, and possibly reported signal strength from the video receiver itself.  The software will run on a laptop (probably win 10 or linux) connected to the ground station.

The current plan is to use an arduino or raspberry pi on the ground station, which will accept two gps locations from the laptop and perform the task of pointing the antenna array.  Another possible input would be to point using signal strength from the receiver, which would probably look like x,y coordinates.  It's probably a good idea to plan for BOTH types of inputs from the beginning, so we can add a manual tracking mode as well.

The ship station will use two motors to point the array.  Stepper motors have been suggested instead of servos, which are what the current ground station version uses.  These motors will perform pitch and yaw motions, ignoring roll.  That's because our receiver is round and will not be affected by roll.  The yaw will need to be able to move at least 360 degrees, and pitch will need to range from 0 up to at least 90 degrees.

The calculations will need to account for the roll, pitch, and yaw of the ship itself, as well as the distance and altitude difference between the receiver and transmitter.

The ship itself is likely to be moving forward, as well as roll, pitch, and yawing in the water.  The roll, pitch and yaw will need to be accounted for because each of these will change the relative angles of the receiver, compared to the deck of the ship.  The ship isn't very fast, so it's location can be averaged out over several GPS readings, to improve accuracy.

Laptop algorithm:
***

Find RXCoords by averaging GPS values over several seconds.
Find TXCoords by listening for a GPS packet from the payload.

yaw = findYaw( RXCoords, TXCoords ):

pitch = findPitch( RXCoords, TXCoords ):
  
moveArray( yaw, pitch ):
  Send a move command with yaw and pitch to the arduino.

Arduino algorithm:
***

Move array to 