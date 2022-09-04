The first time I flew the electronics package, I forgot to arm the parachute controller... the landing was... **VERY** hard. 100% FAIL.

The second time I flew the electronics package, we got a superb launch, and then a failed parachute deploy... 50% FAIL.

The third time's the charm, right? well, yep not that far off. 2 Perfect landings with immediate reuse, then a parachute shroud line tangle caused a hard, but survivable landing. After picking off the broken bits, a 4th Launch was had. Everything went ok, but one of the shroud lines came away from the parachute as it deployed causing a nearly 6g wobble and a 4g landing. I'm calling that a (75+(2/3rds of 25))% SUCCESS.

:smiley:

Before we look at some data, let's look at the launcher and rocket, pre and post-flight.

The morning started before dawn with the setup of the launcher, but you have to take a moment sometimes.

![2022-08-16 05 40 43](https://user-images.githubusercontent.com/6493525/188312734-38fc5d0f-ada1-4c17-9809-f353b952ca92.jpg)

Once the launcher was ready, we test the setup and the parachute deployment on the launcher.

![2022-08-29 05 59 17](https://user-images.githubusercontent.com/6493525/188312757-7ecc6e0c-3190-4431-b940-3355455212bc.jpg)

And a bit closer:

![2022-08-29 05 59 23](https://user-images.githubusercontent.com/6493525/188312766-00ffe4e7-191e-4d94-b8a0-511eaf3484a3.jpg)

And a nice landing:

![2022-08-29 06 43 37](https://user-images.githubusercontent.com/6493525/188312784-71f549cc-b7e8-4dac-b5b7-724f674df671.jpg)

Right, the data. I'll share the last flight, which has the prettiest map:

![image](https://user-images.githubusercontent.com/6493525/188312852-12bc43de-7745-4f30-a2a4-254bce9940c7.png)

Ok, so brace yourself. The altitude maps will be a bit weird... Ready? ok then.

![image](https://user-images.githubusercontent.com/6493525/188312893-a2daa029-c9b4-44ee-b185-2cf13495a828.png)

So that needs some explaining. First of all, let's look at the easy-to-discuss bits. Look at the light green line, which is the accelerometer. You can see the spikes for launch, parachute deployment and craft landing. The red dot is the point the software on the rocket decided a launch had occurred. The orange dot is when the software deployed the parachute, and the detected landing point is 5 seconds after the actual launch... well, you have to be sure.

The next easiest thing to discuss is the Barometric altitude. The weird bit is at launch. It seems that there is a significant pressure increase at the point of launch. Ok, so the pressure on the nose cone could be high, but the payload bad is not even vaguely air-tight. It seems to equalise though, and I'm pretty happy the top bit is accurate-ish.

Elephant in the room time. The GPS altitude. As previously mentioned, GPS units are very inaccurate in the altitude direction. The delay could be due to smoothing in the software, but then it goes significantly negative. There is a 4g operational limit in the spec sheet, but... well, I just don't know. It recovers well enough to detect the apogee and then deploys the parachute 2 metres under that.

On to the speed map. I was hoping for something that was similar to the barometric altitude track, in that there was a smooth line for the most part.

![image](https://user-images.githubusercontent.com/6493525/188313453-44c177bd-db25-4a37-9d0a-4e1521b639f9.png)

The dodgy GPS altitude was used for the light green track, but then recalculating the linear speeds based on the better-ish barometric-based altitude doesn't get much better until everything settles down for the return journey.

Well, there you have it. Much more testing will be required. More sensor testing, and more parachute types. This is what we want to avoid:

![image](https://user-images.githubusercontent.com/6493525/188313610-dcde6560-8c18-4665-b5d8-2b1b1ce2d6bc.png)


