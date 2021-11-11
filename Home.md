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

enemies array