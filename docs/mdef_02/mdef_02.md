# **Music, _Todos Los Dias_**

!!! tip inline end ""

    ![](../images/mdef_02/days/main_1.gif)

When I tried to begin a project about musical instruments I felt lost. It took me some time to realise, making music was hardly a part of my life anymore. I've been practicing my guitar and shaker, and want to bring back making, and making music to my life.

This is an ode to reconnecting with music, through my body, my mind and my heart.

## **Day 01**

**_Making MIDI Controllers_**

When I came to study my masters, I left behind all my instruments and control surfaces. Here in Barcelona, I decided to make myself a few.

Let's go shopping!

I wasn't able to translate to the spanish word for those little jumper cables to test on arduino, so after much miscommunication, I gave up on it, and returned armed with potentiometers, mics, leds and more.

Diatronics was beautiful, old vintage devices that reminded me of my childhood, a lot to look at and play with.

The plan:

To use one potentiometer and make it function as a midi controller to control my music softwares.

I was able to hook up the potentiometer and get it working. I had some issues due to the internal voltage of the arduino not properly supporting the potentiometer voltage. I also had issues with the used and aged breadboard so all my connections were loose, resulting in very unstable readings. I just about managed to remap the voltage and get it working, but hardly had the midi messages working, but it was 4 am by that time, entonces - time to sleep, and take this up another day.

??? note "images"

    ![](../images/mdef_02/days/day_1_1.jpg)
    ![](../images/mdef_02/days/day_1_2.jpg)
    ![](../images/mdef_02/days/day_1_3.jpg)
    ![](../images/mdef_02/days/day_1_4.png)

## **Day 02**

**_Shaker Maker_**

The task: Make shakers but you're only allowed to use things from the street (no tape, glue, etc. either)

Mostly wasn't that successful, the beer can with sand and gravel sounded about right, but carrying it around and playing it didn't do anything for me somehow. I feel it would need a bit more time, love and care to make an instrument, especially if I'm doing it from my environment only.

In terms of materials, I was conscious of the dry leaves, but not of much else. Where could I find the right materials, what would sound good? Maybe the beach? It has nice gravel.

The even bigger problem was the containers. I realised cylinders or spheres allow more movement and flow in general. Whereas the box one wasn't that great, and was difficult to play.

??? tip "side-note"

    Was at first a bit like "where am I going with this?". Then saw an insta post about the version of us that we want to be, and a technique to let it dictate one thing to do in the day. I didn't do this. It also said not to scroll insta. Something about casinos? Like a metaphor that the world is a casino and we either buy in or we can't access it. Not a fan of gambling though.

??? note "images"

    ![](../images/mdef_02/days/day_2_4.gif)
    ![](../images/mdef_02/days/day_2_1.jpg)
    ![](../images/mdef_02/days/day_2_2.jpg)
    ![](../images/mdef_02/days/day_2_3.jpg)

## **Day 03**

**_Performance Pressure_**

Day 3 was kind of hard. I was well hungover from the night of seeing MDEF 01 projects in action at Jamboree. It was very inspiring though. The original plan for the day was to play/practice music in public, to break the fear barrier I have in that regard. I was feeling anxious and fearful of it, ended up not doing it. I decided to take a chill day and build the earlier projects further.

I gave another attempt to finish the controller with the aim of using it to change effects on a beat made on another midi instrument, to reach closer to the goal of a hands-on music interface so i have to touch the software less while performing. After struggling for hours with the code, managing haywire voltage readings and mapping the values to the MIDI range (0-127), I was still not able to get working MIDI messages. Finally almost ready to give up, I tried to throw in the code directly into the Arduino Control Surface library's code, and it worked. It worked great, running data from two potentiometers across the MIDI bridge, and was ready for use in the software in almost a single line of code!

I tested it in the software, and it was really effective, mostly smooth (one of the controllers had loose wiring) and was as good as the knobs on any store-bought musical device.

??? note "images"

    ![](../images/mdef_02/days/day_3_1.png)
    ![](../images/mdef_02/days/day_3_2.gif)

## **Day 04**

**_Light Controller_**

I wanted to try using a photoresistor to see if I could use environmental light as a midi controller. Conceptually I'm not sure what it could result in, but it would allow environmental inputs, which I would like to work with in the future. Imagine making music, but the sounds are always affected by your environment, including the lighting, colours, wind, pollution and more. These could even become inputs for generative music or art.

I hooked up the photoresistor as a voltage divider, and had readings coming in smoothly. The readings were from 0-4095 so I had to map it to 0-127 (MIDI values are always in a range of 0-127). I used the control surface library’s sendControlChange function to send midi values, and although this worked, it kept crashing the midi receiver (Hairless Midi-Serial Bridge). Technically it was working, but probably flooding the midi receiver.

