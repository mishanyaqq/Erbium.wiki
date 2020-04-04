# ICharacter
ICharacter is the principal interface for the characters. It's a parent of one interface- **IPhysicalCharacter** which is the character that uses Rigidbody for the movement in the world.   
From now on we are going to refer to the Physical Character.

The class that implements ICharacter is a "container" facade class - it has references to all the other classes and, if you implement a new component to the class and you need, for example IAttackManager, you should get it *from the ICharacter class* and store the references in your component.    
![Character GameObject](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/ICharacter.PNG)   


***

# Character GameObject

![Character Components](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/CharacterComponents.PNG)   

### Character requires the following monobehaviour scripts/components:
* **ICharacter class**
* **Rigidbody**
* [**Stats**](https://github.com/mikhomak/Erbium/wiki/Character#stats)
* **Collider**

## Attributes 
![Character Attributes](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/PlayerAttributes.PNG)   

### ICharacter class requires the following classes:
* [**IMovement**](https://github.com/mikhomak/Erbium/wiki/Movement-states) - current movement state. In charge of moving the character
* [**IAnimatorFacade**](https://github.com/mikhomak/Erbium/wiki/IAnimatorFacade) - the layer to communicate with the animator
* [**IMovementDirection**](https://github.com/mikhomak/Erbium/wiki/Movement-Direction)- the class that combines input with the camera to control the direction the player is moving
* [**IHealthComponent**](https://github.com/mikhomak/Erbium/wiki/Health-Component) - in charge of dealing with taking damage
* [**IArmour**](https://github.com/mikhomak/Erbium/wiki/Armour) - calculates the taken damage based on the armour
* [**IAttackManager**](https://github.com/mikhomak/Erbium/wiki/Attack-Manager) - controls the attacking logic of the character

### Other attributes:
* **CameraView cameraView** - camera enum to change movementDirection
* **FastEnumIntEqualityComparer<MovementEnum> FastEnumIntEqualityComparer** - Optimized enum comparator for the Dictionary .Learn more in [IMovement page](https://github.com/mikhomak/Erbium/wiki/Movement-states) 
* **Dictionary<MovementEnum, IMovement> movements**  - every possible movement states. Learn more in [IMovement page](https://github.com/mikhomak/Erbium/wiki/Movement-states) 

## Getters
Make sure that all the classes that you need in your components(movement, health, animator, etc...) you get from the ICharacter. That's why the character has mainly only getters. It makes easier to control the dependencies and can remove possible bugs.


## Recomended GameObject Structure
![Character GameObject](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/PlayerGO.PNG)    

I recommend that you use that structure for building your character:
* **Player**  - ICharacter, [Stats](https://github.com/mikhomak/Erbium/wiki/Character#stats), Rigidbody, Physical Collider
    * **Mesh** - Animator, [IAnimatorStateFacade, IChatacterAnimator](https://github.com/mikhomak/Erbium/wiki/IAnimatorFacade)
        * **Skeleton mesh**
    * **Hurtboxes** 
        * **Head** - [Hurtbox](https://github.com/mikhomak/Erbium/wiki/Hurtbox), Trigger Collider
        * **Body** - [Hurtbox](https://github.com/mikhomak/Erbium/wiki/Hurtbox), Trigger Collider

***

# Stats

![Stats](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/Stats.PNG)

Stats is the class that contains all the stats of the character(health, speed, jump force, etc...)