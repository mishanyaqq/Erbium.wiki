# Purpose 
I needed to combine animation with code to add combo. I found a solution to create StateBase which has a list of StateDatas. 

## Animation State Base
It's a class that extends StateMachineBehaviour which is "mono-behavior for animations". You should add it to the animation
![state base component](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/StateBaseComponent.PNG)    
![code](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/StateBase.PNG)    

It has three main methods:
* **OnStateEnter** - executes when the animation starts
* **OnStateUpdate** - update method 
* **OnStateExist** - executes while exiting   
Each animator has a list of `StateData`  which are executing in each stage.   

## State Data
![code](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/stateData.PNG)   

To add a state data to the list of base state data you first need to create it:   

![create state](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/create%20state%20attack.PNG)   

Then add the parameters you need:   

![combo attack parameters](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/combo%20attack.PNG)


## Example - attack

Let's check this example. For every attack animation, we have to create a state because each attack should have its own damage and damage type.   

![combo attack state](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/comboAttackingData.PNG)

# Credits
I found this idea from [this amazing dude - Roundbeargames Choi](https://www.youtube.com/channel/UCAoJgVzDHnFDOQwC42raByg)