# kalvium-tmp
```
// Variables
var playerPaddle, computerPaddle, ball;
var playerScore = 0;
var computerScore = 0;
var lives = 3;
var topEdge, bottomEdge;

function setup() {
  //createCanvas(400, 400);
  
  // Player paddle (left)
  playerPaddle = createSprite(30, 200, 10, 60);
  
  // Computer paddle (right)
  computerPaddle = createSprite(370, 200, 10, 60);
  
  // Ball
  ball = createSprite(200, 200, 10, 10);
  ball.setVelocity(5, 3);
  
  // Top and bottom walls
  topEdge = createSprite(200, 0, 400, 10);
  topEdge.visible = false;
  bottomEdge = createSprite(200, 400, 400, 10);
  bottomEdge.visible = false;
}

function draw() {
  background("black");
  
  // Draw center line
  stroke("white");
  line(width/2, 0, width/2, height);
  
  // PLAYER CONTROLS (use UP/DOWN keys)
  if (keyDown("UP")) {
    playerPaddle.y -= 5;
  }
  if (keyDown("DOWN")) {
    playerPaddle.y += 5;
  }
  
  // COMPUTER AI (follows the ball, but only a little slower so player has a chance)
  if (ball.y > computerPaddle.y) {
    computerPaddle.y += 4;
  }
  if (ball.y < computerPaddle.y) {
    computerPaddle.y -= 4;
  }
  
  // Ball bounces
  ball.bounceOff(playerPaddle);
  ball.bounceOff(computerPaddle);
  ball.bounceOff(topEdge);
  ball.bounceOff(bottomEdge);
  
  // Scoring
  if (ball.x < 0) {
    computerScore += 1;
    lives -= 1;
    resetBall();
  }
  if (ball.x > width) {
    playerScore += 1;
    resetBall();
  }
  
  // Draw sprites
  drawSprites();
  
  // Scoreboard
  fill("white");
  textSize(16);
  text("Player: " + playerScore, 50, 20);
  text("Computer: " + computerScore, 250, 20);
  text("Lives: " + lives, 170, 380);
  
  // Game over
  if (lives <= 0) {
    textSize(24);
    text("GAME OVER!", 130, 200);
    noLoop();
  }
}

function resetBall() {
  ball.x = 200;
  ball.y = 200;
  ball.setVelocity(random([-5, 5]), random(-3, 3));
}
```
