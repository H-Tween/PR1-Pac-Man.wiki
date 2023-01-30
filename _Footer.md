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


