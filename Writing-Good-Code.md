There's a difference between simply writing code and writing good code. As your sketches get longer, it will be tempting to simply copy and paste different pieces of code to reuse them. However, your code can soon become out of control and be hard to read or edit.

What you can do is **refactor** your code, which basically means revising it to be cleaner. Refactoring gets rid of what a lot of programmers call **code smells**, which are obvious areas of bad programming. Note that refactoring is simply a best practice. There's no real 'science' behind it. And code smells can't break your code or cause errors. However, editing complex, smelly code, can be a nuisance and cause you hours of trouble.

Here are some code smells in Arduino and how to fix them.

## Repeated Code

Let's say you want to blink 'SOS' in morse code with an led, which is 3 short blinks, 3 long blinks, then 3 short blinks. Here's a smelly way to do it:
```c++
int led = 13;

void setup() {
  pinMode(led, OUTPUT);     
}

void loop() {
  // Short blinks
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
  
  // long blinks
  digitalWrite(led, HIGH);   
  delay(1000);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(1000);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(1000);
  digitalWrite(led, LOW);
  delay(100);
  // Short blinks
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
  digitalWrite(led, HIGH);   
  delay(100);
  digitalWrite(led, LOW);
  delay(100);
}
```
This is horrible! Let's say you want to change how long the short blink lasts. You would have to change 12 lines of code, which leaves a lot of room for errors.

Let's fix it up a bit. The general ways to do this are to see places where your code can be condensed into either loops or functions. This way, if you need to make a change, it can happen once. Here's a good fix:
```c++
int led = 13;

void setup() {
  pinMode(led, OUTPUT);     
}

void loop() {
  blinkS();
  blinkO();
  blinkS();
}

void blinkS() {
  for (int i = 0; i < 3; i++) {
    blinkForTime(100, 100);
  } 
}

void blinkO() {
  for (int i = 0; i < 3; i++) {
    blinkForTime(1000, 100);
  } 
}

void blinkForTime(int timeOn, int timeOff) {
  digitalWrite(led, HIGH);   
  delay(timeOn);
  digitalWrite(led, LOW);
  delay(timeOff);
}
```
That's a little better. And note that we now even have a function for blinking! If we wanted to send other letters, it would be easy to extend our existing blinking code to new functionality. That's one of the beauties of getting rid of repeated code.

## Long Functions

This is similar to repeated code, but you can still have a long function without repetition. Long functions are smelly because they can get very confusing and hard to follow. Here's a function that I sadly wrote for one of my ECE 110L demos back in the day, when our theme was Star Wars:

