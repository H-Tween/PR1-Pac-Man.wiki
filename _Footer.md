## Code for the game board: 
![image](https://user-images.githubusercontent.com/114832186/215457331-4933c859-9f14-4e48-a665-199374e53327.png)
### This is the main stage for the game, and the placement of the numbers are directly related to the design.
### The 1's are for the pellets that Pac-Man will eat.
### The 3's are the walls.
### The 0's are the boxes for the text.


## Code for dimensions, in-game text, fps, and the tracking timer 
![image](https://user-images.githubusercontent.com/114832186/215455258-79e6bb5c-9680-4cd1-a38f-f8048a587c6d.png)

### After importing pygame and the game board, the size of the screen was set using the "WIDTH" and "HEIGHT" commands. We had to get the height from every square on the board, and had to remove 50px from he bottom so the power-ups and scores would be seen. We used the set mode function to initialize a window for the display.
### The texts were also established here, and were set to different sizes. We used "font", "largeFont", and "extraLargeFont" for the largest texts that would be shown.  
## Code for the start of the game, directions, speed, moving conditions, and game data: 
![image](https://user-images.githubusercontent.com/114832186/215461066-a8e7eac2-c2d5-4da2-a1da-e832bd15c622.png)

### Here, we set flickering to true, and set the speed that pac-man and the ghosts will be at the start of the game and without power-ups. The directions of pac-man and the ghosts were set to false in every possible direction, which is why "false" is put 4 times in each bracket for each character, and below the counters. 
### All data for the player are set to zero by using "__ = 0".
### The images for all 4 ghosts were imported by pasting the images into brackets, and scaling at a similar size to pac-man.

## Code for defining everything on the board, scoreboard, and power-ups:
![image](https://user-images.githubusercontent.com/114832186/215463260-794f2bf4-5c14-4f8e-a64a-3f4e87cedc4c.png)

### Pellets were drawn with circles, which had all been set to certain widths, heights, colours, and positions. The power-ups were drawn similarly, but just with a larger size, and with flickering set to true.
### Lines were drawn with "pygame.draw.line", and was given a start, end, colour, and position.
### We used "font.render" to set the traits of the texts, then used "screen.blit" to display text at a certain position. This method was used for all text in the code.

## Code for drawing Pac-man and ghosts:
![image](https://user-images.githubusercontent.com/114832186/215465002-32765cb6-143c-4c63-b018-49f8b2069ace.png)
### This is where the movement of Pac-man and the ghosts were set, and we set functions for the imported images to move and be rotated accordingly to the direction that the player would want. For this, "if" statements were used, and "screen.blit" would print these changes onto the screen. The center points for the ghosts were set, and hitboxes were given to them for contact. An image counter was used for Pac-man because it had more animations than the ghosts, which had no other expressions. 

## Code for position checks for Pac-man and ghosts:
![image](https://user-images.githubusercontent.com/114832186/215466382-4c45d2d5-d0a6-411b-9620-ae67bcfa2267.png)
![image](https://user-images.githubusercontent.com/114832186/215466667-24544ab9-b888-4e26-ad59-3ea0f1633961.png)
### This is where the behaviours of the characters when encountering walls were set, as well as checking to see that the player hasn't gone beyond the board or the walls, and checking for collisions with other players and objects. The methods are returned at the end.
### The "Positioncheckghost" method was used 4 times for each ghost, and each had a number given to them.

## Code for checking pellets and game ending conditions:
![image](https://user-images.githubusercontent.com/114832186/215467822-a03dd205-a3fb-4f5d-8df9-b971bcfb8a0d.png)
### Here, we set methods for the pellets to disappear when the player came into contact with a pellet, and for the pellet to be added to the counter after the fact. Power-up methods were added so that the power-up counter would go up when the player ate one, and so that the pellet for it would disappear. 
### The game ending conditions were set so that if there were no pellets left on the game board, the game would end.

## Code for behaviours of ghosts:
![image](https://user-images.githubusercontent.com/114832186/215469207-70eaf35f-551c-4e23-81f2-68b499db3d8a.png)
### This is where the movement choices for the ghosts were set, and truth tables were used to set for every combination. The choice was set to random "randint(1,8)", and "if" statements were used so that there was a backup choice/method for direction if one was already taken. This was done for every possible direction, and set for every ghost, which were numbered. The speed of the ghosts would also be changed in some conditions, and the symbols "+" or "-" would do this, and "run" would be set to true.

## Code for counters:
![image](https://user-images.githubusercontent.com/114832186/215471015-1599f5a1-0c35-48be-9c29-ea5d7dec7738.png)

### A "while" loop was running so the Pac-man images and flickering of power-ups would keep running until a target was met. An "else" statement gave the option to reset the counter, and to turn the flickering off and make power-ups disappear. 
### The conditions for the end-of-game screen was also set using the "if" statement for flickering so the text for the game ending screen would flicker. An "else" statement was used so that there would be no flickering if something else happened.

## Code for starting conditions:
![image](https://user-images.githubusercontent.com/114832186/215472533-07aee224-3df9-430e-a5f5-ae34d9482bd5.png)
### Here, we stated that if the counter was less than a certain number, the player would not be allowed to move unless it exceeded the number. This would make sure that the countdown for the game reached 0 before the game started. An "else if" statement was used so that the movement would also be halted if the game ended. An "else" statement was put so that movement wouldn't be halted until previous conditions were true.
### The power-up timing was also set here, and was set so that they would last 10 seconds before wearing off. To take the ability off, the powerUpActive method would be set to False.

## Code for the power-up conditions:
![image](https://user-images.githubusercontent.com/114832186/215473829-7475f1d5-cd23-45c2-99a8-9574d58ed5d4.png)

### Here, the conditions were set so that if the powerUpActive was true, and the powerUpCounter was equal to 0 (player had the power-up), the images of the ghosts would change into the "scared" images. We used the same method that we imported the images that were already being used, and imported these new "scared" ghost images to replace them for a brief period of time. The speed of these ghosts was set to 3, but could change to 4 if the player's score was more than 2000. We also made it so that Pac-man could eat the ghosts 
### We used "if" statements for if a ghost was not eaten, and if a ghost was eaten by Pac-man.

## Code for lives counter traits without power-up:
![image](https://user-images.githubusercontent.com/114832186/215475618-524972b2-c960-4e03-86ce-50baa313ea5d.png)

### Here, we used "if" statements to declare that if powerUpActive was False, and all of the collision conditions were true, the player's lives would go down. We also made it so that the player would go back to the starting coordinates to respawn and start again. The ghosts would remain alive, and also be reset to their starting coordinates. We did this for all ghosts.
### This made it so that when Pac-man died, he would respawn, with one of his lives gone.

## Code for lives and counter traits with power-up:
![image](https://user-images.githubusercontent.com/114832186/215477013-97b5d0e9-7d0e-4406-831a-262c770a8946.png)

### Here, we declared that if powerUpActive was true, and all of the collision conditions were met, ghostAlive would be set to false, and that ghost would be sent back to the coordinates of the box in the center to respawn. This was applied to all ghosts. The "ghost.fill(transparent) function was used for this.

## Code for getting player inputs:
![image](https://user-images.githubusercontent.com/114832186/215477872-ee19d99f-f387-4119-9ec9-1a5305229856.png)

### Here, we used "pygame.event.get():" to get the player's input of the keyboard, and also used "if.event.type == pygame.QUIT:" incase the player wanted to quit the game. 
### To activate the power-up, we used "if" to state that the power up counter had to be more than 0, and set the button to "E"
### The directions of the ghosts would also change when the power-up is active, but only when the power-up is activated.

## Code for more direction conditions and game ending:

![image](https://user-images.githubusercontent.com/114832186/215478953-77c930c2-10f5-4ddb-a23c-9ab53755d89d.png)

### Here, we made it so that for each direction, if the user went in one of them, that will be the new direction. 
### An if statement was used to declare that if a direction was equal to i, or any direction, that will be the official direction at that point.
### The tunnels at the far right and left of the boards will put Pac-man in another position when the player enters them. This was done by using the "if" statement to state that if Pac-man has exceeded the width of the board, we would do (width - 5), which would put Pac-man back on the other side of the board.
### We used "pygame.display.flip()" to update the screen, and "pygame.quit()" to quit the game if the user lost or won.






 
