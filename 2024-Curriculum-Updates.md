# Python Curriculum Updates

The Python Curriculum Update project will make important changes to the Python
lessons to make it easier to use, update and distribute Python lessons. 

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

# Restructure Directories and Update Names

Currently, each module is composed of subdirectories that have multiple programs:

```
$ tree Level0-Module0 
Level0-Module0
├── _01_drawing
│   ├── __init__.py
│   ├── _a_shapes_and_colors.py
│   ├── _b_logical_dot.py
│   ├── _c_tashe_me.py
│   ├── emoji.png
│   ├── emoji2.gif
│   ├── moustache1.gif
│   ├── moustache2.gif
│   └── moustache3.gif
├── _02_code_flow
│   ├── __init__.py
│   ├── _a_turtle_spiral.py
│   ├── _b_pentagon_crazy.py
│   └── _c_flaming_ninja_star.py
```

For instance `a_shapes_and_colors.py` and `_b_logical_dot.py` are seperate programs within the `_01_drawing` directory. 

For the directory reorganization we will use this conceptual heirarchy: 

* Level
	* Module
		* Lesson
			* Assignment