I had it working, but then I ran into an issue with my serial monitor in the Arduino IDE. It stopped opening entirely after Hairless MIDI crashed. Despite restarting all the softwares, disconnecting the MIDI-Serial bridge, reconnecting all the hardware connections, changing all the USB-OTG settings to all possible settings and even restarting the pc, this kept happening. Still not sure what caused it, but having the usb mode and type set to ‘hardware CDC’ despite the upload saying I required USB-OTG, seemed to finally work, although it had not before.

Since I didn't get to do any "musicking", I practiced my shaker and called it a day

??? note "Video"

    <iframe width="689" height="1225" src="https://www.youtube.com/embed/mDEF-iOQibo" title="14 December 2026" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## **Day 05**

**_It's working!_**

After an entire day, I finally I got it working! But it crashed the MIDI bridge again! At this point I was very frustrated, and decided to try a different approach. Since I had set up the photoresistor to act like a voltage divider (just like the potentiometers), and because it gave a range from 0-4095, I decided to try throwing the input straight into the code from the Control Surface library.

It worked great! And while being frustrating after all the code I had written, it taught me something important. The function in the library is really powerful. It auto maps any potential range uptill 16383 directly to 0-127 (MIDI range) while also adding optimal delay to allow smoothness while managing the load. The people who create these libraries have considered everything, and I am looking forward to playing with more of its huge collection of functions and tools to bridge technology and experience, while trusting the creators and their work to hold up my project.

It was time to test the light-based controller in the music software. And it worked great! The best part was that all three controllers were working simultaneously, with no crash or lag at all. On one side, with a few more simple potentiometers, this could become the control surface that I’ve been wanting, while replacing the potentiometers with other sensors could create a variety of new ways to control the software, including environmental inputs, vital signs like heart-rate, movement, and more.

??? note "Video"

    <iframe width="689" height="1225" src="https://www.youtube.com/embed/N35zNoM4MlQ" title="Light controller MIDI" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

??? tip "Why MIDI"

    The main purpose of using MIDI as a method is that music softwares are built to allow infinite control through MIDI controllers. I can now map the light sensor to absolutely anything. It can change the pitch of an instrument, or add effects, control volume, and a lot more. It can also control non-music softwares including visual-based ones like Touch Designer, or even light controller softwares for stages and performances.

## **Day 06**

**_Makin' Music_**

Armed with three controllers – one slider, one rotary and a light sensor – it was finally time to play around with the software! I plugged them all in, giving them different functions. I applied a multitude of effects to a single control so I could change and control it by controlling the light falling on the sensor. It felt amazing to control it like this, similar to some modern interfaces using proximity sensors, except I built it from scratch with almost a single line of code per controller. Playing around was fun, and I ended up jamming a while.

A few friends came over and played around as well and I loved seeing them have fun with it! Mostly they were playing with the settings I had already left on, but it would be interesting to see how someone would apply the use of a light based midi controller. I also ended up playing with my lamp and phone torch, and also with the shadows of my hands and fingers. It was also interesting how the sound would suddenly change because someone walked into the balcony, or opened a door, or leaned over the table.

Although not a very complex device or anything life-changing, the feeling of making something and playing with it is always amazing. And also thinking about how one would use it. I keep thinking of my morning alarms, what if I could have one that matches with the threshold of light from the sun until it rings? An instrument that changes effects and tones based on the lighting conditions and colours of the environment?

??? note "Jammin"

    ![](../images/mdef_02/days/day_6_1.jpg)

## **Day 07**

**_MediaPipe & Touch Designer_**

Setting up Media Pipe was easy enough, Touch designer is a bit more complex specially for the goal of making a midi controller, as I have not worked with the data aspect of it much. I tried out some of my previous experiments to warm up.

Media Pipe was working fine. It's using my phone camera as an input. The detection worked like a charm. I put nulls on everything to understand what kind of data it was giving me. There were lots of interesting things to use.

??? note "images"

    ![](../images/mdef_02/days/day_7_1.png)

## **Day 08**

***MediaPipe & Touch Designer - Exploring Hand Tracking***I

I tried a few tutorials to use the hand tracking, and played around with the possibilities. If I could make simple shapes that move with tracking and return the values, that would help with control when it becomes a MIDI controller.

It was actually much easier to set up than I thought it would be, the warm-up before really helped. I had the handtracking controlling basic shapes and effects pretty quick.

??? note "Video"

    <iframe width="560" height="315" src="https://www.youtube.com/embed/pwXbql2k4aw?si=-RDglKGNstYYby22" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<!-- ## **Day 09**

***MediaPipe & Touch Designer - Exploring Hand Tracking***

??? note "Video" -->

## **Day 09**

_Coming soon..._

<!--
## **Day 00**

_Coming soon..._ -->

---
