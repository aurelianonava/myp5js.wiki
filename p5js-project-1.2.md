---
title: p5js-1.2 - The Canvas, Our Playground
date: 2016-05-27 09:10:17
tags:
-----

**Goal(s):**

1. Create an Empty Canvas.
2. Create external JavaScript file and link to it from index.html
3. Change the default size of canvas to 600 x 600 pixels.
    1. What is the default size of canvas? 
        1. see: [```function setup() {}```](http://p5js.org/reference/#/p5/setup)
4. Draw an ellipse inside the `draw()` function.
`ellipse()` requires four parameters: x position, y position, width and height.
5. Fill the ellipse with a shade of gray. 
    1. Color: gray color spectrum is from 0 to 255
        1. Fill ellipse with color  
        2. 0 = black; 125 = gray; 255 = white
6. Mixing colors. How to play for more colors.
    1. Mixing red, green and blue, we can create thounsands of colors.
        1. `fill(r, g , b);` is our mixing bucket. 
        2. As with the gray scald, each `prameter` ranges from 0-255.
    
**Path/Journey:** What we have to do to reach the goal.
    
**Destination/Discoveries:** What did we learn along the way that can also be the starting point for another project?

**Standard(s)** [Project leraning standard(s)](aurelianonava.github.io/myp5js/wiki/math-standards) 
[aurelianonava.github.io/myp5js/wiki/math-standards][1]   


 
| Tool Chest | Tools  |   Beyond |
| ------ |:-----:|------:|
| [p5js site](p5js.org) | [```function setup() {}```](http://p5js.org/reference/#/p5/setup) | Use other functions to modify the points |
|  | [```function draw() { } ```](http://p5js.org/reference/#/p5/draw) |  | 
|     | ..... |  |


External JavaScript file should have:

```
function setup() {
  // setup code goes here...runs one time
}

function draw() {
  // drawing code goes here...runs 60 times per second.
  // Think of what this function does as a flip book**. 
}
```
*[flip book](https://www.youtube.com/watch?v=8iwhu0nUtdo)

[```function setup() {}```](http://p5js.org/reference/#/p5/setup)


<center>
  
  <h3>p5js: Sarting Template</h3>
  <a class="jsbin-embed" href="http://jsbin.com/gasokab/embed?html,js,output&height=500px&width=900px">JS Bin on jsbin.com</a><script src="http://static.jsbin.com/js/embed.min.js?3.35.12"></script>
 
</center>

After finishing with part 5 of instructions, you should have:
![Ellipse filled with color](https://raw.githubusercontent.com/wiki/aurelianonava/aurelianonava.github.io/img/ellipse-01.png)


### To include: 
1. Better alignment with standards met by project.
2. Project Rubric
3. Create teacher instructinos README.md file.
4. Instructions to creating a Gist and publish to [bl.ocks.org](http://bl.ocks.org) 


[1]: aurelianonava.github.io/myp5js/wiki/math-standards


