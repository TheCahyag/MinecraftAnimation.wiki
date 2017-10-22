This guide will run you through the basic usage that is required for creating an animation in version 0.1.0.  
  
Let us start with something simple like the following:  
![alt text](https://i.imgur.com/EamDgXw.gif "An arrow moving across a plane")  

### Creating and Initializing the Animation
First, create the animation `/animate create moving-arrow`  
  
You can see all the animations you have created with `/animate list`.  
The Animations plugin was designed such that typing commands should be far and few between. Most of what you will need to do will be done through clicking on text in the chat (look for the italics text). For example, you can click on 'moving-arrow', the name of the animation, to view its properties.  
You should be prompted with this:
![alt text](https://i.imgur.com/jBrL5y7.png "Animation info")  
'# of Frames' refer to the number of frames currently associated with the animation.  
'Status', initially stopped, refers to the running status of the animation (STOPPED, RUNNING, PAUSED).  
'Corner 1 and 2' refer to the bounds of the animation (x,y,z coordinates).  
'Frame Delay' is the delay between frames in Minecraft tics (20 tics in a second).  
'Start Frame' the index of the frame that the animation will start on.  
'Cycles to Complete' how many times the animation will loop until it stops (-1 for infinite).  
Lastly, on the bottom is your command bar, a number of buttons that can be clicked on to run relevant commands.  

Before we can start added frames to the animation you must first set the bounds of the animation. For now, it will be easier to set the bounds after creating the canvas we will be working with.  
Create a wall of white wool measuring 5 blocks wide, 3 blocks high and 1 block deep (like the example from the top) which should look something like this:  
![alt text](https://i.imgur.com/hFt5CoR.png "Blank canvas")  
Now to set the two corners of the animation. For the first one, you will need to stand in the bottom corner and run `/animate moving-arrow set pos1`. (See picture below, indicating where you should stand for setting the first corner)  
![alt text](https://i.imgur.com/eKGjUjZ.png "Corner 1")  
The second corner is no different, stand in the opposite corner as you did in corner 1 and run `/animate moving-arrow set pos2`. (See picture below, indicating where you should stand for setting the second corner)  
![alt text](https://i.imgur.com/Ik4eyfH.png "Corner 2")  
Now if you look at the animation's info you will see the two corners linked to an x,y,z coordinate.
![alt text](https://i.imgur.com/ySYYnZ5.png "Animation info after setting corners")  
Now the animation is initialized and we can add frames.
### Adding Frames to your Animation
WIP
## Limitations in 0.1.0
With the way I'm serializing and unserializing data there is a problem when I un-serialize data that is over 4096 chars long. Anything shorter then this works fine. What this means for you is that the animations you can create are severely limited. I have been able to run a small 1x3x5 animation with 5 frames and not had any problems. If you receive a "Mark Invalid" exception in the console, that means you have exceeded 4096 chars worth of data. **Therefore animations must be small**.  
  
A lot of the command flags (and some entire commands) aren't specified properly and therefore don't work. All commands mentioned in this usage guide are functional.