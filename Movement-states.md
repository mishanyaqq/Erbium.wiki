# Movement state 
Movement is the most important part of Erbium. I used [state design pattern(https://sourcemaking.com/design_patterns/state) so it's much easier to control the current movement and to switch between them.


The character has a movement component, which is changing constantly depending on the logic you want to implement(the character is falling? then he should be in a falling state, etc..).   

The main principle of the state component is that the parent class(Character) is not in charge of changing the movement state. The change is coming from other sources(inputs, physic state, entering the trigger, etc...). It's really important not touching movement in the character class. Try to change the state ```changeMovement(MovementEnum movement)``` in ***state-related classes***.



## IMovement
### setUp()
This method is called every time that the movement was changed from the current one to this one.
### move(Vector3 direction)
s
### changeMovement(MovementEnum movement)
s
### cleanUp()
s