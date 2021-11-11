What is the game

spaceinvaders (in the cense of dodging enemys)

How to win/lose

no way to win

hitting an Enemy = lose

What Controlls

arrow keys

List Function Needed

*behaviour in the function

EnemyMove //forEach loop through enemies array moving changing x and y pos

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again

// if touching player then set gamerun to false

drawEnemy //forEach loop through enemies array and draw using colorRect function

colorRect // draws rectangle gets x,y,w,h, color

colorText // draws text gets x,y,w,h, color

keyPressed // when key pressed player moves

keyReleased // when key released player stops moves

makeEnemy // get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

Mainloop // runs 60times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display endgame score and username

PlayerMove // if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

List Vars / Consts Needed

width height

playerXpos playerYpos playerXspeed playerYspeed PLAYER_SIZE

eXpos eYpos eXspeed eYspeed ENEMY_SIZE enemies

RIGHT_KEY LEFT_KEY DOWN_KEY UP_KEY rightKeyPreased leftKeyPreased downKeyPreased upKeyPreased

starting playing score gameRun

enemies array (enemies hold multiple objects for array)

Describe 2 relevant implications 

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.   
aesthetics = ensuring that the program is nice on the eyes and looks good

explaining 2 relevant implications 

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.  
aesthetics = this is to ensure the user can enjoy playing without hurting the eyes
  

Addressing 2 relevant implications 

Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed. 


 

discussing how the information from planning, testing and trialling of components assisted in the development of a high-quality outcome. 

 

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.  

The version control was helpful as I did lose some of my code somehow but that part was in an older version so I was able to go back and get it and incorporate it back into the current file.   

 