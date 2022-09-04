Let's have a wander through the hardware I've tested in this project.

## The controller
The primary controller for this project is the [Adafruit ESP32 S3 Feather 8MB with no PSRAM][S3-8MB-NOPS]. During my playing with this board, I could not get the SPIFFS to work at all. This was the same for all of the Feather boards I tried like the [S3 Feather 4MB with 2MB PSRAM][S3-4MB-2MB] and the [S2 Feather 4MB with 2MB PSRAM][S2-4MB-2MB]. This means I had to get creative with the web server components as I could not use static data for images, for example. This could just be down to my Arduino IDE. I also had issues getting the Servo to work if I compiled the project on my Windows laptop.

The great thing about the Feather-based boards is that they have a QWIIC port onboard for connecting devices over the I2C channels really easily. They also have a 3.7v LiPO battery socket and a BMS chip onboard so you can monitor battery status and charge it when powered through the USB port. The amperage of this battery is not particularly important but the dimensions are since this all fits in a 3D printed frame... well, we can make more I guess. The [1,200 mAh battery][BATTERY-1200AH] I used in testing lasts a good couple of hours at mostly idle and I also got 4 launches in an hour with ease, having significant voltage to spare. This means there is probably no problem with competition runtime.

In terms of other specs, The S3 boards are dual-core with a 240MHz CPU. For a microcontroller, that's pretty nice. A downside to the S3's is that they only support BLE (Bluetooth Low Energy) and do not have a full Bluetooth stack, but this was ok in basic testing and I need to experiment more with 2-way control and variable setting like the web interface has. The WiFi is stable and reliable throughout.

The Feather S2 boards do not have Bluetooth at all and are only single-core, but they work well in this project since you don't need the processing grunt and a web interface works well. The usefulness of PSRAM in this application is also questionable, so the board choice really comes down to whether you want the 4MB version or the 8MB version on the S3, or the use of the BLE remote to differentiate the S2 or S3 boards. Most probably though, the choice would be down to availability as the cost difference at the time I bought these was negligible.

You will need to use the '`Huge App`' partition scheme which means you need at least a 4MB board as a minimum.

[S3-8MB-NOPS]: https://thepihut.com/products/adafruit-esp32-s3-feather-with-stemma-qt-qwiic-8mb-flash-no-psram
[S3-4MB-2MB]: https://thepihut.com/products/adafruit-esp32-s3-feather-with-4mb-flash-2mb-psram-stemma-qt-qwiic
[S2-4MB-2MB]: https://thepihut.com/products/adafruit-esp32-s2-feather-2-mb-psram-and-stemma-qt-qwiic
[BATTERY-1200AH]: https://shop.pimoroni.com/products/lipo-battery-pack?variant=20429082183

## Data logging
The primary purpose of this project is to record all the flight data possible. One option would be to store the data in memory somewhere and work out how to get it off assuming a 'soft' landing, but this idea was quickly replaced by the use of an SD card because 'hard' landings seemed more likely. Managing all of the file processing seemed like quite the overhead so the [Qwiic OpenLog][OPENLOG-QWIIC] was chosen to offload all that work. I briefly looked at the [OpenLog Artimis][OPENLOG-ARTIMIS] as it connects to a bunch of sensors out of the box, but I discounted this based on price and the fact it didn't handle all of the sensors I wanted to use so would be more work later and a featured implementation. I wanted to track some things so I can deploy a parachute later and I wasn't sure which as I started.

The good thing about this unit is that it is used like a standard stream in the code, like '`Serial`' for example, so you can just write to it in the same way, and it will handle all of the file management for you.

[OPENLOG-QWIIC]: https://coolcomponents.co.uk/products/qwiic-openlog
[OPENLOG-ARTIMIS]: https://thepihut.com/products/sparkfun-openlog-artemis

## Location
The original heart of this project was a GPS device. I was thinking of using a barometric sensor for triggering the parachute but thought it would be nice to go the full latitude and longitude as well, I should then be able to draw pretty pictures on a map later. We will get into this more later but GPS devices are notoriously inaccurate in altitude. I blame physics, but it's the reason you struggle to get 3D images in Google Earth rendered from GPS data. A 2-metre accuracy on the ground isn't that bad, but for altitude, it can be quite the problem.

Two devices have been tested with this project. Both of them are based on the M8Q chipset, and these were the [ZOE-M8Q][GPS-ZOE] and the [SAM-M8Q][GPS-SAM]. The SAM version is quite a capable device. It boasts a refresh rate of 18Hz and supports most GPS networks (just not the Chinese GPS system). It is a large board though, and the Antenna is already fixed on the board. The ZOE version does everything the SAM one does, with the addition of the Chinese GPS system but no better performance. You also need an external u.Fl antenna. I started with the [Small u.Fl antenna][GPS-UFL-SMALL], but the performance was only 'OK'. After upgrading to the [large u.Fl antenna][GPS-UFL-LARGE] it was as good as the SAM module. If you're not in China, is the upgrade for the price worth it? Not particularly in my opinion.

