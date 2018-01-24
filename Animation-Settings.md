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
[-1]:  Decrement the frame delay by 1 tick  
[20]:  Set the frame delay to 20 ticks  
[+1]:  Increment the frame delay by 1 tick  
[+10]: Increment the frame delay by 10 ticks  
  
The closer the delay is to zero, the faster the animation will play.
#### Constraints/Other notes:
* The delay must be greater than 0
* A Delay of 1 tick can be buggy at times and is not recommended

## Frame start index
The frame start index controls what frame the animation will start on. 0 is the first frame and n - 1 is the last frame, where n is the number of frames that are in the given animation.
![alt text](https://i.imgur.com/LLCwfRa.png "Start frame settings bar")  
Currently, there are only two buttons on the start frame settings bar:  
[FIRST]: sets the first frame to be the start frame  
[LAST]: sets the last frame to be the start frame  
## Cycles
Changing the cycles will change the number of times an animation will play before automatically stopping (-1 for infinite).
![alt text](https://i.imgur.com/PPMtJMQ.png "Cycle settings bar")  
[-5]: Decrement the number of cycles by 5  
[-1]: Decrement the number of cycles by 1  
["-1"]: Set the number of cycles to -1 (infinite)  
[+1]: Increment the number of cycles by 1  
[+5]: Increment the number of cycles by 5  

#### Constraints/Other notes:
* The cycle value must be greater than or equal to -1
* 0 is allowed, but has no practical purpose




todo, in progress