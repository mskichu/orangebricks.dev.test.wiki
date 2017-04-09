# Review on the assignment:

## ## Design: 

Although there has been good effort on CQRS Design (partial implementation), I think overall design can be improved. Please find my view on this below

1. using testable UoW (unit of work) design using interface segregation. - I have included this design please note I have not adapted MSDN design. 
2. Have less code in Controller and emphasise on segregation more by not injecting context from controller and moving context to command handler etc. - I have created "viewingcontroller" as an example.
3. Creating custom Application Framework. So that the Dependency Injection and AutoMapper can be automated. - I have done few of these in "Global.asax", "AutomapperConfig" but would require more improvement.
4. Adding bit more validation to UI Layer for Razor views using javascript or by custom html helpers.
5. Introduce more modern UI by adapting Javascript framework like AngualrJS, ReactJS etc; - I have not introduce this to project.



