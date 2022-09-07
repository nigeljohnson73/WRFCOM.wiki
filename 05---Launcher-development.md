At this point, I don't have an option to share plans with you, because one option is a bit rubbish, and the other is expensive if you don't have the bits already.

On this page we will look at the following points:

* Version 1 launcher - the waste pipe edition
* Version 2 launcher - the extruded aluminium edition
* Version 3 - what next
* Launcher modules
* * The Gardena hose mount
* * The full-bore mount
* * module summary

## Version 1 launcher
Initially, I had a 40mm waste-pipe-based launcher that could handle a modular launch pod. As a proof of concept it did really well but it was a bit of a faf with no accurate way to set the launch angle. It also suffered from not supporting a rocket as it left the launcher, so the rocket would have a mind of its own even if you could set the angle precisely. Gravity is not your friend with lower angles either. Finally for the negatives, it was quite a pain to assemble and the legs were restrictive in their flapping meaning stowing it was a bit of a faf as well. On the plus side, it is easy to carry.

![Launcher V1](https://user-images.githubusercontent.com/6493525/188314388-4556ebe0-aae7-4ef3-8133-6d5273e17517.jpg)

## Version 2
Other than reusing the launch pods that fit inside the water pipe, for version 2, I kind of went the complete other direction. I already had a few extruded aluminium rails for a 3D printer housing I have built, but I didn't want to cut the extrusions because I am crap at that. That meant I had to go with what I had. That meant my launch rail was 2m long.

![image](https://user-images.githubusercontent.com/6493525/188807020-a78c4033-e3ad-4242-bf72-e92f9cd59ca9.png)

For size reference, that is not a small fish tank in the background, although that is a small dog on the sofa.

I eventually settled on the 3 smallest pieces I had for the feet and brace but kept the 2m launch rod. The problem though is that the 2020 extrusion is light but very flexible. This meant I had to work out a way to stiffen the frame. I did it with some tension cabling.

![image](https://user-images.githubusercontent.com/6493525/188807824-8d4c7ed5-3dbf-4d62-9180-f680946579a7.png)

It's not perfect, but with the feet nailed to the ground with tent pegs, the launch rail is sturdy enough for launching these rockets.

I did look at launch pins glued to the rocket to have it travel up the rail. I worried about the sanding on the pressure bottle, and the heat from epoxy, so I didn't do a great job and they flew off at the first opportunity. They turned out to not be needed though so the additional prep of the pressure bottle was ditched - meaning simpler operation, and any bottle could be used.

![image](https://user-images.githubusercontent.com/6493525/188831105-c8945061-5288-4ebb-9d74-73b4cce1cf2d.png)

There are 2 wins for this design, the first is that the launch angle is easily controllable with a little bit of trigonometry and right-angle triangles. Move the foot brace further along and you have a lower launch angle. The second win is that a partial disassembly means 4 bolts get loosened and you have 2 bits to carry.

The big downside is that this version is cumbersome. I 3D printed a handle to hold it all together for carrying but it is 2m long, and the wide leg is 1m across.

## Version 3 - the future
So what have I learned? Well, ideally I would want an upgrade on the Version 2 launcher, but a much cheaper price point for the materials. I would probably want to use 3030 extrusions or even 2040, but this will be expensive, and heavy.

With the bigger extrusions, I can get away with no strapping which would make for a quick assembly but I would have to reduce the size a lot to make cost limits and have it still light enough to transport. A compromise could easily be done with the feet and brace, but how long is needed for the launch rail. You need enough rail to allow for the rocket to get to a speed where air over the fins is effective. Could this be a meter? If everything is half the length of the 2020 solution, for 2040 extrusion it would be the same cost - i.e. not cheap.

Is there an alternative? Well, piping of some sort is a good idea, but then you need some way to support the rocket on the rail while at the same time not interfering with the fins as they pass, and, having a smooth single surface. You also need to consider rigidity, and plastic pipe is flexible at 1m, and copper pipe is expensive at 1m.

In summary, then, lots to think about.

## Launcher modules
In investigating the ways to pressurise the rocket for launch, there are 2 competing alternatives, a restricted nozzle launcher and an open-bore style. I wanted this to fit within the constraints of the launch tube I had at the time which was the 40mm waste tube. A lot of systems are made from pressure pipes, but they seem to want you to pressurise the whole thing. This can be a lot of air. Does any of this help with launch? possibly. Is it more effort to fill? Definitely. So a small air reservoir was for me, at least to start with.

I also wanted to look at the ease of loading and not losing all the water while you try and fit everything. To me, this means the launching pressure box needs to be separate from the launcher rail.

### Restricted nozzles - the Gardena system
These restricted nozzle types are generally Hose-Lok or Gardena style hose systems that are designed to hold pressure and have a quick release mechanism. I had great hopes for this style. But a restricted nozzle can be a problem for the lower pressure we work at. A restricted nozzle is good for releasing the pressure slower meaning it 'burns' longer. If your rocket is light, then this is great as there is little shock in the system and speeds are tolerable for even the weakest of components. The heavier your rocket though, the more pressure is needed to overcome gravity and inefficiencies overwhelm the system quickly.

Another thing I found in testing is that water gets into the pressure feed pipe, and can get back to your pump.

![image](https://user-images.githubusercontent.com/6493525/188829444-e25f33b0-5a27-4042-8852-eff174c28305.png)

### Full-bore - the hackers option
Generally, full bore systems are kinda "press-fit and a couple of zip-tie" affairs. While I am not aiming for NASA level, this was tricky to make work well. The other option is a pin release, which was easier to fit the constraints I had. both options suffer from one key problem - not all 2l bottles are created equally. The distance from the opening to the lip that locks the bottle in place is different from different manufacturers. 

All of this means I had to make a launch control block that took into account a replaceable sheath to allow for the height of the bottle (or only ever use the same bottles) and had to somehow control pressure loss with a good o-ring system.

![image](https://user-images.githubusercontent.com/6493525/188829117-229ceade-71e3-4230-8b55-f141647b39a3.png)

### Launcher control summary
Overall the full-bore options launch system works better for the rockets I am making since they are heavier with all the electronics onboard. That said I have not tested the Gardena system with the larger payloads. Less overall pressure is needed but speeds and accelerations are a lot closer to the failure envelope.

I really wanted to use the Gardena system though as it holds pressure better and the screw nozzle onto the bottle has less of a problem with different bottle manufacturers, but it felt like too much of a stretch to get working reliably at this time. Maybe I'll do more ballistic testing and see how it holds up to the weighted electronics payload.

![image](https://user-images.githubusercontent.com/6493525/188828761-ee222727-9ec1-4d42-b148-204e6b6f38bc.png)
