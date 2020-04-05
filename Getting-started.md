To get started you can drag and drop the `player` character to the scene   
To create your own I recommend you first read [character page](https://github.com/mikhomak/Erbium/wiki/Character) first  

## Recomended GameObject Structure
![Character GameObject](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Player%20Game%20Object/PlayerGO.PNG)    

I recommend that you use that structure for building your character:
* **Player**  - [Character](https://github.com/mikhomak/Erbium/wiki/Character), [Stats](https://github.com/mikhomak/Erbium/wiki/Character#stats), Rigidbody, Physical Collider
    * **Mesh** - Animator, [IAnimatorStateFacade, IChatacterAnimator](https://github.com/mikhomak/Erbium/wiki/IAnimatorFacade)
        * **Skeleton mesh**
    * **Hurtboxes** 
        * **Head** - [Hurtbox](https://github.com/mikhomak/Erbium/wiki/Hurtbox), Trigger Collider
        * **Body** - [Hurtbox](https://github.com/mikhomak/Erbium/wiki/Hurtbox), Trigger Collider
  
