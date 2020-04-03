The attack manager controls attack through animations and movement.
There are are two types of attacks: strong and fast. You can mix both attacks to create combos.
Let's examine the IAttackManager interface: 

![IAttackManager](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Attack/Attack%20Manager.PNG)   
* Strong/fast attack - a method which is being called from InputManager(Fire1 for the strong attack, Fire2 for the fast attack). First, we have to make sure that we can attack in the current state(we can only attack in `GroundMovement` or `AttackignMovement`
* AddCombo - Adds combo to the current combo amount. This method is being called from [Animation attack state]() when we press the attack button in a combo gap
* ResetCombo - resets combo to 0. If we didn't press the attack button in time, the combo will be reset. This method is called from the Animation trigger. 
* GetCurrentCombo - returns the current combo amount
* CreateDamageInfo - create a [damage](https://github.com/mikhomak/Erbium/wiki/Damage) for each attack. It's being created for every animation so we can have different damage amount for every combo attack.   

***

# Combo
 
![ComboSystem](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Attack/Combo%20System.PNG)   