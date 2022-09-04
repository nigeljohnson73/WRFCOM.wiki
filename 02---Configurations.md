Weight and Center of Gravity (CoG) were not impacted as much as I had initially thought. I was still able to send a full electronics package over 100m and have it land sensitively enough to reuse immediately.

The lightest configuration I came up with was the SAM GPS unit, the micro servo and no other sensors. This came in at 57mm high and 92g.

Using a universal GPS config, full inertial and environmental measuring, a Real Time Clock and regular servo control, the unit measured in at 82mm and 128g.

![image](https://user-images.githubusercontent.com/6493525/188311759-50523cb3-bc2a-4d98-aca0-d40f8176396a.png)

This leads to the big question:

## Do you need all the sensors?
Well, if you want them, use them. Do they add any real value? This is a bigger question since the GPS will cope with all of the control I have needed so far. 

With the barometric sensor for altitude, you could get a more robust altitude measurement as the GPS altitude gives up during launch and needs to recover enough to deploy an apogee deployed parachute. 

With the accelerometer, you can better detect the launch, parachute deployment and landing points so that might be valuable, especially if you accidentally forget to arm the launch system.

The Real Time Clock is pointless if you're using the GPS.

So, the answer is a little more complex, but if you're just shooting rockets and want to track it, then no, sensors are not that useful. Using them though adds no negative flight characteristics. Well, possibly more over-stability. We will discuss that later anyway. 

In testing, the Center of gravity for a fully-loaded config is just about at the point where the parachute attaches. This means it will return to earth reasonably flat and this will mean a softer landing. With a no-sensor configuration, the unit lands tail-first, and fins do take longer to print.

Both configurations will carry an egg, but the no-sensor option has more space for padding... but do you need it for the softer landing.