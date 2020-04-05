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

![code](https://raw.githubusercontent.com/mikhomak/Images/master/Erbium/AnimatorState/stateData.PNG)   




# Credit
I found this idea from [this amazing dude - Roundbeargames Choi](https://www.youtube.com/channel/UCAoJgVzDHnFDOQwC42raByg)