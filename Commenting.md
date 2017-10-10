# Commenting

Commenting code is important. But, you shouldn't bloat the source file with comments. 
comments should be tasteful. These are some simple things to keep in mind when you go 
write a comment.


## Simple Don't does

#### Verbose functions formatting
    /*************************************
         a function for string splicing
    *************************************/
I shouldn't have to say why this is wrong but I will; This is bad because 
it takes up space and distracts other programmers.Not to mention that it 
is a waste of time for you. It is much better to do this:

    // A function for string splicing


#### restating a function or variables purpose

Some times you might be compelled to to add comments in places it is not
needed. A time when this might happen is when declaring variables or
function. 
example:

    //Variable to define the width of the box
    int boxWidth;

This is silly and a waste of time because you are being redundant it is 
obvious in your declaration what the variable is used for, so why put the 
comment in? We will go more in depth of how to name variables and functions 
in each of there sections. 

#### Being appropriate and using proper english

- It is imperative to use proper english when writing your comments so that there is no confusion in what you are trying to say. 
- It is also important to use clean language because our code is public, and can be viewed by anyone and it is terrible for our teams image. 