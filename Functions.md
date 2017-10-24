# Functions 

### Naming a Function
- A function must have each word separated by an underscore (this is known as snake case) 
 we do this so we can easily discern between variables and functions.
 
      public bool is_velocity_positive();

-  Functions (like variables) must have accurate naming (never something like 'foo()'). If you're function does more then one thing (which they shouldn't), then you must include it in the name:

       public void create_table_print_size();

   Take a look at the example above; what if it had just been:

       velocity();

   You see, this is very confusing because it could be a way to set the velocity, or a way to print what the velocity is.

### Function Layout 
Earlier it was mentioned that you shouldn't have more than one main operation in a function, because then it is not a function! It has more than one purpose. So, if you are looking at a function and seeing that it has more than one purpose, then you should break it into each respective function. 