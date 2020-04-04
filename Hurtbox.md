Hurtboxes are trigger colliders which are registering the hit and applying damage using *health component*   

## GameObject structure
![Hurtboxes](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hurtbox/hurtboxes.PNG)     
Create a child empty game object from your character. Then create children hurtbox game objects.  If you want to create more hurtboxes(currently there are only a body and head). Add the new value in **BodyPartHurtbox** enum and add multiplier in [**Stats**](https://github.com/mikhomak/Erbium/wiki/Character#stats)


## Requieres:
![player head hurtbox](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hurtbox/playerHeadHurtbox.PNG)    
![Components](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hurtbox/HurtboxComponents.PNG)
* Trigger collider
* IHurtbox 
* Character with stats and a health component

![hurtbox](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hurtbox/hurtbox.PNG)
   