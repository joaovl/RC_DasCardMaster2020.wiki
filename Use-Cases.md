Use cases

UC1: Login
Brief Description
This use case describes how a user logs into the DasCardMaster2020.
Basic Flow
User wishes to log into the DasCardMaster2020.
•	The system requests that the user enter username and password.
•	The actor enters username and password.
•	The system validates the entered username and password and logs the user into the system.
•	User enters the system and select “log is as guest” option. 
Alternative Flows
1.	If user enters an Invalid Username / Password, the system displays an error message. 
2.	User can leave the game clicking on “Exit” button.
3.	User can use the system as guest. Games data will not be recorded.
Pre-Conditions	
N/A
Post-Conditions
If user enter a valid username and password, will be logged into the system. 


UC2: Register
Brief Description
This use case allows a User to register for DasCardMaster. It is required to add a username and a password.
Basic Flow
This use case starts when a user wishes to register for DasCardMaster.
The system requests that the User specify a valid username and password.
Alternative Flows
If Username is already used the system will ask the user for a new username and password.
If password validation does not match user will be asked to add their data again.
Pre-Conditions
None.
Post-Conditions
If the use case was successful registered can start playing any available game. Progress will be saved.

UC3: Logged Player 
Brief Description
User can see his/her progress when registered in the system.
Basic Flow
If user enters a valid username and password, he/she will be logged in the system.
Alternative Flows
If User does not to log with his credentials can play the available games using the guest mode.
Pre-Conditions
User is already registered in the system a valid username and password were already set in the system. 
Post-Conditions
User will be log in the system. Any game played will be saved for progress and later usage.

UC4: Select Game
Brief Description
A list of available games is available. User can check rules and information for each game
Basic Flow
After login screen the User will be given a list of available games. User selects one game and click on play the selected game.
Alternative Flows
If user enter the system as logged user, extra information will be shown, such as his/her details and last games played. Logged users have a list of games played, their score and progress. 
Guest users do not have extra information in this screen. No history of last played games will be shown.
Pre-Conditions
User enter the system as Logged user or as Guest.
Post-Conditions
Selected game will be shown and user will be given configuration details. 

UC5: Configure Game
Brief Description
Each game has different configuration details.
Basic Flow
If available User selects the number of human users, the number of machine users and their level (by default is set to Beginner).
Alternative Flows
User does not set any configuration and system select default defined for game.
Pre-Conditions
User selected a game that wants to play.
Post-Conditions
User can start playing the game

UC6: Play Game
Brief Description
Selected game can be played with defined rules. 
Basic Flow
User waits for his/her turn to play (for non solo games) and select a card.
Alternative Flows
1.	Selected card is not valid and user is asked to select a new one.
2.	Selected card is valid and user waits for next time to play.
3.	User is playing in solo mode game and does not need to wait for any player to play.
4.	User does not wait until the end of game and click on “Leave Game” button.
5.	At any time UC7, UC8, UC9 and UC10 are available.
Pre-Conditions
A game was selected and their configuration was accepted.
Post-Conditions
User is asked to play a card(s) until game can finish.

UC7: List Previous Played Cards
Brief Description
Previous cards played by each player can be seen.
Basic Flow
Human users can see cards previously played by any opponent or team member during the same game.
Alternative Flows
1.	At any time UC6, UC8, UC9 and UC10 are available.
Pre-Conditions
At least one valid game play was successfully done by all the users. 
Post-Conditions
User can leave this playback screen content by clicking on the “play” button. After clicking the “play” button the user is sent to actual playing moment (no changes can be done in game history).

UC8: List Games Options
Brief Description
Selected game options are available in the Options tab.
Basic Flow
At any time during the game user can click on this tab to see selected options on Game configuration. No actions can be performed.
Alternative Flows
1.	At any time UC6, UC7, UC9 and UC10 are available.
Pre-Conditions
N/A
Post-Conditions
N/A

UC9: List Games Statistics
Brief Description
User can access his game statistics. This use case shows User’s (or team’s) score. User statistics and last games played.
Basic Flow
At any time during the game user can click on Game tab to see selected options on Game Statistics. No actions can be performed.
Alternative Flows
1.	At any time UC6, UC7, UC8 and UC10 are available.
Pre-Conditions
N/A
Post-Conditions
N/A

UC10: List Game Rules
Brief Description
User can access game specific rules.
Basic Flow
At any time during the game user can click on Rules tab to see the game rules. No actions can be performed.
Alternative Flows
1.	At any time UC6, UC7, UC8 and UC9 are available.
Pre-Conditions
N/A
Post-Conditions
N/A


============== UC TEMPLATE ==============
UC#: TBD
Brief Description
(TBD)
Basic Flow
(TBD)
Alternative Flows
(TBD)
Pre-Conditions
(TBD)
Post-Conditions
(TBD)



