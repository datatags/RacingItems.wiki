Tournaments are special events that can occur during set periods of time, and offer different ways to race with items. 

# Settings
* **Frantic Items**(True/False): Checkpoints that give racers an item now give 3 and ignores positioning.
* **ForceItem**(list): Only items in a special list will be obtainable. 
* **Allowed Items**: Specifies which items are allowed to be earned in a given track. 
* **Anti-Gravity Mode**: Slow fall time!
* **Bombs Away!**: Tnt rains down around checkpoints. 
* **Start Time**: The day and time a tournament will start.
* **End Time**: The day and time a tournament will end.


# Plugin specifications

/tournament has subcommands:
* `start <start time> <duration>`: Schedules a tournament. <start time> in format mm/dd-hh:mm. <duration> an integer, in minutes.
* `configure`: Sends chat messages with clickable text that set all available properties when clicked. Uses Conversations API?
* `frantic [on|off|true|false]`: If no args, toggles frantic mode, otherwise sets frantic mode to provided value. Frantic gives 3x items and ignores placement.
* `forceitems`: Uses clickable chat messages for adding/removing items.
* `antigravity [on|off|true|false]`: Same as frantic but changes whether horses have permanent slow falling.
* `bombs [on|off|true|false]`: Same as frantic but changes whether bombs rain around checkpoints