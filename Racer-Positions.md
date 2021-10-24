# Player Race Position Values
| Total in Race ->  | Single Player | Two Player | Three Player | Four Player | Five Player |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| First Place  | **0**  | 0.5 | 0.33 | 0.25 | 0.2 |
| Second Place  | -  | 1 | 0.67 | 0.5 | 0.4 |
| Third Place  | - | - | 1 | 0.75 | 0.6 |
| Fourth Place  | -  | - | - | 1 | 0.8 |
| Fifth Place  | -  | - | - | - | 1 |

# How it's calculated

Each player is assigned a position in decimal for easy item distribution. That's calculated by dividing the player's position by the total number of participants, meaning that a player in 3rd of a 6-player race will be at position 0.5. The only exception to this is in a single player race. 1/1=1 so a player in a single-player race would always be considered to be in last. The problem with this is that they get bullet bills in first, meaning the times would be faster than normal. Instead, a player in a single player race is considered to have position 0.