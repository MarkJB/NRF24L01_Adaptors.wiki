How to assemble the Raspberry Pi 2/3/Zero NRF24L01+ adaptor

[[images/IMG_20160909_124324572.jpg]]


[[images/IMG_20160909_124403407.jpg]]
Fit the 2 x 20 way socket to the underside of the board (the side without writing on)...

[[images/IMG_20160909_124524530.jpg]]
Solder two pins (opposite corners). Ensure the socket is flush to the board. If it isn't heat one pin at a time while pushing on the socket...

[[images/IMG_20160909_124814960.jpg]]
When its flush to the board, solder the rest of the pins...

[[images/IMG_20160909_124814960.jpg]]
Fit the 2 x 4 way socket on the top of the board (the side with writing on)...

[[images/IMG_20160909_124932170.jpg]]
Flip the board over while holding the socket in place and solder two pins (opposite corners). Ensure the socket is flush to the board. If it isn't heat one pin at a time while pushing on the socket...

[[images/IMG_20160909_125021096.jpg]]
When its flush to the board, solder the rest of the pins...

[[images/IMG_20160909_125101503.jpg]]
Turn the board over and fit the 100uF capacitor with the white stripe facing the same direction as the solid white mark on the board...

[[images/IMG_20160909_125158029.jpg]]
With the capacitor flush to the board, solder the two legs...

[[images/IMG_20160909_125220155.jpg]]
Cut the capacitor legs flush...

[[images/IMG_20160909_125239997.jpg]]
Thats it for assembly...

[[images/IMG_20160909_125614419.jpg]]

[[images/IMG_20160909_130734640.jpg]]
Fit your NRF24L01+ radio module like this...

[[images/IMG_20160909_125702043.jpg]]
And fit the whole board to your Raspberry Pi

[[images/IMG_20160909_125708276.jpg]]

Refer to https://tmrh20.github.io/RF24/ for code samples and the RF24 library. On this board, CE = GPIO8 CSN = GPIO25.