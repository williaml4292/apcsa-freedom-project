# Tool Learning Log

## Tool: **Unreal Engine** (and C++ I guess)

## Project: **3D PVE RPG**


### 10/19/26:
* Found some tutorials for C++ online.
* [https://www.coursera.org/specializations/cplusplusunrealgamedevelopment](https://www.coursera.org/specializations/cplusplusunrealgamedevelopment)
* [https://www.codecademy.com/learn/learn-c-plus-plus](https://www.codecademy.com/learn/learn-c-plus-plus)

* Can probably learn C++ at school and tinker with Unreal at home.
---
### 10/23/26:
* The first link requires a subscription after 7 days.
* Codecademy has free lessons.

C++ is a general-purpose coding language that can be used anywhere.
It has the standard way of running--top to bottom.

* File naming: fileName.cpp
  * .cpp = C Plus Plus
* File Structure:
  * 1) Include libraries
    2) main function
    3) Beginning of main function
    4) code
    5) End of main function.
`std::cout << "Hello World!\n";`
* `std::cout` stands for **c**haracter **out**put stream (called see-out)
  * `<<` comes after it.
  * Things in the quotes are being output.
  * \n is new line.
  * ; = end of statement.
``` C++
#include <iostream>

int main() {
  std::cout << "String\n";
}
```
It doesn't have to be a string, it can also be emojis and other characters.
Like 🚙💨 works.
### 10/24/26
* Spent an entire 2 hours figuring out how to download unreal engine.
  * There's like 5 steps and a bug that makes it so that the download button is grayed out.
    * Found out that you also have to download twin motion to have unreal be downloadable (a visualization tool that wasn't even included in the steps).
* Official Unreal Documentation: [https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-documentation](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-documentation).

Takes an entire hour to install after figuring out the steps.

### 10/25/26
* When in the editor, use wasd to move around and q and e to fly.
* R = Scale (changing the length and width
* E = Rotate along 3 different axes.
* W = Move (press w to get the interface for moving stuff.
* In the bottom left corner, there's a content drawer where you move in parts to the level.
* Details panel on the right side of the screen (after clicking a block) allows you to set the properties of an object.
* The outlier panel displays all blocks currently on the level.
* You can double click the object's picture to edit its color and physical properties (basically everything with a picture can be double clicked to change properties).
  * Base color = Color
  * Metallic = How well light reflects on it
  * Roughness = How well other objects are reflected on it. (0 = you can see what is currently facing the object).
* Holding L and clicking adds a light that is visible for both you and the player (the player doesn't see the lightbulb, they just see a patch of light).
* Holding ctrl l and moving your mouse changes the angle of the sun.
### 11/2/26
* return 0
  * The return statement is used to end a function. Returning a value indicates to the system that the code was executed successfully.
  * This part is optional.
* C++ ignores whitespace with a small exception with if statements.
  
* The 4 steps in C++
  * Code
  * Save
  * Compile
  * Execute
* To compile a file, use g++ fileName.cpp
  * It creates a machine code file called a.out
  * You can also use g++ fileName.cpp -o newFileName
    * This names the machine code filed created as newFileName
* To execute a file, use ./machineCodeFile (which is a.out unless you rename it)
### 11/3/26
* After clicking on an object, you can directly enable the physics and gravity for it.
* Also allows you to edit the mass of an object (click the checkbox).
* There's also
  * Linear Damping -- a property that slows down an object's movement over time.
  * Angular Damping -- a property that slows down an object's rotation over time.

There's tools for animating characters but it doesn't show them in the tutorial.

* The Sequencer Tool
  * Used for cinematics and cutscenes.
 
* Blueprints
  * Unreal's visual scripting language (use it alongside C++).
    * Allows logic and managing events.
    * Blueprints can be accessed in the content drawer.
    * After making a blueprint, you have to set the "Trigger" to be that blueprint (took way too long to figure this out).
### 11/4/26
(I forgot to add this so I'll add this now.)  
Comments in C++: same as every other coding language.  
Types in C++
* int -- integer numbers
* double -- floating point numbers
* char -- character
* string -- sequence of characters
* bool -- stores true or false.
  
Variable declaration and initialization are the same as Java:  
type name = value;

Single equal signs are "ASSIGN" not "EQUAL".

### 11/16/26
* Arithmetic Operators are the same as other languages.
* std::cout << varName << "\n"
  * Better than concatenation as it uses less memory and avoids segmentation faults (core dumped).
  * Basically with couts, always use << instead of +.
* `>>`
  * get from
* cin
  * Standard Input Stream
  * Pronounced "see-in" for character input.
* std::cin >> varName;
  * Passes in the (user) input into varName.
* std::string message = "text";
  * Creating a string variable called message.
  * Just string message = text; doesn't work.
* const type varName = value;
  * Can't be changed later on; stays constant and unmodifiable.
* Type conversion
  * (type) value
    * Convert value to type.
    * Going from double to int just removes the decimals without any rounding done (truncated).
* If statements are the same as any other language.
* Relational operators are the same as in any other language.

Switch Statements.
``` C++
switch (var){
   case value:
      code
      break;
   case value2:
      code 
      break;
   default:
      code
      break;
}

```
--> Add explanation later.
### 11/20/26
* Templates
  * To create a project from a template,
    * Start unreal's launcher (before entering any games) or in the main editor menu, file > new project (when in you're already in a game, top left).
   
* Samples
  * Basically just showcases more of unreal.
  * Launcher > samples
    
* ctrl hold lmb after clicking on an object moves it up and down (why would you use this).
* ctrl hold rmb after clicking on an object moves it left and right (why would you use this).

* To get back to the launcher, you have to close the editor and reopen it.
* Many more tutorials in the launcher itself (under resources and community).

* For some reason, both spaces and dashes are not allowed in the name of a project.
* Unreal gives a few base templates when creating a project, including top-down, first person, and third person.
* ...It takes 5 minutes to make a project (like after putting in a projectName, you have to wait 5 minutes for it to finish creating).
* After loading, it briefly takes up an insane amount of memory/cpu (like 96%) so it might be difficult to run with too many assets with a bad computer.
  * Drops to 40% cpu and 70% memory later and the character moves smoothly.
* Lights look really bad if used inproperly.
* The third person template is really good for what I want to make.

* Fabs (things created by other users) can be added to a project in the _epic games launcher_ (there's a rotation of free fabs every 2 weeks so just grab them).
* They're separate in the content drawer but don't function properly without proper blueprinting.
* Threw a bunch of stone golems down but they don't do anything (other than the one that's just an animation, that one just repeats the animation over and over).
* To have a proper enemy, you probably chain together several animations.
### 11/23/26
Explanation of switch Statements:

``` C++
switch (var){
   case value:
      code
      break;
   case value2:
      code 
      break;
   default:
      code
      break;
}

```
The switch keyword initializes the statement.  
The () contains the value (variable) that each case will compare.  
It must be an integral type (int, char, short, long, or enum).  
The case keyword checks if the variable matches the value that comes right after (pretty much just if X = Y).  
Runs if they match.  
The break; keyword tells the computer to exit and not run any other code or check the other cases.  
* Without break; at the end of each case, the program executes the code for the first matching case and everything that follows, including the default statement.
The default statement tells the computer what to do if none of the cases are true.

Logical operators are the same as in every other language.
* `and` can be used in place of `&&`.
* `or` can be used in place of `||`.
* `not` can be used in place of `!` (not var).
### 11/24/26
While loops are the same as in other languages.    
The escape sequences all work (\n, \t, etc).  
For loops are the same as in other languages.

Compile time errors: errors found by the compiler.  
* Syntax errors: errors that occur when you violate the rules of C++ syntax.
* Type errors: errors that occur when there are mismatches between the types declared.

Link-time errors: errors found by the linker when trying to combine object files into an executable program.  
* The program needs some function or library that it can't find.
As programs get bigger and we get more files, the linker has to do more work _linking_ all the files into a single executable file.
* Good practice to divide programs into smaller files.
* Common Types:  
  * Using a function that is undefined.
  * Using `Main` instead of `main`.

If a program has no compile-time or link-time errors, it will run.

Run-time errors: errors found by checks in a running program.  
* Occurs when we ask the computer to do something it cannot reliably do.
* Common Types:
  * Division by 0.
  * Trying to open a file that does not exist.
    
Logic errors: errors found by the programmer looking for the cause of erroneous (faulty) results.  
* The program runs successfully but doesn't produce the results we want.

Google and Stack Overflow is a programmer's best friend.
### 11/28/26
The Day to Learn Blueprinting.  

Before that, hold lmb in the editor and scroll up and down to adjust viewport camera speed (very important since at the lowest, you move like a snail).

[https://www.youtube.com/watch?v=opyV7rhKSFc](https://www.youtube.com/watch?v=opyV7rhKSFc)

C++ can be compiled into a format that is easy for the computer to understand while blueprints have to use a virtual machine, so C++ has higher performance, allowing for high framerate.  
On the flip side, blueprints can be made much quicker and nonprogrammers can change them easily.  

Ctrl + Space opens the content drawer.  

Things inside the content section are the things saved into your disc.  
You want to right click there and create a folder and name it Blueprints.  
Go into the folder and right click and select Blueprint Class.  
Most of the time, you will use an actor, character, or game mode base parent (think of inheritance) class.  
The actor class is the most basic one.  
When creating a blueprint class, prepend it with BP_ to keep things organized.  
You can grab tabs (like the blueprint tab) and add it to the main editor's tabs.  
The viewport tab shows the visible portions of your blueprints.  

Adding components  
---
In the components tab:  
Add > Select one.  
Make changes (or don't).  
Save > Compile always.  
Grab it and throw it into your game to make an instance of the class.  

Click on the component you've just created and you will see the properties tab on the right.  
Edit it however you want.  
Basically, its part of a class for creating X object.  
When you want to create a new instance of that class, drag it onto the level.  

The Event Graph  
---
This is the most important part of blueprints.  
You can remove nodes by right clicking and pressing delete or just pressing delete on them.  
You can also click and drag your mouse to highlight multiple.  
To move around the graph, hold rmb and drag.  
To add events, right click.  
You will see a billion different functions (have fun learning them all).  
Click a blueprint and drag it to move it.  
Can also drag multiple around.  

Ending at 7:15 in the video.  

Current understanding of blueprints:  
---
Components are parts of classes that add in visuals, data, and behaviors.  
If you were to select a static mesh (like a sphere), you can edit its properties then after you drag the class onto the level, it would gain that visual that you've just created and those properties that you set.  

The event graph is the place where you add functionality.  
### 11/30/26
Vectors are the simplest and one of the most useful ways in C++ to create a list of data (array).  

The `#include <vector>` header must be present at the top of the page.  

* std::vector<type> name;
  * Creates a vector.
 
Example:  
`std::vector<int> listOfInts;`  

The type inside the angle brackets cannot be changed after it is declared.  

To declare a vector with values,  
`std::vector<type> name = {val1, val2};`

If you don't know what to make as values, you can just use  
`std::vector<type> name(numOfItems);`  
to say that this vector will hold `numOfItems` in it.  

To access a specific index of a vector, use `nameOfVector[indexNum]`;  

Vectors are 0-indexed.  

### 12/5/26
Continuation of 11/28/26

In the Event Graph
---
* Event Begin Play block
  * An event that starts when the game begins (for that actor).
  * If the actor is placed in the world, then it begins upon pressing play.
  * If the actor is dynamically spawned (conditionally placing objects, items, or enemies at runtime rather than being preplaced), it also runs.

Drag the arrows around to create a new node.

The Print String node prints a String to the top left upon pressing play for a set amount of time (default is 2 seconds).  
Calling multiple of them will "fire" them separately and stack them on top of each other.  
This is primarily useful for debugging (printing properties of objects).  

You can pull components onto the graph in order to get their references and properties.  
Simply drag their arrow and search for the property you want.  
Like GetWorldScale is the scale of the object.  
It can be linked to things that want a parameter (like the Print String node wanting a String).  
Since it's by default a vector, it automatically converts it into text that can be thrown into a Print String node.  
This allows you to print the properties of objects using the Print String node.  

Each node can only be linked once.  
Trying to link to another just overrides the first.  

Making changes using blueprints overrides properties initially set.  
Like using Set Material doesn't affect viewport or what you initially see but if you run the game, it changes material.  

Other:  
Making changes with R (scaling) doesn't seem to work proportionally if you use diagonal scaling.  

Ending at 10:49.  

Having a ton of nodes get messy really quickly.  
You can select a bunch of nodes and press collapse.  
It turns them all into a single node, clearing space.  
Probably allows you to use them like methods.  
### 12/7/26
You can change the amount of items in a vector using .push_back or .pop_back().
```cpp
.push_back();  
vectorName.push_back(X);  
// Pushes X to the end of the vector.  
names.push_back(“Jimmy”);  
.pop_back()  
vectorName.pop_back();  
// Removes the element at the end of the vector.  
names.pop_back();  
```
std::endl vs \n

They both create a new line but std::endl flushes the buffer (prints everything in the buffer immediately rather than waiting for it to be full or for the program to finish).

This means that std::endl causes individual lines to be output slightly faster than \n but printing all lines will be slower.

If you need lines to be printed out immediately (this line and everything before), use endl, but it is known to crash certain systems.
### 12/13/26
* The construction script
  * Runs whenever the blueprint is placed or modified.
  * This affects what's shown in the viewport.
  * The blueprint instance is also changed even without pressing play.
  * Print String from the construction script only appears in the output log.
  * This is rarely ever used and is mostly used by level designers for dynamic prefabs.
 
* The Event Tick block
  * This runs on every single tick (frame).
  * Since this is the case, it can run anywhere from 30 (fps) to 300 (fps) per second.
    * So, we have to use this block sparingly and avoid big computations, especially when we have many instances of this blueprint.
  * This is mainly used for counters and other things that must occur each tick while the game is running.
      
* ` opens console
  * stat fps | sets display fps to true/false.
  * t.MaxFPS X | sets the max fps to X.
    * Setting X equal to 0 unlocks the fps (or at least it should).
    * This also affects the fps in the editor.
   
15:25

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
