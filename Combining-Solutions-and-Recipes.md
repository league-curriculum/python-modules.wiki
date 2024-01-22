
# Combine Solutions and Recipes

Currently, the solutions for the recipes are stored in the `solutions` branch of
the `python-modules` repo. In the update, the recipes will be generated from
the solutions. 

All updates and development should be done  from the solution, with lines
that should be removed to create a recipe marked with a trailing ';'. If the line
ends in a ':', or has any other syntax that prevents ending with a ';', end the line 
with '#;'

Here is an example part of a solution

```python 
    # Now put the forward and left/right code into a for loop to repeat 4 times.
    # Did your Robot draw a square?
    for i in range(4): #;
        myTurtle.forward(100);
        myTurtle.right(90);
```

When the lesson is copied into a module repo, these lines will be removed: 

```python 
    # Now put the forward and left/right code into a for loop to repeat 4 times.
    # Did your Robot draw a square?
```

