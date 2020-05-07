[[Data|Data Section]] - [[Mods|Mods Section]] - [[Shop|Shop Section]] - [[Peeps|Peeps Section]] - [[Gigs|Gigs Section]] - **[[Apps|Apps Section]]** - [[DLow|DLow Section]] - [[LDLs]]  
  
  
The Character Generator app is for create, managing and saving Cyberpunk 2020 characters. The layout of the page is to be the same as the character sheet from the main book, with 2 pages. There is one additional page to keep notes. 

## Saving and Loading Characters
Saving - The character sheet will be saved as a text file. The content of the file is JSON. 
Loading Save File - the Browse button will prompt for a file to uploaded. This should be the saved character text file that is saved. If a different file is chosen then the app will fail.
Reset - This will clear the form of all the data. If the character sheet wasn't saved, all changes will be permanently lost. 
## Printing
To print, use the browser to print it. Make sure to print the Background Graphics as well. This is usually off by default.  
* Chrome - add the background colors to print go Print > More settings > options > Background graphics.
* Edge - doesn't support background color, but the form will print. IE does but the site doesn't work in IE.
* Firefox - Page setup > Print Background. You will also need to set the scale of the page to 70%. There is an issue with Firefox distorting some of the elements while printing.
* Safari - I'm not sure as I don't have this browser installed. 
  
## Sections
### Handle  
this is simple text box to enter the character name.  
### Role
This is a dropdown of all available roles from canon. The list can be found in the [[Data Section]] on the Master Roles List.  
### Character Points
This input box is to stored the total number of points a player has to distribute among the stats below. This value can be manually set or the Dice icon be clicked to randomly generate a value. If the Dice is click it will roll 9d10, rerolling 1s, and total the points. This will also show the rolled values. 
If the total points from the stats exceeds or is under, the point difference will appear next to the input box. Red negative number means the stat total is over the value.  
### STATS  
This section is where you fill in the stats. The number to right of the slash is for the modifications to the stat.
### Armor
This section is for tracking SP values for each body location. These values are manually entered. 
### Save & Wounds
This section is to record and track any damage taken. Hover over the STUN or DEATH save will display a Dice Icon to make the save. Checking off wounds will update the Saves as well as any Stats based on the wound level. 
### Skills
This section contains the character's special ability and skills. This list all of the source book skills as well as some small additional ones.  
Skills are separated into the different Stat sections, like the normal character sheet. here is the format of the skill
SKILL_NAME...(SKILL_+_STAT_TOTAL) [SKILL_LEVEL] [IP] [CHECK_IF_CHIPWARE]  
Skills that are Role skills will be highlight and have * in front of the name. If the symbol is @, then this means that the role has skill options to choose from. Refer the roles source to find out which options are linked with each other. The sheet doesn't automatically do this currently.  
On the top of the SKill section, there is [ROLE #] [OTHER #]. These numbers are the total amount of skill points for each type of skill.  
If a skill as a skill level, the skill level box and IP box will be highlighted.  
Hovering on the skill name, will show the dice icon. Clicking the dice icon will roll the skill and show the totals and breakdown of how the number was reached.  
REP is a number field to enter the rep. There is no default set at this time, though it should default to 1/2 the Special Ability.  
IP is a number field for generic IP.  
HUMANITY shows the current HUMANITY (EMP*10 - Humanity Lose from the Cyberware section)  
### Cyberware
The Cyberware section is where to input the cyberware of the character. The HL is a number field to input the humanity lose of the cyberware. This is totaled at the bottom of the section as well as reducing the characters current Humanity in the Skill section above.  
Cost of the cyberware is also total at the bottom of the section.
### Lifepath
This is similar to the Lifepath Generator App (see [[Lifepath Generator]]). 
To randomly generate the lifepath, at the top of this section, select the source book, check if you want to have an event for each year and Then add a certain number of years, beyond 16, which you want events for. Click on the Dice icon will generate all the lifepath data (Style, Family Background, Motivations, and Life events).  
The lifepath can also be entered in manually as needed.  
### Gear
This section holds the gear/equipment for the character. The total cost and weight of all items is total at the bottom of the sheet.
### Weapons
This section is where character weapon data is kept. Currently there is no functionality to make dice rolls for to-hit, damage or reliability checks.
### Notes 
This is a free form section to enter notes. 