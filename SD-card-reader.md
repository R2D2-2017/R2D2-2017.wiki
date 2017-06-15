* SD Card Reader
[[https://www.tinytronics.nl/shop/nl/diversen/opslag/microsd-kaart-adapter-module-3.3v-5v-met-level-shifter?search=sd]]

Connect the pins on the sd card reader on the identically named pins
on the Arduino Due's SPI header.

The pinout of the SPI header on the Due is as follows:

[[img/ICSPHeader.jpg]]

Connect the reader's Chip Select pin to pin d7 on the Arduino.

Note that pin d10 cannot be used in this module as a side effect of
the current SPI implementation.

Current circuit setup:
[[http://imgur.com/a/mNQuX]]
