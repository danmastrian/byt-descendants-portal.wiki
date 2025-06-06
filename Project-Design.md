# Goals

- 30-60+ frames/sec
- DMX latency < 50 msec
- As ridiculously bright as possible

# LEDs + Power Budget

This was designed for 16 x 1 meter strips of [144 LEDs/meter strips of WS2812 LEDs](https://www.amazon.com/dp/B079ZRLMQR), so 2304 RGBW LEDs in total. Each pixel draws ~20 mA with a peak of 80 mA. Overall power draw at 5V should be 48-184A (230-920W), so this plan assumes that all pixels' RGBW channels will not be maxed out simultaneously.

Once I finalized the dimensions of the ring structure, I reduced this to 12 LED strips (1728 LEDs) because the actual structure would not be a complete circle, but rather an arc with a gap several feet wide at the bottom to allow space to walk through without any LEDs to trip over. So then a total arc length of 6 meters gave the overall height/diameter that I wanted, and determined the number of strips I could use.

# Control System

The code in this repo was written for the [Adafruit Feather M4 Express (SAMD51)](https://www.adafruit.com/product/3857) board.

Keypad input is handled by an [Adafruit TCA8418](https://www.adafruit.com/product/4918), to reduce the number of GPIO pins used on the M4,
because specific pins are needed for the 8 LED data outputs.

NeoPixel data output is managed by an [Adafruit NeoPXL8 Friend](https://www.adafruit.com/product/3975), which drives up to 8 LED strips concurrently (this project uses only 6) and uses DMA to avoid blocking the M4's CPU. DMA aside, partitioning and parallelizing the NeoPixel data stream is the only way to achieve an acceptable frame rate with a large number of LEDs, since the NeoPixel data protocol requires specific delays to encode and transmit each bit.

# DMX512 Interface

The DMX interface uses a [SparkFun ESP32 Thing Plus DMX to LED Shield](https://www.sparkfun.com/sparkfun-esp32-thing-plus-dmx-to-led-shield.html),
which provides RS485 decoding as well as the electrical isolation that the DMX standard recommends.

Unfortunately, this shield's library did not want
to compile for the Feather M4, so I added an [Adafruit ESP32](https://www.adafruit.com/product/3405) to the project, which connects to the
DMX shield and then forwards the DMX data to the Feather M4 via a secondary [i<sup>2</sup>c](https://en.wikipedia.org/wiki/I%C2%B2C) bus.
See https://github.com/danmastrian/byt-descendants-portal-dmx-peripheral for the code for the auxiliary MCU.

This part of the project ended up giving me the most trouble.

I did not use the M4's main i<sup>2</sup>c bus because I had problems getting the M4 to work as both a controller (of the OLED and GPIO/keypad extender)
and peripheral (DMX data receiver from the ESP board) when using the default i<sup>2</sup>c bus/pins.

I had to add external pullup resistors to this bus, and I was never quite sure if they were appropriately sized. I initially used 4.7Kohm resistors, but then thought they might have been causing slow rise times on the clock/data signals when I was getting a high error rate on the i<sup>2</sup>c packet transmission. I experimented with smaller resistance values, but found clear problems in that direction: current leakage between clock/data causing voltage plateaus in the 1.5V range.

The pullup resistance was probably a red herring. My current theory is that the errors were mainly caused by various libraries on the M4 masking interrupts for too long, causing the M4 to respond too slowly to i<sup>2</sup>c transmissions from the ESP32. When I disabled everything else in the M4 code other than the i<sup>2</sup>c receiving bits, the communication was rock-solid. So now I am experimenting with USART (seems to have similar problems despite hardware receive buffering) and SPI. I also plan to try inverting the control and having the M4 request data from the ESP32, so that at least it can control the timing of when it is communicating vs when it is doing other work like sending LED data, updating the OLED display, or polling the keypad module.

Fortunately, the DMX protocol is eventually-consistent. So despite these problems, the worst case was that the DMX update latency increased&mdash;it took longer to get a complete copy of the latest DMX universe data, but it always did eventually arrive (e.g. within 250 msec). But I would still like to solve this problem so that the system can respond much faster.

# Power Supply

- [PSU: MeanWell 5V 100A](https://www.mouser.com/ProductDetail/MEAN-WELL/SE-600-5?qs=%252B6mEGs9UJHz4R8iFicJasg%3D%3D&countryCode=US&currencyCode=USD)
- [Bus Bars](https://www.amazon.com/dp/B07KVW7F5X)
- [VA Meter (contactless)](https://www.amazon.com/dp/B0BFJ5NV5L)
  - This lets me verify voltage and current draw without needing to shunt 100A through the meter.
- [Circuit Breakers](https://www.amazon.com/dp/B07R56857Q)
  - Originally, I was planning to interconnect the 5VDC lines among all strips. But I was worried that this could result in the entire system trying to draw power from a single power line, e.g. if the other 5 cables were disconnected. So I added a 15A circuit breaker on each of the 6 5VDC supply lines. Fortunately, these never tripped, but I think it was a good idea to add them.
- [Diode](https://www.amazon.com/dp/B0C1V6Y8ND)
  - This prevents the MCUs from trying to back-power the LED strips when the main PSU is off and the MCUs are being powered via USB. I learned this the hard way.
- [AC Power](https://www.amazon.com/dp/B0DP9H478B)
  - This panel-mount connector allowed me to use a standard NEMA cable (detachable, so the box had no permanently-dangling cables), and it also provided a rugged main power switch. Much better than hard-wiring an AC power cable through a cable gland.

# Physical Structure

The main structure of the portal is composed of two layers of 1/4" thick by 2" wide by ~7 feet long [HDPE](https://en.wikipedia.org/wiki/High-density_polyethylene) black plastic, custom-cut by [TAP Plastics](https://www.tapplastics.com/about/locations/detail/bellevue_wa). The 6 strips are bolted together in pairs, forming 3 two-layer sections of 2 meters each, and the sections are bolted together with about 6 cm of overlap on the outer layer. At the bottom, the strips are secured with bolts to 2" hinges mounted on 2" x 6" boards to allow for a flexible angle.

My hope was that this plastic would be able to be bent without heat while still providing enough tension to naturally form a circle. This mostly worked, although the HDPE seemed to have a memory, and over time it lost its tendency to want to spring back. As a result, we had to redo the vertical tie lines that held it up, increasing the spacing of the eye bolts that anchored the tie lines to the ceiling grid. It didn't end up forming a perfect circle like I hoped, 

I was told that HDPE does not play nicely with any adhesives, so I connected the strips with #10 bolts and nylon lock nuts. Outer layer seams were reinforced with [steel mending plates](https://www.homedepot.com/p/Everbilt-4-Pack-2-in-Black-Mending-Plate-33766/327600351) to avoid the strips bowing outwards.

The LED strips came with 3M double-sided adhesive tape which adhered pretty well. But it was clear that the adhesion failed over time, especially as the strips were moved and bent. So to reliably secure the LED strips to the HDPE strips, I wrapped the entire ring with a [clear stretchy monofilament](https://www.michaels.com/product/stretch-magic-1mm-clear-bead-jewelry-cord-100m-10712654), which worked very well.

# Cabling and Connectors

The strips were wired as 6 independent 2-meter strips, so each had its own 5V, GND, and DATA lines.

At the control box, I used locking aviation-style multi-pin connectors (https://www.amazon.com/dp/B0BMT6PXGP and https://www.amazon.com/dp/B0BMTRRHD8) for durability. For some reason, I initially decided to separate the power connectors (3 x 4-pin) from the data connector (1 x 6-pin), probably because I knew I was going to use heavier-gauge wire for the power lines. In hindsight, this decision really complicated the cabling, because while power/data was separated at the box side, it still had to be matched up at the strip side. This meant that the wires crossed and I ended up having to treat the whole thing as a single big wiring harness, rather than just having 6 separate cables, each with its own power + data. Next time, I would strongly consider just using 6 x 3-pin connectors.

At the strip side, the cables were terminated with 3-pin JST connectors to match what the strips were shipped with. I added a [10,000uF electrolytic capacitor](https://www.amazon.com/dp/B0DHDFH5K1) between 5V and GND at the end of each cable. To be honest, I'm pretty clueless about when/where to add capacitors and how to properly select them, and I would welcome advice on how to understand this better. Adafruit's NeoPixel uberguide recommends a smaller capacitor, but I have found that larger LED counts seem to glitch unless I scale up the capacitance proportionally. But I don't really know if I'm doing the right thing here.

# Time Accuracy

Standard Arduino time functions such as `millis()` and `micros()` appear to be unreliable when code can mask interrupts. This complicated measurement of things like rendering rate (frames-per-second) and time spent with interrupts disabled (e.g. to debug communications glitches).

I am currently investigating how to read counters from oscillators on the SAMD51 hardware which are not affected by interrupt masking, allowing for more reliable time measurements.

# Error Recovery

## Watchdog Timer and Fault Handlers

These sketches occasionally froze, and I was not prepared to debug where and why they halted. However, the SAMD51 processor has a Watchdog Timer feature, where you can specify that the code must reset the timer within X seconds or else the WDT will reset the MCU.

This seemed like a practical solution to this problem, which did not require me to debug the root cause (i2c bus lockup? hard fault?). I also added fault handlers so that the M4 chip would reset if a hard fault or other unrecoverable issue occurred. I am still working on figuring out how to identify the root cause of this sort of issue.

## JTAG/SWD




