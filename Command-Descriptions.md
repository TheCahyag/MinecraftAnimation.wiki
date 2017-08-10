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

### `/animate start <name> [-f<num>] [-d<num>] [-c<num>]`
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

