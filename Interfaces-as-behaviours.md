# Interfaces as behaviours

## Initial purpose
When I was working on the movement states I reached the point where I needed to implement some generic behaviour(is the character able to jump in this state, is the character able to fall in this state and so on...). I didn't want to implement those behaviours in *AbstractMovement* because I want this class to be light and be well-rounded but those behaviours are meant to me be customizable for every state.

## Example

I came up with an idea to create some interfaces that describe **what this class is able to do**
![Crouching movement](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Interfaces%20as%20a%20behaviour/coruching.PNG)    
Just by looking at the definition when can tell what this movement can do. Let's have a deeper look into that
* **AbstractMovemet** - well okay, it's a movement class, not really a subject of the interfaces here
* **IFallable** - so we can see that from that movement we can fall. **We are not obligated to create the same behaviour for every class that implements IFallable, it just helps us understand the possible behavioures that class can do**. 
* **IJumpable** - alright, we can jump while being in this state.

![Crouching movement](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Interfaces%20as%20a%20behaviour/IFallable.PNG)   
Those interfaces are simple and usually have one or two methods to obligate us to create the functionality of this behaviour

And now, by only reading the class definition, we have an idea of what this movement is capable of. Let's have a look at another example   

![Crouching movement](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Interfaces%20as%20a%20behaviour/attacking.PNG)   
Here the definition is different from the first one. As we can from this movement state we can fall and it uses Root Motion to for something(**we can't tell just looking by the definition where and how exactly, but at least we already know that it will use Root Motion!**). But apparently we can't jump from this state.

***

# Last words
The idea was to speed up the process of debugging, searching and implementing new movement states. It's not necessary that the behaivour for an interface will be the same in every class(maybe in one class before a character falls it takes damage or whatever) but just looking at the definition we can have an idea of the class and it makes us ask questions about the class we are about creating: can we jump? can we fall? can the character rotate? can character change Y-axis? so on and so forth   

I have an idea to create helper classes for the most frequent behaviours. Example - `Fallbale - a class that implements IFallable and checks if the character is on the ground if not, change the state to Midair `