[GPS-ZOE]: https://coolcomponents.co.uk/products/gps-breakout-zoe-m8q-qwiic-gps-15193?_pos=4&_sid=be51299a5&_ss=r
[GPS-UFL-SMALL]: https://thepihut.com/products/passive-gps-antenna-ufl-9mm-x-9mm-2dbi-gain
[GPS-UFL-LARGE]: https://thepihut.com/products/passive-gps-antenna-ufl-15mm-x-15mm-1-dbi-gain?variant=27739956369
[GPS-SAM]: https://coolcomponents.co.uk/products/gps-breakout-chip-antenna-sam-m8q-qwiic-gps-15210

## Along for the ride
All of the bits mentioned so far are good enough to draw pretty pictures and manage a parachute (which we will come onto later). It might also be nice to track temperature, barometric pressure, g-forces, rotations, directions, maybe have a real-time clock for logging?

### Environment Monitoring Unit (EMU)
Initially, temperature seemed like a really good idea but in retrospect, it was pointless. This was because the heat generated by all of the other stuff around the sensors meant accuracy was way out. This leaves pressure, but if the pressure unit reports altitude, this will be very wrong anyway. I found all this out using the [QWIIC BMP390][BMP390] as it was a high-precision device. Looking around, I also found the [QWIIC DSP310][DPS310]. It was also labelled as a high-precision device but is cheaper. In testing it works just as well although I couldn't compare them against each other - there are a few websites out there that do this. Both devices have options, like oversampling, that can improve the output. There is a tradeoff here though, in that if you set the maximum oversampling you get a much nice curve on a graph and a lot less noise. Sounds great, but you do lose some accuracy in terms of peaks and such. More experimentation is required to see if ramping up the sample rate will make this work better.

[BMP390]: https://shop.pimoroni.com/products/adafruit-bmp390-precision-barometric-pressure-and-altimeter-stemma-qt-qwiic?variant=32302189346899
[DPS310]: https://thepihut.com/products/adafruit-dps310-precision-barometric-pressure-altitude-sensor

### Inertial Monitoring Unit (IMU)
Accelerations, G-forces, magnetometers, gyros... all sound fun. Testing started with the [LSM6DSO32 6DOF 32G sensor][LSM6DSO32]. I read somewhere that accelerations can exceed 30G at launch so I thought it was possible to capture this. Silly me. Sensors are pretty much point-in-time devices - meaning that they will tell you how things are at the point you ask for them. Even if you use oversampling to smooth the data, you will still only see things in the very recent past and any huge spikes will be smoothed. To see the really high accelerations you would need to ask it at the exact moment it happens and since the super high peak only happens for a few milliseconds, the chances are low that you'd see it. This sensor performed well, I guess, I don't really know how to use the data all that much.

Since I couldn't see anything above 6G in testing, I went for a more standard device, but with 9DOF... magnetometers. I upgrade to the LSM6DSOX + LIS3MDL QWIIC sensor pack][LSM6DSOX-LIS3MDL], and yep, it captures the magnetic force of the planet as well.

Both of these accelerometers seem to be saying the Earth's gravitational force is about 1.02g. This could be my crappy understanding of 3D vector magnitude calculation, rounding errors, inaccurate sensors, or... well... other stuff.

[LSM6DSO32]: https://thepihut.com/products/adafruit-lsm6dso32-6-dof-accelerometer-and-gyroscope
[LSM6DSOX-LIS3MDL]: https://thepihut.com/products/adafruit-lsm6dsox-lis3mdl-precision-9-dof-imu?variant=31618642182206

### Real-time clock
The GPS unit comes with one onboard, but it only last 4 hours after being powered off. Why would you want one anyway? Well I thought it would be good for log file management and tracking launch information. But, you won't be using the thing without an active GPS... true... I tested one anyway. I used the [QWIIC PCf8523 RTC module][PCf8523]. Yep, it worked.

[PCf8523]: https://thepihut.com/products/adafruit-pcf8523-real-time-clock-breakout-board-stemma-qt-qwiic

## Parachute deployment
Having seen how hard these rockets land, I wanted a parachute deployment mechanism. I thought about a few styles from simple apogee styles that just used the air pressure at launch to keep the node cone on and then would open once this pressure dissipated, all the way up to clever flaps, pods and separating payload bays. I settled for a radial deployment system as this balanced the various factors of space, control, simplicity, compactness, and overall reliability. I started with a [standard 9g servo][SERVO-BIG] which was reliable and powerful. I also made an option using a [2g micro servo][SERVO-TINY] it was also reliable but has very little power in case something gets snagged.

Both of these servos require your power voltage from the microcontroller to be stepped up to 5V. I did that with an [automatic step-up converter][SERVO-BUCK] in line with the power. I did look at some servos that are supposed to work at 3.7-4.2V but none really worked.

[SERVO-BIG]: https://thepihut.com/products/servo-motor-sg92r-micro
[SERVO-TINY]: https://www.amazon.co.uk/dp/B09NY5C4N8
[SERVO-BUCK]: https://thepihut.com/products/dc-dc-automatic-step-up-down-power-module-3-15v-to-5v-600ma?variant=39824836886723