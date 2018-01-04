This guide will run you through the basic usage that is required for creating an animation in version 0.2.x.  
  
Let us start with something simple like the following:  
![alt text](https://i.imgur.com/EamDgXw.gif "An arrow moving across a plane")  

### Creating and Initializing the Animation
First, create the animation `/animate create moving-arrow`  
  
You can see all the animations **you** have created with `/animate list`.  
The Animations plugin was designed such that typing commands should be far and few between. Most of what you will need to do will be done by clicking on buttons in the chat (look for the italic text). From `/animate list`, you can click on 'moving-arrow', the name of the animation, to view information about it.  
You are prompted with this:
![alt text](https://i.imgur.com/jBrL5y7.png "Animation info")  
'# of Frames' refer to the number of frames currently associated with the animation.  
'Status', initially stopped, refers to the running status of the animation (STOPPED, RUNNING, PAUSED).  
'Corner 1 and 2' refer to the bounds of the animation (x,y,z coordinates).  
'Frame Delay' is the delay between frames in Minecraft ticks (20 ticks in a second).  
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
There are two ways to append frames to your animation:
1. Run `/animate list` and next to your animation is a [CREATE FRAME] button. You are able to click that once to add one frame, or multiple times to add multiple frames.
2. While viewing your animation's info, there is a button, [FRAMES], this will direct you to the list of frames that are in this animation. Here a [CREATE FRAME] button also exists whose functionality is the same as above.
  
Creating frames with the [CREATE FRAME] button will automatically assign a name to the frame, starting with 'frame0' and incrementing the number on the end for every subsequent new frame.  

Adding frames will create a blank frame and will need to be updated with the content from our canvas.  
For our example animation, we will need to add five frames:
![alt text](https://i.imgur.com/KOG2igR.png "Creating five frames")


### Viewing Individual Frames
To view all of your frames you have created, run `/animate list` and click the [LIST FRAMES] button. Here you will see all the frames you have associated with the given animation.  
  
![alt text](https://i.imgur.com/Zy1C7Oy.png "Frames list showing the five frames that were just created") 
  
Each line displays the index of the frame followed by the name of the frame. To view information on a specific frame you can click on the *italicized frame name*.  
  
![alt text](https://i.imgur.com/D44n0qe.png "Frame0 info")  

The frame info displays:  
'Name' the name of the frame  
'Not air blocks' the number of blocks in the animation that aren't air, nil tells you that the frame hasn't been updated yet  
'Volume' the total number of blocks the frame covers  
  
The buttons on the bottom have the following actions:  
**[ANIMATION]** Shows the animation's info  
**[DISPLAY]** Display the contents of the frame  
**[DUPLICATE]** Make a copy of the given frame and insert it after the frame you are duplicating  
**[UPDATE]** Update the frame's content with what is currently present in the world  
  
Next, we will need to add some life to the frames.

### Initializing and Updating Frames
Before we set the content of the frame, we need to manipulate the frame in-game. Meaning we have to edit our canvas to look like this:
![alt text](https://i.imgur.com/EWcW4Ry.png "frame0")
Now, to set the content of a frame pull up the frame info for frame0 and hit [UPDATE]. After you hit [UPDATE] it will tell you that `'frame0' has been updated`. Now you will need to set the other [four frames](https://imgur.com/a/XQNai).  

### Animation Functions
Once you have set all the frames of a given animation, there are three actions you can perform on the animation: Starting, Stopping and Pausing. All of these actions can be viewed by pulling up the Animation's info.    
**Starting:** Start the given animation with the previously set settings.
**Stopping:** Stop the animation and display the first frame.
**Pausing:** Stop the animation on the current frame it was playing.

If you hit `start` on the animation we have created it will play with 20 tick (or 1 second) gaps in between each frame. The three settings that can be changed are the frame delay, the start frame, and the number of cycles to complete. These can be changed by starting the animation with the start command: [`/animate start <name> -d # -f # -c #`](https://github.com/TheCahyag/MinecraftAnimation/wiki/Command-Descriptions#animate-start-name--fnum--dnum--cnum)  
  
And that's it! You are now ready to bring things to life in Minecraft using Animations. For a more in-depth description on the commands visit the [Command Description](https://github.com/TheCahyag/MinecraftAnimation/wiki/Command-Descriptions) page of the wiki.