```c++
void move1(){
 boolean ll = IRread(7);
 boolean lm = IRread(6);
 boolean rm = IRread(5);
 boolean rr = IRread(4);
 
 
 if((!ll)&&(lm)&&(rm)&&(!rr)){
  servoLeft.writeMicroseconds(1700);//move forward   
  servoRight.writeMicroseconds(1300);
 } else if((!ll)&&(!lm)&&(!rm)&&(rr)){
  servoLeft.writeMicroseconds(1700);//rotate right   
  servoRight.writeMicroseconds(1700);
 }
  else if((!ll)&&(!lm)&&(rm)&&(rr)){
  servoLeft.writeMicroseconds(1700); //turn right   
  servoRight.writeMicroseconds(1500);
 } else if((ll)&&(!lm)&&(rm)&&(rr)){
  servoLeft.writeMicroseconds(1700); //curve right   
  servoRight.writeMicroseconds(1400);
 } else if((ll)&&(lm)&&(!rm)&&(rr)){
  servoLeft.writeMicroseconds(1600); //curve left
  servoRight.writeMicroseconds(1300);
 } else if((ll)&&(lm)&&(!rm)&&(!rr)){
  servoLeft.writeMicroseconds(1500); //turn left
  servoRight.writeMicroseconds(1300);
 }else if((ll)&&(!lm)&&(!rm)&&(!rr)){
  servoLeft.writeMicroseconds(1300); //rotate left
  servoRight.writeMicroseconds(1300);
 }
 else{
  servoLeft.writeMicroseconds(1700); //keep moving
  servoRight.writeMicroseconds(1300);
 }
 if(ll&&lm&&rm&&rr){
   newHash = true;
  if(newHash==true && oldHash == false){
	hashCount++;
	oldHash = true;
  }
 
 }else{
   oldHash = false;
   newHash = false;
 }
 newState = hallRead();
// Serial.println(newState);
 if(hallState!=newState){
   hallNum++;
   if(hallNum==1){
	deathStar = hashCount;
	digitalWrite(ledPin, LOW);
        ledLight();
   }
    
  }
  Serial.print("hashCount=");
  Serial.print(hashCount);
  Serial.print("  DeathStar Number =");
  Serial.println(deathStar);
}
```
This function is doing a lot more than just moving. Actually, looking back, it's hard to really tell what it's doing. Part of it seems seems to be writing servos and part seems to be detecting hall state. Let's clean it up a bit and make it more readable.
```c++
void move1(){
 boolean ll = IRread(7);
 boolean lm = IRread(6);
 boolean rm = IRread(5);
 boolean rr = IRread(4);
 
 moveInPath(ll, lm, rm, rr);
 
 detectHashMark(ll, lm, rm, rr);

 detectDeathStarMagnet();
 
 printState();
}

void moveInPath(boolean ll, boolean lm, boolean rm, boolean rr) {
 if((!ll)&&(lm)&&(rm)&&(!rr)){
  servoLeft.writeMicroseconds(1700);//move forward   
  servoRight.writeMicroseconds(1300);
 } else if((!ll)&&(!lm)&&(!rm)&&(rr)){
  servoLeft.writeMicroseconds(1700);//rotate right   
  servoRight.writeMicroseconds(1700);
 }
  else if((!ll)&&(!lm)&&(rm)&&(rr)){
  servoLeft.writeMicroseconds(1700); //turn right   
  servoRight.writeMicroseconds(1500);
 } else if((ll)&&(!lm)&&(rm)&&(rr)){
  servoLeft.writeMicroseconds(1700); //curve right   
  servoRight.writeMicroseconds(1400);
 } else if((ll)&&(lm)&&(!rm)&&(rr)){
  servoLeft.writeMicroseconds(1600); //curve left
  servoRight.writeMicroseconds(1300);
 } else if((ll)&&(lm)&&(!rm)&&(!rr)){
  servoLeft.writeMicroseconds(1500); //turn left
  servoRight.writeMicroseconds(1300);
 }else if((ll)&&(!lm)&&(!rm)&&(!rr)){
  servoLeft.writeMicroseconds(1300); //rotate left
  servoRight.writeMicroseconds(1300);
 }
 else{
  servoLeft.writeMicroseconds(1700); //keep moving
  servoRight.writeMicroseconds(1300);
 }
}

void detectHashMark(boolean ll, boolean lm, boolean rm, boolean rr) {
 if(ll&&lm&&rm&&rr){
   newHash = true;
   if(newHash==true && oldHash == false){
	hashCount++;
	oldHash = true;
  }
 } else{
   oldHash = false;
   newHash = false;
 }
}

void detectDeathStarMagnet() {
  newState = hallRead();

 if(hallState!=newState){
   hallNum++;
   if(hallNum==1){
	deathStar = hashCount;
	digitalWrite(ledPin, LOW);
        ledLight();
   }
    
  } 
}

void printState() {
  Serial.print("hashCount=");
  Serial.print(hashCount);
  Serial.print("  DeathStar Number =");
  Serial.println(deathStar); 
}
```
So this is a little better. Now we can see the basic parts of the function. ``move1`` first moves along the path, then it looks for a hashmark, then detects for the deathstar using the hall effect sensor, and then prints out the state. Now we can see that this function is actually used as a continuous motion and sensing function. In our year's challenge, we had to detect the deathstar along a path. If someone were to look at the code now and want to edit it, they could see that! This is great for when you write code individually and your partner has to change it.

The added benefit to breaking up the functions is now we can isolate different parts of code. If our hall effect sensor isn't working, we don't have to change the whole ``move1`` function. We can just edit the ``detectDeathStarMagnet()`` function and change it to read in a compass module.

## Bad Naming
You could also see in my previous code that some parts are still difficult to understand because you don't know what they mean. For example, whats ``ll`` and ``lr``? What does ``move1`` even mean? Is there a ``move2``?? When writing code, it's tempting to use short variables, but it's worth the effort to make descriptive variable and function names. This way, you can understand the code you wrote while you were delirious at 12am the night before your demo. Let's see some cleaned up code.
```c++
void findDeathStar(){
 boolean farleftQTI = IRread(7);
 boolean middleLeftQTI = IRread(6);
 boolean middleRightQTI = IRread(5);
 boolean farRightQTI = IRread(4);
 
 moveInPath(farleftQTI, middleLeftQTI, middleRightQTI, farRightQTI);
 
 detectHashMark(farleftQTI, middleLeftQTI, middleRightQTI, farRightQTI);

 detectDeathStarMagnet();
 
 printState();
}
```
Ah, so those boolean values represent the QTI's on the bot! I used 4 QTI's and gave them a short name, but that was hard to understand. And, I renamed the function. Now we know for sure this function should be called in a loop to find the death star over and over. Before, I also gave descriptive function names to the functions called in ``findDeathStar`` so you can almost read it as natural language now.

