***This is a crash course in Java, teaching you just enough of the basics to program the robot.  Go ahead and open up your code editor of choice and get started. Note: these are simplified lessons. [Here](https://www.tutorialspoint.com/java/java_basic_syntax.htm) are advanced ones.***

# Programming in General

**Comments**
Comments are notes in the code and they are ignored by the computer.  

    //This is a single-line comment
    //This is also a single-line comment

    /** This
    is a
    multi-line
    comment
    **/

To program one uses **functions** and **variables** to make a computer do computations.  

***Sometimes they're simple operations:***

    System.out.println( "Hello World." );
    //This makes the system print out a line of text
***or***

    System.out.println( 8 + 9 );
    //This prints out the number 17

`System.out.println();` is a function that makes the system print out a line of text, whatever you put into the parentheses.

***Variables look like this:***

    int myNumber = 98;
    boolean myBool = true;
    double myNumber0 = 45.65;

Variables store information.  An `int` type variable stores an integer.  A `boolean` type variable holds a `true` or `false`. A `double` can hold numbers with decimals in them.

***You can use variables in functions***

    int myNumber = 8 * 7;
    System.out.println( myNumber );
    //this prints out the number 56

    String myWord = "Hello Programmer";
    System.out.println( myWord );
    //this prints out the text Hello Programmer
    //the double quotes indicate a word, called a string in programming

# Java Classes
In Java, each file of code we write makes a class.  The filename is the class name. Uppercase the first letter, then uppercase the first letter of each word that follows. No spaces.

    public class MyClassIsRightHere {
        public static void main(){
            System.out.println("I am function.");
        }
    }

In a class we make functions and variables.  We make functions by filling them with other functions and variables.  We can make functions that give us back data and then put that into functions again.