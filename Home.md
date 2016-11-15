# ECE 110 Codebook

This wiki is intended to help the students in ECE 110L get used to writing code for the Arduino. Since the only prerequisite is EGR 103, it is not assumed that you have much in-depth coding experience. Hopefully, this guide can assist you in learning the basics

## The Language

The Arduino language is actually based on C/C++. This is a low level programming language that is often used for embedded systems (think robots). The good news is you'll get experience with C before ECE250, but the bad news is this is a lot different than MATLAB or even Java. Here are some features of C that are worth noting:

* It's **typed** - Unlike MATLAB where every variable can be seen as a matrix, variables in C have specific types. Some of these types are:
    + ``int`` - an integer like -1, 0, or 3
    + ``float`` - a number with decimal values like 1.345
    + ``int[]`` - an array of ``int``s like [1,2,3,4]
    + ``long`` - a really big integer (64 bits)
    + ``bool`` - a boolean value, either ``true`` or ``false``
And, when you create a variable you have to declare the type like so:
```c++
int x = 3;
```
* It's **compiled** - With MATLAB, you can execute lines one at a time, but in C, you have to write the whole program before you execute it. The program is first 'compiled' down to machine code and then it can be run

#### Anatomy of a Sketch

A **sketch** is the basic file you run, like a MATLAB .m file. Let's take a look at an example one.

```c++
/*
  This is a long comment. It's not run as code.
  You can start it with /* and end it with the reverse
 */
 
// This is an inline comment. You can add it to the end of any line

int led = 13; // This is a global variable because it exists outside of a function
              // Note that you have to declare the variable called 'led' as
              // an 'int' before you use it
              // Also note that every line in C/C++ has to end in a semi colon!

/*
This is the setup function. It's required by every Arduino sketch.
When the Arduino runs the sketch, this function is called once
to setup the board
*/
void setup() {                
  pinMode(led, OUTPUT); // This is a setup function to declare the led pin 13
                        // as an output pin. This function is built-in
}

/*
This is the loop function. It's also required by every Arduino sketch.
The difference between this and setup is this function is called over
and over again until you turn off the Arduino. In this example loop
function, we are simply turning an led on an off over and over
*/
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
                             // It's important to note that in Arduino, HIGH == 1 == true
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
                             // It's important to note that in Arduino, LOW == 0 == false
  delay(1000);               // wait for a second
}
```

There's a lot going on in this sketch so let's break some things down and fill some things in.

#### Built in commands

Arduino has a set of built in I/O functions to control your board. Here are a few important ones
* ``pinMode(pin_number, INPUT/OUTPUT)`` - This function is used to set an I/O pin as either an Input or Output pin. An Output pin means that you will be applying voltage to it and an Input pin means you will be reading voltage from it.
* ``digitalWrite(pin_number, HIGH/LOW)`` - This function writes a *digital* value (on or off) to an I/O pin. Before you use it, however, you must declare the pin as an output pin, since you're writing to it.
* ``digitalRead(pin_number)`` - This is the opposite of digitalWrite, since it reads in a voltage rather than applying one. It only reads in either HIGH or LOW This is useful for knowing, say, if a button has been pressed or not.
* ``delay(time)`` - This function stops the Arduino from running for a specified period of time, in milliseconds.
* ``analogRead(pin_number)`` - This is like digitalRead, but instead of reading in HIGH or LOW it can read in a range of voltage values

#### Custom functions

In the previous code, you saw 2 examples of declaring functions (``void loop() {}``) and a few examples of calling functions (``pinMode(led, OUTPUT)``). These are built into the Arduino language already, but you can actually write your own. Let's say we want to have a function that returns the maximum of two integers, x and y. We could declare this function as so:
```c++
int getMax(int x, int y) {
    if (x > y) {
        return x;
    } else {
        return y;
    }
}
```
In the first line, we declared the function. The first part of the line specifies the return type, in this case an ``int``. In the case of the ``loop()`` function, it doesn't return anything, so we say it returns ``void``. In the next part of the line, we give the name of the function, ``getMax``. Then, we specify it's parameters and their types. Within the function, we must return a value, using the return keyword. To use this function, we could just write
```c++
int max = getMax(5,10);
```
You can add these functions anywhere in your sketch. Since C++ is compiled, you don't have to worry about declaring a function after you use it.
