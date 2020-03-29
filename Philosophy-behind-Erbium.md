# Philosophy behind Erbium

The project was created because of my constant need to create different 3d characters in unity. I always struggled to add new mechanics to the characters. So I decided to create a character with a system that would allow me to easily add new mechanics and movement types(wall climbing, flying, sliding, etc..)

Practices that were used:
* [**Movement State Pattern Design**](https://github.com/mikhomak/Erbium/wiki/Movement-states) - One of the biggest things that Erbium provides is the movement logic. I tried to create it as an independent module that you can easily modify without crashing the whole system. See the Movement Page for more in-depth information on this topic.
* [**Interfaces as behaviours**](https://github.com/mikhomak/Erbium/wiki/Interfaces-as-behaviours) - with many classes and interfaces sometimes it gets difficult to understand what a class can do. I decided I will use interfaces as behaviour for classes that will be expanded. 
* **Java Style Code** - I used Java Style Code because I don't like c#. That's it, I'm sorry, I just can't stand C# code standards. Maybe I will change it later.
