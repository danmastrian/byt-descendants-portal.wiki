## Goals

- 30-60+ frames/sec
- DMX latency < 50 msec
- As ridiculously bright as possible

## LEDs + Power Budget

This was designed for 16 x 1 meter strips of [144 LEDs/meter strips of WS2812 LEDs](https://www.amazon.com/dp/B079ZRLMQR), so 2304 RGBW LEDs in total. Each pixel draws ~20 mA with a peak of 80 mA. Overall power draw at 5V should be 48-184A (230-920W), so this plan assumes that all pixels' RGBW channels will not be maxed out simultaneously.

## Control System

The code in this repo was written for the [Adafruit Feather M4 Express (SAMD51)](https://www.adafruit.com/product/3857) board.

Keypad input is handled by an [Adafruit TCA8418](https://www.adafruit.com/product/4918), to reduce the number of GPIO pins used on the M4,
because specific pins are needed for the 8 LED data outputs.

NeoPixel data output is managed by an [Adafruit NeoPXL8 Friend](https://www.adafruit.com/product/3975), which drives 8 LED strips concurrently
and uses DMA to avoid blocking the M4's CPU.

## DMX512 Interface

The DMX interface uses a [SparkFun ESP32 Thing Plus DMX to LED Shield](https://www.sparkfun.com/sparkfun-esp32-thing-plus-dmx-to-led-shield.html),
which provides RS485 decoding as well as the electrical isolation that the DMX standard recommends.

Unfortunately, this shield's library did not want
to compile for the Feather M4, so I added an [Adafruit ESP32](https://www.adafruit.com/product/3405) to the project, which connects to the
DMX shield and then forwards the DMX data to the Feather M4 via a secondary [i<sup>2</sup>c](https://en.wikipedia.org/wiki/I%C2%B2C) bus.
See https://github.com/danmastrian/byt-descendants-portal-dmx-peripheral for the code for the auxiliary MCU.

I did not use the main i<sup>2</sup>c bus because I had problems getting the M4 to work as both a controller (of the OLED and GPIO/keypad extender)
and peripheral (DMX data receiver from the ESP board) when using the default i<sup>2</sup>c bus/pins.

I had to add external pullup resistors to this bus, and initially I used 4.7Kohm resistors.
I saw a high rate of i<sup>2</sup>c packet truncation, and after some research I decided to try smaller resistors.
As I reduced the resistance, the rate of packet loss dropped. (TBD: 680ohm?)

## Power Supply

- [PSU: MeanWell 5V 100A](https://www.mouser.com/ProductDetail/MEAN-WELL/SE-600-5?qs=%252B6mEGs9UJHz4R8iFicJasg%3D%3D&countryCode=US&currencyCode=USD)
- [Bus Bars](https://www.amazon.com/dp/B07KVW7F5X)
- [VA Meter (contactless)](https://www.amazon.com/dp/B0BFJ5NV5L)
  - This lets me verify voltage and current draw without needing to shunt 100A through the meter.
- [Diode](https://www.amazon.com/dp/B0C1V6Y8ND)
  - This prevents the MCUs from trying to back-power the LED strips when the main PSU is off and the MCUs are being powered via USB.

## Physical Structure

The main structure of the portal is composed of two layers of 1/4" thick by 2" wide by 7 feet long [HDPE](https://en.wikipedia.org/wiki/High-density_polyethylene) black plastic, cut by our friends at [TAP Plastics](https://www.tapplastics.com/about/locations/detail/bellevue_wa). The 6 strips are bolted together in pairs, forming 3 two-layer sections, and the sections are bolted together with about 6 cm of overlap on the outer layer. At the bottom, the strips are secured with bolts to 2" hinges mounted on 2" x 6" boards to allow for a flexible angle.

My hope was that this plastic would be able to be bent without heat while still providing enough tension to naturally form a circle. This mostly worked, although the HDPE seemed to have a memory, and over time it lost its tendency to want to spring back. As a result, we had to redo the vertical tie lines that held it up, increasing the spacing of the eye bolts that anchored the tie lines to the ceiling grid.

Because HDPE is inert, I could not rely on adhesives. The HDPE strips were connected with #10 bolts and nylon lock nuts. Outer layer seams were reinforced by [steel mending plates](https://www.homedepot.com/p/Everbilt-4-Pack-2-in-Black-Mending-Plate-33766/327600351) to avoid the strips bowing outwards.

The LED strips came with 3M double-sided adhesive tape which adhered pretty well. But it was clear that the adhesion failed over time, especially as the strips were moved and bent. So to reliably secure the LED strips to the HDPE strips, I wrapped the entire ring with a [clear stretchy monofilament](https://www.michaels.com/product/stretch-magic-1mm-clear-bead-jewelry-cord-100m-10712654), which worked very well.

