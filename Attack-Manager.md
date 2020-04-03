The attack manager controls attack through animations and movement.
There are are two types of attacks: strong and fast. You can mix both attacks to create combos.
Let's examine the IAttackManager interface: 

![](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/Attack/Attack%20Manager.PNG)   
* Strong/fast attack - a method which is being called from InputManager(Fire1 for the strong attack, Fire2 for the fast attack). First, we have to make sure that we can attack in the current state(we can only attack in `GroundMovement` or `AttackignMovement`