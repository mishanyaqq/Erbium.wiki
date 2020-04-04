Hitbox is the game object with the trigger collider and a script that registers the hit.   
# Structure 
![Hitboxes](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Attack/HitboxedGO.PNG)   
If the hitbox is based on animation, it should be deactivated be the default and be activated in the animation. More on that in [attack manager page](https://github.com/mikhomak/Erbium/wiki/Attack-Manager)    

## Hitbox require
![hitbox comp](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hitbox/hitboxComponents.PNG)
* trigger component
* hitbox
* [damage dealer](https://github.com/mikhomak/Erbium/wiki/Damage-Dealer) parent

The damage goes not from hitbox directly but from the [character](https://github.com/mikhomak/Erbium/wiki/Attack-Manager#dealing-damage). Hitbox only registers the hit.    

![hitbpx](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Hitbox/hitbox.PNG)
