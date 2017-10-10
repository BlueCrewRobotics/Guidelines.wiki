# Functions 

### Naming a function
- A function must have each word separated by an underscore (this is known as snake case) 
 we do this so we can easily discern between variables and functions.
 
      public bool is_velocity_positive();

-  Functions (like variables) must have accurate naming (never something like foo()) and 
 if you're function does more then one thing (which they shouldn't) then you must include it in the name:

       public void create_table_print_size();

 - Take a look at the example above, what if it had just been:

       velocity();

   You see, this is very confusing because it could be a way to set the velocity, or a way to print what the veo

### Function layout 
Earlier it was mentioned that you shouldn't have more then one functionality in a function, because then its not _a_ function! it has two purposes. So, if you are looking at a function and seeing that it has two purposes then break it into two functions. 