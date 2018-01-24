# Settings (0.3.x)
Each animation has a few different settings that can be changed in order to alter the way in which a created animation is displayed. Currently, there are three:  
* Frame delay
* Frame start index
* Cycles

## Permissions
There are three permission nodes that allow a user to change each individual setting. These are:
* `animate.setting.delay` - Change the frame delay setting
* `animate.setting.frame` - Change the frame start index setting
* `animate.setting.cycles` - Change the cycles setting

or `animate.setting.*` for being able to change all settings.

## Changing settings
Changing any of the settings are done through the [SETTINGS] button on the animation info screen.  
![alt text](https://i.imgur.com/QPGD30n.png "Animation's info showing settings button")
Clicking the [SETTINGS] button reveals four options:  
![alt text](https://i.imgur.com/ZfUQHJ5.png "Settings bar")
[ANIMATIONS]: return to the animation's info page  
[FRAME DELAY]: show buttons to change an animation's frame delay  
[CYCLES]: show buttons to change an animation's cycle value  
[START FRAME]: show buttons to change an animation's start frame  
## Frame delay
Altering the frame delay changes the number of ticks that are between each frame. Currently, the delay is a master delay, meaning that the delay between frames will apply to every frame in the same way. (As opposed to a different delay for each frame)  
![alt text](https://i.imgur.com/zgnoa1y.png "Frame delay settings bar")  
Keep in mind that 20 ticks are equivalent to 1 second.  
[-10]: Decrement the frame delay by 10 ticks  
[-1]:  Decrement the frame delay by 1 ticks  
[20]:  Set the frame delay to 20 ticks  
[+1]:  Increment the frame delay by 1 ticks  
[+10]: Increment the frame delay by 10 ticks  
  
The closer the delay is to zero, the faster the animation will play.
#### Constraints/Other notes:
* The delay must be greater than 0
* A Delay of 1 tick can be buggy at times and is not recommended

## Frame start index

![alt text](https://i.imgur.com/LLCwfRa.png "Start frame settings bar")  
## Cycles
![alt text](https://i.imgur.com/PPMtJMQ.png "Cycle settings bar")  



todo, in progress