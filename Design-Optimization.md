Finding the optimal solution to an optimization problem.

### Problem Formulation
To optimize properly you must understand the problem because optimizers tend to exploit any weaknesses you might have in your formulation or model. You must be careful not to find "the right answer to the wrong question".  

Note that formulating "the right question" is often an iterative process since usually it's not possible to learn everything about the problem before proceeding to the next steps. 

![image](https://github.com/user-attachments/assets/a6d4db80-44ef-4404-8d93-24f2774b0759)

### Design Variables
A design is defined by $n_x$ variables. The variables must not depend on each other or any other parameter and the optimizer must be free to choose the elements independently. This means that in the analysis of a given design these must stay fixed throughout the analysis process. Additionally, the design variables must be linearly independent.  

It is adviseable to define the space of allowable values for design variables based on specifications and physical limitations. However, be careful that your reasoning for a bound is valid. 

### Objective Function
Must be a scalar that can be minimized or maximized. Note that the maximum and minimum are related by: $\text{max}[f(x)] = - \text{min}[-f(x)]$.  

### Constraints
Number of active (actively bounding the solution) constraints plus the number of equality constraints must be less than or equal to the number of design variables.

### Optimization Problem Statement
![image](https://github.com/user-attachments/assets/a2f91d2f-9322-4888-9e15-42ba542e0881)

## Choosing the right optimization algorithm
No algorithm is efficient or even appropriate for all types of problems. First, classify the problem:  
![image](https://github.com/user-attachments/assets/3e6a3ad7-1f11-41de-a2fb-91f32348df5d)

![image](https://github.com/user-attachments/assets/716e403d-47f4-4fee-90fb-294b757c1031)

![image](https://github.com/user-attachments/assets/167eba52-3ba2-4b54-8cb2-32d56a0256b4)


One other consideration is whether functions or outputs are stochastic (repeated iterations output different results)

### Gradient free algorithms
They don't require taking derivatives. They just hard-compute stuff and then use big-brain methods to find the best solution based on your given objective and constraints.

### Gradient-based algorithms
Use gradients of both the objective and constraint functions with respect to the design variables. It is vital that the gradients are accurate (given functions must be smooth, especially near convergence).  

### Local vs Global Search
Local chooses a series of steps starting from a single point that hopefully converge to a local optimum. Global search attempts to search the whole design space. Note that neither method can prove an optimum is global (the function isn't multimodal) except for particular cases. It is also possible to use a global search to provide starting points for local searches. Global search increases the likelihood that we converge to a global optimum rather than local, but it is by no means guaranteed. 

### Heuristics (common sense) and surrogate functions
Sometimes simpler approximations of functions just makes things better from a pragmatic point of view. Additionally, heuristic (gradient free) methods usually handle noisy functions more effectively. 