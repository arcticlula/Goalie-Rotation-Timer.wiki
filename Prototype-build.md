# Prototype
Decided to create a prototype after testing the minimum build on the breadboard (forgot to take some pictures at the time).
## Requirements
The minimum build would be a device that has at least a buzzer - besides a microcontroller/IC of course. 

Ended up using an esp32-c3 [board](https://github.com/01Space/ESP32-C3-0.42LCD) with a 0.42in screen, since it was easier to develop with an integrated screen.
Since i'll be using a battery, the next step was to get a board to deal with the battery charging and, possibly, to output a fixed voltage (This ended up being kinda mandatory since the buzzer output was too low with the provided 3.3V from the esp32).

<img alt="esp32-c3 board" src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/81f280e0-375d-4bf1-97c2-28fef3d92b72" width="500">

<img alt="Charging and step-up module" src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/017743f1-754f-44a7-aba3-7ef439c2b6d2" width="500">


We can see from the module pictured above that there are two outputs, one for the battery and one variable voltage output. It's possible to regulate the output voltage through the little trimmer, this module is set at 12V since i wanted to step up the buzzer's voltage for it to be louder.

After choosing these two boards we're only missing a buzzer, a battery and some buttons in order to have some kind of inputs (if we want to add some features).

_All batteries used in my projects were salvaged, mainly from vapes - i have way too much, even though i don't smoke anymore, my friends give me theirs after using._

## Development

The following images are from the prototype build itself.

<img alt="I really don't smoke anymore, that box is for storage" src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/e2a9d43e-68e6-4805-a506-07d5a8bc479d" width="700">

The battery/step-up converter was soldered in place with the help of some header legs.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/225c0a83-2e43-4ad4-8445-948b5e29a438" width="700">

This is the circuit to enable the ADC reading of the battery pin (schematics will be available soon).

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/16409c28-2316-4ac4-9f39-3524304b381d" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/edcd849e-c49d-4f81-92ad-11b411456801" width="500">

Starting to solder some wires to provide power and signal to the buzzer perfboard.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/26b8d91f-aab1-43e7-bfe3-e53934bbcdd8" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/86e308a8-0141-4add-b228-0dc61da49aab" width="500">

Buzzer board with the driver circuit on one side and the buzzer itself on the opposite side (schematics will be available soon).

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/a4233ce7-e583-4f3d-b13e-eb53c5b81a71" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/b86caaa9-ec15-4e40-a880-f65f267264a4" width="500">

The buttons can be finally mounted after routing the buzzer connections. Dumb me forgot i could remove the esp32 board since it has female headers but only remembered close to the end, after soldering numerous times through the "hole" in the middle.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/2f6b46e6-42ee-4b72-867d-4ec954d35308" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/606325d0-0ebd-4cf6-ad93-53eba162de8d" width="500">

As seen in the last picture i temporarily inserted the battery to test the adc and to see if it fit.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/5ed54d58-dee8-44a6-90fa-ccb4f05b716b" width="700">

Now with the buzzer assembled.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/43b88973-9448-4623-afbd-20792e2b278d" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/243df9eb-4c92-4105-9e44-a133512d68cf" width="500">

Now with all in view - finally a photo of the charging module.

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/3a641413-782a-4db5-82d4-b604ffaa264e" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/7889bed4-6834-455b-ab9a-8df297062011" width="500">

Aaaaaand the buzzer decided it didn't want to work after being soldered in place. Remember i said previously i forgot i could remove the esp32 board easily? I didn't remember this yet so i ended up "popping the hood".

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/04c4a4eb-0046-4ccb-bccf-106fcfca22d1" width="700">

Had to desolder the board and scrap the circuit, redid it in the same perfboard (wasn't feeling like sawing off another piece of perfboard, i don't own a vise and this was one was just too perfect). I ended up losing the copper pads where it made connection with the the other perfboard but, as you can see below, i think i managed to save it - even though i got the side wrong and soldered everything on the buzzer side and vice versa (also managed to save it i guess since it works).

<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/26bc4bea-9e09-4147-adfc-899725452b47" width="500">
<img src="https://github.com/arcticlula/Goalie-Rotation-Timer/assets/22312140/9582181e-a24a-4924-9c5f-a02877b071f8" width="500">

After i soldered everything in place i spent a little more time developing the software. With the adc working nicely, i eventually had a problem where the battery seemed to discharge almost immediately - so, i had a short most likely. 


One thing came back to haunt me and of course it had to be, once again, me forgetting i had the option to remove the esp32. 
The short was due to the way i was inserting/removing the battery, it was scraping inside (since it's a really tight fit) and it was releasing yummy battery juices all over.

I removed the battery but the esp32 board stopped working. I tried to reprogram it but to no avail, it would just keep connecting and disconnecting to my pc. It was now that i finally "discovered" i could indeed remove the board, and so i did. 

I started by cleaning it up but it still wasn't working, the battery juices were shorting some pins. I ended up using some flux and tried to heat and resolder the affected part.

To my surprise it actually worked, i reassembled everything and added a dip switch to the (new) battery.



