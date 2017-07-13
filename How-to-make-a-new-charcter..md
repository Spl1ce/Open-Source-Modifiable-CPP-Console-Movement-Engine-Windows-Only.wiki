# Making your own characters.


## First, you need to make its X and Y coordinates:

##### Name this whatever you want, as long as you know what is X and what is Y

##### Be sure to place this outside of a function so it can be a global variable.

```
int testX = 5;

int testY = 5;
```


## Second, you need to make a movement engine:

##### I recommend putting this in a function for the next step.

##### Note, the Y is flipped so higher means further down.

##### You might need the width and height vars as they will tell if the player is out of bounds or not.

####### This is random code that I made as a movement engine. Yours may be completely different.

```
void moveTest(int(width), int(height)) {
	int iteration = 1;
	if (iteration = 1) {
		randomCharX = 5;
		randomCharY = 5;
		iteration = 2;
	}
	if (iteration = 2) {
		randomCharX = 6;
		randomCharY = 5;
		iteration = 3;
	}
	if (iteration = 3) {
		randomCharX = 6;
		randomCharY = 6;
		iteration = 4;
	}
	if (iteration = 4) {
		randomCharX = 5;
		randomCharY = 6;
		iteration = 1;
}
```

##### Keep in mind that this will only be executed every time the player presses a button if you follow the next step.


## Third, put this function in the events() function:

##### I recommend putting this with all the other move functions so everything moves changes positions before the render.

```
void events() {
	drawWorld(frameWidth, frameHeight, playerX, playerY, stoneX, stoneY);
	movePlayer(frameWidth, frameHeight);
	moveRandom();
	**moveTest(frameWidth, frameWidth);**
	drawWorld(frameWidth, frameHeight, playerX, playerY, stoneX, stoneY);
	movePlayer(frameWidth, frameHeight);
	moveStone(frameWidth, frameWidth);
	moveRandom();
	**moveTest(frameWidth, frameWidth);**

}
```


## Last, put your character in the drawPack() function:

##### Characters that come last are drawn on top.

##### Leave "h" there, that is for telling the function what line it is on. This will execute when "h" is equal to your characters Y.

##### The last comma is the symbol. It can be as many characters as you want but if it is more that 1, it will draw over the frame.

```
void drawPack() {
	drawChar(h, randomCharX, randomCharY, "?");
	drawChar(h, playerX, playerY, "#");
	drawChar(h, stoneX, stoneY, "$");
	**drawChar(h, testX, test, "T")**
}
```

