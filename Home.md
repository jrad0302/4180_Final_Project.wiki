# Multi-Game Arcade System!

**Team Members: Johnathan Radcliff, Kenneth Holder, and Bryan Ortiz**


**Georgia Institute of Technology**


Watch our video presentation!


## Project Idea

For our project, we decided to make an arcade system. We wanted it to have at least two games and a "main menu" feature that allows the user to select between the two games. We also wanted to incorporate Bluetooth controls for the game selection for the player's convenience.


## Project Details

The first is the classic "snake" game wherein the player has to control the movement of a virtual snake to increase its overall length as much as possible. Utilizing four pushbuttons on the breadboard, the player has to eat fruit (e.g. an apple) for the snake to grow and avoid the walls, otherwise, the snake will disappear and the game will end. The sprites for both the snake and the apple are non-rudimentary, and once the user increases the snake to the maximum length or touches a wall, a "game over" screen will appear.

The second is a math-based game, wherein the player has to answer a mathematics question utilizing the number pad on the breadboard. The 12-digit number pad allows you to enter numbers 0-9 as well as backspace and a final "enter" button to submit your answer. If you submit an incorrect answer, another "game over" screen will appear.

Once a game-over screen appears, the system will take the user back to the main menu, where they can select the next game they wish to play. This process will occur via Bluetooth on the user's personal device.


## Project Parts List

* Mbed LPC1768, https://www.sparkfun.com/products/9564
* LCD Display, uLCD-144G2, https://www.sparkfun.com/products/11377
* 4 Pushbuttons, https://www.sparkfun.com/products/97
* MPR121 Capacitive Touch Keypad, https://www.sparkfun.com/products/retired/10250
* Adafruit Bluefruit LE Module, https://www.adafruit.com/product/2479


## Connections
Table of PinoutsU+000A
U+000A
| Mbed | uLCD | Touchpad |
| VU | n/a | n/a |
| 5V | n/a | n/a |
| P27 | n/a | n/a |
| P28 | n/a | n/a |
| P29 | n/a | n/a |


## Codebase

`insert the code here`


## Future Planning

Our first goal would be to include sound functionality for both the games; for instance, the snake and math game could have a general theme song while active, the math game could have correct and incorrect sounds, and a game over sound bite would be ideal too. 

Our next goal would be to include more classic arcade games, such as PacMan, Frogger, Space Invaders, or Tetris. Unfortunately, due to the current setup of the system, the memory of the Mbed could not handle this amount of games so we would probably have to move to a Pi-based system for this.

Another stretch goal would be to include multiplayer functionality for the math game so that two people could compete against each other in speed and accuracy for answering the questions provided

Finally, we could add a leaderboard feature to the arcade machine so players can see high scores on both games as well as best reaction times for the math game specifically.