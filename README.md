# Cloud-seeding-plane
An RC plane that deposits around 150g of salt into clouds to increase chances of rain. Im linking the sources of my reasearch at the bottom of this README if anyone is interested.



## Reason of this project
I made this mainly because i think that Weather Report (from Jo Jos) has one of the coolest powers, and i thought how useful it could be, not for combat, but to actually help people. I thought that this could be in so many farms, to avoid dry seasons entirely, i believe that humanity is to advanced to keep worrying about food, so im trying to push us in the right direction.



## What this plane can do:

-Collect data of the temperature, atmospheric pressure, height and humidity of the air. This data will be used to see how many trips are needed to give the cloud a chance of rain or literally any type of precipitation.

-Take photos and live videos.

-Deposit a maximum of 150g of salt into a cloud.



## Tools used
For this project I used Onshape for the CAD, Kicad for the PCB, Wowki for the simulation (I used tinkercad for some sub-systems, but I linked everything in Wowki). I also used python for the UI to actually see the data that will be connected (I used customtkinter for this, though this is the only part of the project that is mainly vibe-coded, as I dont really want to waste time on the UI thats only there to show me the data).


## 3d model:

<img width="569" height="308" alt="Screenshot 2026-11-03 131346" src="https://github.com/user-attachments/assets/a1ba5bfa-c555-4b66-a96f-a718fc012b29" />

https://cad.onshape.com/documents/48e34506531f835c4cff8a26/w/4c8b36f0f4d367943fe0274f/e/af00958ca7866456fd633129?renderMode=0&uiState=6b0963fe7f1bef82e0f034d7
This 3d model should be printed with **LW PLA/PLA AERO**

I recommend making the air frame out of styrofoam but still reinforced with carbon fiber sheets and epoxy.

## Electronics:

<img width="257" height="129" alt="Screenshot 2026-10-26 084923" src="https://github.com/user-attachments/assets/ded90b4f-e5f8-45c3-9f6c-6cb8f89bb389" />


<img width="431" height="240" alt="Screenshot 2026-10-26 122610" src="https://github.com/user-attachments/assets/c7d96ba9-f787-4cc7-b8ef-bd2172804518" />


<img width="575" height="334" alt="Screenshot 2026-11-27 113803" src="https://github.com/user-attachments/assets/063da26c-26a5-450f-8900-7d4ab96f805e" />


<img width="660" height="348" alt="Screenshot 2026-11-26 184610" src="https://github.com/user-attachments/assets/01f58539-a571-4147-bb01-bd0438f235c0" />

I recommend making the ground controls with a perf board. 

**10x4.5** propellers will be used for this plane, this is because the plane doesnt need to fly very fast, it just needs to carry have weight really well. And this is why this specific propeller was chosen.

This is by far the hardest and most demanding project I have done. First I had to make sure the plane could fly mathematically. So I was forced to learn the basics of **aerodynamics** inorder to know things that I didnt even image were important for airplane design. Stuff like the surface area of the wing, or how fast the plane has to go. Im truly lucky that I have a friend that is interested in these kind of things, so we kinda supported eachother during the learning (and crashing out) stage. Im glad I have a grasp on most of the formulas, yes Im still not the smartest in my 9th grade classes but atleast Im learning something I'll actually use irl...right?


<img width="465" height="351" alt="Screenshot 2026-10-30 162040" src="https://github.com/user-attachments/assets/1d09a47f-0fff-4768-a480-5c47e853a82e" />


Then came the electronics, I think this was the hardest part of the whole project. I do enjoy connecting pins and wires, but thats as fun as it gets. Because after that, comes the ***firmware***, yea I dont even want to talk about it. The amount of times C++ ragebaited me should be studied. I use A.I for some of the debugging, but I had to do most of it manually because debugging was taking longer than writing the code myself.

The last part, the **CAD**, was fairly easy, it was the most time consuming though, mainly because I had to keep cutting down the weight, otherwise the calculations wouldnt work.

Im glad I chose to do this *ambitious* project, it really help me with the basics of this stuff. Things like PCB design, using Onshape and writing my own code. The one thing I repeated to myself constantly was "lets break stuff in simulation, and break them fast". Thats the lesson I got out of this, oh and that its ok to be dumb for a while, a long while, but someday everything just starts to make a little more sense.


<img width="184" height="325" alt="Screenshot 2026-10-29 195108" src="https://github.com/user-attachments/assets/87cf32a8-f07e-4118-b9d9-2ebabba00f72" />


## Research resources
- [Wing](https://www.youtube.com/watch?v=l9BFltTrZ4A)![Uploading Screenshot 2026-10-29 195108.png…]()

- [Wing shape](https://www.quora.com/What-is-the-most-efficient-wing-shape-in-aircraft-Which-wing-type-generates-the-most-lift)
- [What is cloud seeding?](https://www.dri.edu/cloud-seeding-program/what-is-cloud-seeding/)
- [Cloud seeding tech](http://gao.gov/products/gao-25-107328)
- [Wing shape thats best for lift](https://foil.zone/t/foil-wings-for-heavy-riders/15123)

My bad for leading yall on, I watch a few tutorials on how to do research, but these + gemini, are the sources I used. 
