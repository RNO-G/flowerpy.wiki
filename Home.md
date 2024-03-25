A quick tutorial on operating the FLOWER board with an Ice-Controller board

The photo below shows items shipped to Uppsala University, December, 2023. 
The controller board is powered over a 6-pin molex connector-cable assembly. This should be hooked into a suitable bench-top power supply, at typical 'battery' voltages (24-32V, at least 1A capable) 

In this setup the FLOWER is powered directly by the Controller board, which generates a 5V rail on-board. This power is distributed to the FLOWER over a 4-pin molex connector-cable assembly, as pictured. This cable is *not* reversible -- connect the side with the green sharpie mark to the controller board side.
A data connection is required, as well, as pictured over the mini-SAS cable. Use the 'right'-side connectors for each, when viewing from the bottom of the controller board. The left-side connectors are intended for the RADIANT board.
![image_16882945](https://github.com/RNO-G/flowerpy/assets/8269795/5a95dc94-7a4c-44b6-a99c-d36552766c08)

Once hooked up, the Beaglebone Black on the Controller can be connected to a network using the Ethernet port and accessed over SSH with the standard RNO-G login credentials

Power can be enabled/disabled to the FLOWER board by using the controller-console. See ~/rno-g-BBB-scripts/uart/ for the exe file.
These are the commands:

#LOWTHRESH-ON

#LOWTHRESH-OFF

Various LEDs should come on/off when toggled

The current draw of the FLOWER can be monitored using the #MONITOR command from this portal

Once powered, the FLOWER can be setup simply by running ~/flowerpy/setup_board.py.
This configures the on-board PLLs, ADCs, and does some minimal processing of a test-pulse to align the ADC data streams. There is an indication of a successful setup, and then the board can be use to acquire data and build triggers


