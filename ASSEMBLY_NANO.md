How to assemble the Arduino Nano NRF24L01+ adaptor

[[images/IMG_20160909_122642358.jpg]]

First fit the 15 or 16 way sockets (if using 16 way sockets, one pin will hang over the edge of the board. You can cut this pin off if you want)

[[images/IMG_20160909_122711029.jpg]]

[[images/IMG_20160909_122729728.jpg]]

And the 2x4 way socket...

[[images/IMG_20160909_122806863.jpg]]

Holding the sockets in place, turn the board over...

[[images/IMG_20160909_122836254.jpg]]

Then solder two pins on each socket. Solder pins at opposite ends as this will allow you to ensure the socket is flush to the board and properly aligned. If it is not, heat one pin at a time while pushing on the socket...

[[images/IMG_20160909_122949939.jpg]]

When you are happy with the placement of the sockets, solder all the other pins...

[[images/IMG_20160909_123218235.jpg]]

Turn the board over and fit the 100uF capacitor with the white stripe facing the same direction as the solid white mark on the board...

[[images/IMG_20160909_123435712.jpg]]

Push the capacitor flush to the board...

[[images/IMG_20160909_123534023.jpg]]

Turn the board over and solder the legs and cut off the excess...

[[images/IMG_20160909_123702911.jpg]]

Thats it for assembly!

[[images/IMG_20160909_123724947.jpg]]

 Now you can plug in your Arduino Nano...

[[images/IMG_20160909_124018563.jpg]]

And your NRF24L01+ radio module.

[[images/IMG_20160909_124033579.jpg]]

Refer to https://tmrh20.github.io/RF24/ for details on setting up the software. The pins used for CE & CSN on this board are 9 & 10 respectivley.