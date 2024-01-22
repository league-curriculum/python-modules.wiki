# Python Curriculum Updates

The Python Curriculum Update project will make important changes to the Python
lessons to make it easier to use, update and distribute Python lessons. 

An important goal of the following improvements is to make the lessons more
usable individually, and also to make them composable; we should be able to 
create a class by listing an order of lessons, then generating class web pages 
for that set of lessons. Additonally, with lesson metadata, we should be
able to include in classes lessons defined in other repositories, by referencing
the URL of the lesson's git repo. 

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


In this model, the lowest level program, like `a_shapes_and_colors.py` is an
assignment, and the containing directory, `_01_drawing` is a lesson. After
the reorganization, each lesson will have it's own directory, and modules will 
be broken in the directories as well. So the example above would look like: 


```
Level0
	Module0
		01_Drawing
			shapes_and_colors
				shapes_and_colors.py
			logical_dot
				logical_dot.py
			tash_me
				emoji.png
				emoji2.gif
				moustache1.gif
				moustache2.gif
				moustache3.gif
```

# Add Metadata

One of the goals for this curriculum update is to make individual lessons more
widely usable, so they can be recombined into classes, and so they are useful
in online editors like Replit that prefer to have only one executable per
project. Adding metadata solves these problems. 

Every lesson, the lowest level of directory, will have a  metadata file, 
`.assignment.yaml` that will hold important information about the lesson. 


```yaml
title: Shapes and Colors
description: Tell the turtle to draw circles and squares
lang: python 
image: example_image.png
```

There can be additional sections to aid in deploying to other services:

For trinket:

```yaml
trinket:
  type: python3
```

For Replit:
```yaml
replit:
  foo: bar 
```


# Other Improvements

* Remove all leading underscores from file and directory names.
* Remove letter prefixes from file names.  
* Remove all ``__main__`` guards from files.
* Remove all ``__init__.py`` files, unless the directory is actually a module. 











