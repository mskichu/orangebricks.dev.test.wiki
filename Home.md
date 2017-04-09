# Review on the assignment:

## ## Design: 

Although there has been good effort on CQRS Design (partial implementation), I think overall design can be improved by the following.

1. using testable UoW design using interface segregation. - I have included this design  
2. Have less code in Controller and emphasise on segregation more by not injecting context from controller and moving context to command handler etc. - I have created "viewingcontroller" without the need of this.
3.


