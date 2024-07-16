Finding the optimal solution to an optimization problem.

### Problem Formulation
To optimize properly you must understand the problem because optimizers tend to exploit any weaknesses you might have in your formulation or model. You must be careful not to find "the right answer to the wrong question".  

Note that formulating "the right question" is often an iterative process since usually it's not possible to learn everything about the problem before proceeding to the next steps. 

![image](https://github.com/user-attachments/assets/a6d4db80-44ef-4404-8d93-24f2774b0759)

### Design Variables
A design is defined by $n_x$ variables. The variables must not depend on each other or any other parameter and the optimizer must be free to choose the elements independently. This means that in the analysis of a given design these must stay fixed throughout the analysis process. Additionally, the design variables must be linearly independent.  

It is adviseable to define the space of allowable values for design variables based on specifications and physical limitations. However, be careful that your reasoning for a bound is valid. 