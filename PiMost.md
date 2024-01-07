PiMost

The PiMost has various headers available on the board

<img width="670" alt="Screenshot 2023-11-28 at 21 24 54" src="https://github.com/rhysmorgan134/SocketMost/assets/36861722/2b071b74-95f8-41d1-ba34-5d4ba28df209">

# !DO NOT CONNECT MORE THAN 1 5V SOURCE AT ANY TIME!****

* Green Circle - This enables/disables the timer. With the jumper in place the PiMost won't cut power to the pi, without the jumper in place, 30 seconds after no MOST activity the board will cut power, when running with the shutdown, it is important to have a solid and capable 5v supply otherwise you may get shutdowns as soon as the MOST signal is lost.

* Yellow Circle - Auxillary power, this can support running a touchscreen/fan etc. Max 1A power - DO NOT PUT A JUMPER ON THIS HEADER.

* Red Circle - Canbus 120ohm terminator, with this jumper in place the 120ohm resistor on the canbus is active.

* Blue/Pink Squares - This three pin header selects the mode for the chip. With the jumper in the top posisiton, between middle pin and top pin (blue square), the chip is in enhanced mode. This is optimal for 48khz Most systems (Jaguar/Land Rover/Volvo). With the jumper in the bottom position, between middle and bottom pin (pink square) the chip is in legacy mode, this mode will work on both 44.1khz and 48khz.

* White Square - You can use these unsoldered headers to supply your own 0v to the board

* Red Square - You can use this unsoldered header to supply your own 5v to the board.