## No Comments
Code doesn't make a whole lot of sense without comments, so use them! Comments are great for documenting your code so that you don't even have to read through dense lines to figure out what a function is doing or why it's doing it. Let's clean up my code again with some comments.
```c++
/**
moveAndDetect should be called in a loop to detect the deathstar.
It first line follows, then looks for a hash. The hash tells us 
when we pass a planet.
Then it tries to tell if the planet we pass is the deathstar using
its magnet.
Finally we print out the current state for debugging purposes
*/
void moveAndDetect(){
 // read current qti states
 boolean farleftQTI = IRread(7);
 boolean middleLeftQTI = IRread(6);
 boolean middleRightQTI = IRread(5);
 boolean farRightQTI = IRread(4);
 
 moveInPath(farleftQTI, middleLeftQTI, middleRightQTI, farRightQTI);
 
 detectHashMark(farleftQTI, middleLeftQTI, middleRightQTI, farRightQTI);

 detectDeathStarMagnet();
 
 printState();
}

/**
moveInPath does simple line following.
It reads in 4 QTIs and from there determines if the bot wants
to turn or go straight.
It takes in the 4 QTI states as boolean parameters
*/
void moveInPath(boolean ll, boolean lm, boolean rm, boolean rr) {
 // line following code
 // ...
}

/**
detectHashMark looks for the long hash mark. We can tell if it's
a hashmark by seeing if all sensors read black.
*/
void detectHashMark(boolean ll, boolean lm, boolean rm, boolean rr) {
 if(ll&&lm&&rm&&rr){
   newHash = true;
   // if we previously read not a hash and now read a hash, we have
   // just driven onto a hashmark
   if(newHash==true && oldHash == false){
	hashCount++;
	oldHash = true;
  }
 } else{s
   oldHash = false;
   newHash = false;
 }
}

/**
to detect the deathstar, we read from a hall effect sensor.
This sensor flips states, so to find the death star we need
to see when the previous hall state is different from the current
*/
void detectDeathStarMagnet() {
  newState = hallRead();
  // if the hall state has changed
 if(hallState!=newState){
   hallNum++;
   if(hallNum==1){
	deathStar = hashCount;
	digitalWrite(ledPin, LOW);
        // turn on the led when we found it
        ledLight();
   }
    
  } 
}

/**
Prints useful debugging statements for us
*/
void printState() {
  Serial.print("hashCount=");
  Serial.print(hashCount);
  Serial.print("  DeathStar Number =");
  Serial.println(deathStar); 
}
```

## Magic Numbers
Often times in your code you will have constant values. These are unchanging variables like your QTI threshold or perhaps your pin numbers. These are fine to use a few times, but if you're using a variable a lot all over your sketch, it's going to be pretty hard to change. And, if you miss changing one, then you could mess up your circuit. Wouldn't it be better to have the variable at the top of the code so you can freely change it just one time?

I realized in my code that I use the pins for the QTI sensors everywhere. If I need to change all the pins around, I would have to find each instance of the pin number and change it. It may be very hard to spot the area if I miss changing a pin. Let's see the revised code
```c++
const int farLeftQTIPin = 7;
const int middleLeftQTIPin = 6;
const int middleRightQTIPin = 5;
const int farRightQTIPin = 4;

void moveAndDetect(){
 // read current qti states
 boolean farleftQTIState = IRread(farLeftQTIPin);
 boolean middleLeftQTIState = IRread(middleLeftQTIPin);
 boolean middleRightQTIState = IRread(middleRightQTIPin);
 boolean farRightQTIState = IRread(farRightQTIPin);
 
 moveInPath(farleftQTIState, middleLeftQTIState, middleRightQTIState, farRightQTIState);
 
 detectHashMark(farleftQTIState, middleLeftQTIState, middleRightQTIState, farRightQTIState);

 detectDeathStarMagnet();
 
 printState();
}
```
I declared some variables as ``const`` because I know they won't change. Now I can access ``farLeftQTIPin`` and the others in any part of my code and be confident it's the right one