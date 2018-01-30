Manually typing commands should be far and few between. Utilizing the Animations UI will allow you to make all alterations one might need, but for the advanced users, a command list may be advantageous. This isn't a complete list, but I intend it to be one in the future (still working on this).  
  
For most uses the only commands that you will need to know are the following:
* `/animate create <name>`
* `/animate <name> set <pos1|pos2>`
* `/animate list`

## Command Descriptions:

### `/animate create <name>`
**\<name> (required):** The name of the new animation  
**Description:** This command will create a new animation. See all of your current animations by executing `/animate list`.  
**Permissions:** animate.create.base  

### `/animate delete <name> -f`
**\<name> (required):** The name of the animation  
**-f:** Specify this flag to confirm your intention to delete the animation.  
**Description:** This command will delete a animation. See all of your current animations by executing `/animate list`.  
**Permissions:** animate.delete.base  

### `/animate help`
**Description:** This command will display all current commands that can be executed.    
**Permissions:** animate.help.base  

### `/animate list`
**Description:** This command will only list all of the animations you own.  
**Permissions:** animate.delete.base  

### `/animate start <name> -f<num> -d<num> -c<num>`
**\<name> (required):** The name of the animation  
**-f\<num> (optional):** By specifying this flag you are telling it to start at frame \<num>. If you choose to specify the -f flag, you are required to immediately specify a integer that corresponds to a frame in the given animation. By default this value is 0 as in the first frame of the animation. Execute `/animate <name> frame list` for a list of frames for a given animation. This flag can be used in combination with other flags.  
**-d\<num> (optional):** By specifying this flag you are assigning the delay between frames. All delays are represented by ticks (there are 20 ticks in a second). If you choose to specify the -d flag, you are required to immediately specify a integer that corresponds to a tick delay. By default this value is set to 20, or one second. This flag can be used in combination with other flags.  
**-c\<num> (optional):** By specifying this flag you are specifying the number of times the animation will go through all its frames. If you choose to specify the -c flag, you are required to immediately specify a integer that corresponds to the number of cycles the animation will perform. By default the value is -1, or never ending. This flag can be used in combination with other flags.  
**Description:** This command will start animating a given animation.  
**Permissions:**
* animate.start.base
* animate.start.flag.frame
* animate.start.flag.delay
* animate.start.flag.cycles

Notes:  
* At any time `/animate stop <name>` can be executed to stop the animation from playing.
* Execute `/animate <name> info` to see an animations status (Running, Stopped, Paused).

### `/animate stop <name>`
**\<name> (required):** The name of the animation  
**Description:** Stop the given animation from running  
**Permissions:** animate.stop.base  

### `/animate pause <name>`
**\<name> (required):** The name of the animation  
**Description:** Pause the given animation from running  
**Permissions:** animate.pause.base  

### `/animate <name> info`
**\<name> (required):** The name of the animation  
**Description:** Display info for the given animation  
**Permissions:** animate.info.base  

### `/animate <name> set <pos1|pos2>`
**\<name> (required):** The name of the animation  
**<pos1|pos2> (required):** Supply the literal string of "pos1" xor "pos2"  
**Description:** Set a given animation's boundary corner  
**Permissions:** animate.set.pos  

### `/animate <name> set <new_name>`
**\<name> (required):** The current name of the animation  
**<new_name> (required):** The new name of a given animation  
**Description:** Set a given animation's reference name  
**Permissions:** animate.set.pos  

### `/animate <name> frame create [name]`
**\<name> (required):** The name of the animation  
**[name] (optional):** By giving a name, you have chosen to set the name of a new frame. If you do not specify a name it will be automatically generated. The generated names follow the pattern of 'frame0', 'frame1', 'frame2'...  
**Description:** Create a new frame for a given animation  
**Permissions:** animate.frame.create.base  

### `/animate <name> frame delete <name|num> -f`
**\<name> (required):** The name of the animation  
**<name|num> (required):**
* name: The name of the frame that will be deleted
* num: Integer that corresponds to a frame in the given animation. 0 is the first frame of the animation, 1 is the second etc. To see the numbers that correspond to frames execute `/animate <name> frame list`  
**-f:** Specify this flag to confirm your intention to delete the frame  
**Description:** Delete a frame that is currently in the given animation  
**Permissions:** animate.frame.delete.base  

### `/animate <name> frame display <name|num>`
**\<name> (required):** The name of the animation  
**<name|num> (required):**
* name: The name of the frame
* num: Integer that corresponds to a frame in the given animation. 0 is the first frame of the animation, 1 is the second etc. To see the numbers that correspond to frames execute `/animate <name> frame list`  
**Description:** Display the contents of a given frame  
**Permissions:** animate.frame.display.base  

### `/animate <name> frame duplicate <name|num> [num]`
**\<name> (required):** The name of the animation  
**<name|num> (required):**
* name: The name of the frame to duplicate
* num: Integer that corresponds to a frame in the given animation. 0 is the first frame of the animation, 1 is the second etc. To see the numbers that correspond to frames execute `/animate <name> frame list`  
**[num] (optional):** The position the duplicated frame will take. For example, if you specify the number 5 it will take the place of the frame at index 5 (the sixth frame) and push that frame to index 6 (the seventh frame). If a number is not specified the frame will be added to end of the list of frames.  
**Description:** Duplicate the contents of a given frame and append it to the frame list or at a specific position  
**Permissions:** animate.frame.duplicate.base  

.. I still have a few commands to add. **(WIP)**

