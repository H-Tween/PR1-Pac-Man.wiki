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




 
