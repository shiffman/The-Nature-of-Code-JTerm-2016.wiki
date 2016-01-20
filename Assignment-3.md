## Reading
1. Chapter 10: Getting Started with p5.js
2. [Transformations tutorial by Gene Kogan](http://www.genekogan.com/code/p5js-transformations/)

## Videos
   * [Youtube Video Lessons](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA). 
      * [2.3: JS objects](https://www.youtube.com/watch?v=-e5h4IGKZRY&index=7&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
      * [6.4: Object "constructor" function](https://www.youtube.com/watch?v=F3GeM_KrGjI&index=23&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
      * [6.7: Clicking on objects](https://www.youtube.com/watch?v=DEHsr4XicN8&index=26&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
      * [6.9: Object communication part 1](https://www.youtube.com/watch?v=uAfw-ko3kB8&index=28&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
      * [6.10: Object communication part 2](https://www.youtube.com/watch?v=GY-c2HO2liA&index=29&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)

## Example Code
* In class examples
  * [Transformations example](http://p5ide.herokuapp.com/editor#?sketch=568e90772becba03000a8b05)
  * [Simple harmonic motion example](http://p5ide.herokuapp.com/editor#?sketch=568e88e02becba03000a8a90)
  * [Bouncer1: no object](http://p5ide.herokuapp.com/editor#?sketch=568e9c592becba03000a8b60)
  * [Bouncer2: object literal](http://p5ide.herokuapp.com/editor#?sketch=568e9d0b2becba03000a8b80)
  * [Bouncer3: with constructor function](http://p5ide.herokuapp.com/editor#?sketch=568ea59d2becba03000a8bf4)
* More examples
  * [All code from the video tutorials](https://github.com/shiffman/Video-Lesson-Materials/tree/master/code_p5.js)
  * [Example code from GSWP5 book](https://github.com/lmccart/gswp5.js-code)
  * [Object examples](https://github.com/shiffman/The-Nature-of-Code-JTerm-2016/tree/master/05_objects)

## Coding
1. Design a sketch in an object-oriented fashion.  Try to eliminate code from `setup()` and `draw()`) except for the core requirements (`createCanvas()`, `background()`, etc.) and calls to objects.  Your object can be anything but one thing you might consider is building a [particle system](http://en.wikipedia.org/wiki/Particle_system).  A particle system can be used to simulate: rain, snow, fireworks, explosions, smoke, etc.  For this first step, you would create a single `Particle` object or maybe two on the screen using separate variables.  Here are some steps you can follow: (don't need to do all of them!)
   1. Make a sketch with a single shape moving around the screen.
   2. Group the variables together in an object literal.
   3. Put one or more functions (don't forget to refer to those variables with `this`!)
   4. Move the code for making the object into a constructor function.   
   5. See if you can make two objects from the constructor function. How can they be different?
2. In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);
  
  // Two objects of the same type
  apple1.chop();
  apple2.chop();

  // Another object of a different type
  orange.peel();

  // etc.
}
```
## Blog post
1. Document the process of creating your homework in a blog post.  What were you inspired by? What pitfalls did you run into?  What could you not figure out how to do?  What are your next steps?
2. If you are embedding code, consider using [a github gist](http://gist.github.com).
3. Consider incorporating more media into your blog posts, links to things that inspire you, images, embedded videos, etc.
4. Contribute any questions below.

### Questions
* your question

## Sketch and blog links
* Aadi: [Cannon Game](http://p5ide.herokuapp.com/view/568ee5262becba03000a8c30), [Blog Post] (http://aj1566.nyuad.im/blog/2016/01/08/homework-3/)
* Rami: [Boat game] (http://p5ide.herokuapp.com/view/568f4c5052187803006890a1), [Blog Post] (http://rha257.nyuad.im/blog/index.php/2016/01/08/homework-3/)
* Lucas: [Solar System](http://p5ide.herokuapp.com/view/568edeaa2becba03000a8c25), [Blog Post](http://lf1345.nyuad.im/blog/2016/01/07/constructing-the-solar-system/)
* Tarmo: [Snowfall] (http://p5ide.herokuapp.com/view/568ecae92becba03000a8c1a) [Blog Post] (http://tk1578.nyuad.im/blog/2016/01/08/homework-4-blog-post/)
* Christos: [Super Nova] (http://p5ide.herokuapp.com/view/568f19d9521878030068908d), [Blog Post] (http://cz930.nyuad.im/blog/2016/01/08/part-iii-apocalypse/)
* Tanya: [Red Blood Cells floating through Plasma] (http://p5ide.herokuapp.com/view/568fad742cb2140300c7519c), [Blog Post] (http://tb1561.nyuad.im/blog/2016/01/08/assignment-three-a-visual-depiction-of-red-blood-cells-flowing-through-a-plasma-stream/)
* Mounir: [Fractal Fireworks] (http://p5ide.herokuapp.com/view/568f40535218780300689097), [Blog Post] (http://mke255.nyuad.im/blog/2016/01/08/fractal-fireworks/)
* David: [The NYU Flow] (http://p5ide.herokuapp.com/view/568fbe202cb2140300c751b9), [Blog Post] ( http://sa3904.nyuad.im/blog2/2016/01/19/finally-oop/)
* Shantanu: [Fireworks] (http://p5ide.herokuapp.com/view/568fd5242cb2140300c751cb), [Blog Post](http://sb5455.nyuad.im/blog/2016/01/08/assignment-3-boom/)
* Jin: [Random Pattern] (http://p5ide.herokuapp.com/view/568ef2745218780300689067) [Blog Post](http://js8544.nyuad.im/blog/2016/01/08/keep-working/)
* Himal: [Bouncing balls with Collisions (Incomplete)] (http://p5ide.herokuapp.com/view/568fb8022cb2140300c751ac)
* Gene: [Moving Particles] (http://p5ide.herokuapp.com/view/568fb2792cb2140300c751a8), [Blog Post] (http://ec2911.nyuad.im/blog/2016/01/08/assignment-3-particles/)
* Chandan:[My animation] (http://p5ide.herokuapp.com/editor#?sketch=568f8e6f2cb2140300c7516b), [Blog Post]                 (http://ckm303.nyuad.im/blog/?p=9)