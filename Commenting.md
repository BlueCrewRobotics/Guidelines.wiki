# Commenting

Commenting code is important, but you shouldn't bloat the source file with comments. 
Comments should be tasteful. These are some simple things to keep in mind when you go 
write a comment.


## Simple Don't Does

#### Verbose Functions Formatting
    /*************************************
         a function for string splicing
    *************************************/
I shouldn't have to say why this is wrong but I will; This is bad because 
it takes up space and distracts other programmers. Not to mention that it 
is a waste of time for you. It is much better to do this:

    // A function for string splicing

#### Restating a Function's or Variable's Purpose

Sometimes you might be compelled to to add comments in places it is not
needed. A time when this might happen is when declaring variables or
functions. 
Example:

    //Variable to define the width of the box
    int boxWidth;

This is silly and a waste of time because you are being redundant. It is 
obvious in your declaration what the variable is being used for, so why put the 
comment in? We will go more in depth of how to name variables and functions 
in each of their sections. 

#### Being Appropriate and Using Proper English

- It is imperative to use proper english when writing your comments so that there is no confusion in what you are trying to say. 
- It is also important to use clean language because our code is public, and can be viewed by anyone. Using inappropriate language can detract from our team's image.