**Variables and Constants**
* var canvas, canvasContext;
* var name = '';
* var difficulty = '';
* var maxSpeed = 0;
* var minSpeed = 0;
* var imgAssets;
* var frogXpos = 0;
* var frogYpos = 0;
* var frogXspeed = 5;
* var frogYspeed = 5;
* const FROG_SIZE = 40;
* var carXpos = 0;
* var carYpos = 0;
* var carXspeed = 5;
* var carYspeed = 5;
* const CAR_SIZE = 60;
* var carStart = true;
* var lives = 5;
* var level = 1;
* const UP_ARROW_KEY = 38;
* const DOWN_ARROW_KEY = 40;
* const LEFT_ARROW_KEY = 37;
* const RIGHT_ARROW_KEY = 39;
* var upArrowKeyPressed = false;
* var downArrowKeyPressed = false;
* var rightArrowKeyPressed = false;
* var leftArrowKeyPressed = false;
* var starting = true;
* var gameRun = true;
* var cars = [];
* var carTotal = 8;
* var img = new Image();
* var singleLoadImg = true;


**Array**
cars(old multiple objects for car info)

**Object**
carXpos, carYpos,
CAR_SIZE (const) carXspeed , carYspeed, minSpeed, MaxSpeed

**Events**
keydown // runs keyPressed function
keyup // runs keyPressed function

**Functions**
Mainloop // runs 60 times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display endgame score and username

playerMove

// if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

makeCar

// get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

drawCar

//forEach loop through cars array and draw using drawImg function

moveEnemies

//forEach loop through cars array moving changing x and y pos

// if car is out of bottom edge of canvas then move back to top and move down the screen again

// if touching player then set gamerun to false

colorRect

// draws rectangle gets x,y,w,h, color

drawImg

// draws car, frog or background get the img, x, y, w, h.

textRender

// draws text in top corners and end game text gets the text, c, x, y, font
