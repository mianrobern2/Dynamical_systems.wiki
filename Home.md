# Welcome to the Dynamical_systems wiki!
### by Eng. Miguel Angel Rodriguez


***

## Prerequisite:
* Units Systems.
* background in calculus (speciﬁcally, differentiation and integration of functions of a single variable).
* physics (speciﬁcally, free body diagrams, Newton’s laws of motion for a particle, and elementary dc electricity).

## When you have ﬁnished this chapter, you should be able to
1. Define the basic terminology of system dynamics.
2. Apply the basic steps used for engineering problem solving.
3. Apply the necessary steps for developing a computer solution.
4. Use units in both the FPS and the SI systems.
5. Develop linear models from given algebraic expressions.
6. Use direct integration to solve dynamics problems involving a differential equation in which the derivative can be isolated.
7. Model and design a simple motion-control system for a single rotational load.
8. Use python to perform simple calculations and plotting, and use the python help system.

## Some Basic definitions.
### System: 
The meaning of the term system has become somewhat vague because of overuse. 
The original meaning of the term is a combination of elements intended to act together to accomplish an objective. For example, a link in a bicycle chain is usually not considered to be a system.  However, when it is used with other links to form a chain, it becomes part of a system. The objective for the chain is to transmit force. When the chain is combined with gears, wheels, crank, handlebars, and other elements, it becomes part of a larger system whose purpose is to transport a person.

### INPUT AND OUTPUT:
the meanings of input and output have become less precise.
For example, a factory manager will call a meeting to seek “input,” meaning opinions or data, from the employees, and the manager may refer to the products manufactured in the factory as its “output.” However, in the system dynamics meaning of the terms, an input is a cause;anoutput is an eﬀect due to the input. Thus, one input to the bicycle is the force applied to the pedal. One resulting output is the acceleration of the bike. Another input is the angle of the front wheel; the output is the direction of the bike’s path of travel.

### STATIC AND DYNAMIC ELEMENTS:
When the present value of an element’s output depends only on the present value of its input, we say the element is a static element. For example, the current ﬂowing through a resistor depends only on the present value of the applied voltage. The resistor is thus a static element. However, because no physical element can respond instantaneously, the concept of a static element is an approximation. It is widely used, however, because it results in a simpler mathematical representation; that is, an algebraic representation rather than one involving diﬀerential equations.

### MODELING OF SYSTEMS:
Table 1.1.1 contains a summary of the methodology that has been tried and tested by the engineering profession for many years. These steps describe a general problem solving procedure. Simplifying the problem suﬃciently and applying the appropriate fundamental principles is called modeling, and the resulting mathematical description is called a mathematical model, or just a model. When the modeling has been ﬁnished, we need to solve the mathematical model to obtain the required answer. If the model is highly detailed, we may need to solve it with a computer program.

![](https://drive.google.com/file/d/1VLeM_A8ck4vzhxCY5eyUN3iFzQnFo2IG/view?usp=share_link)

### Modeling
Modeling is the art of obtaining a quantitative description of a system or one of its elements that is simple enough to be useful for making predictions and realistic enough to trust those predictions. For example, consider a potato being heated in an oven. The oven designer wants to design an oven that is powerful enough to bake a potato within a prescribed time. Note that because the oven has yet to be designed, we cannot do an experiment to obtain the answer. 
Potatoes vary in size and shape, but a good estimate of the required oven power can be obtained by modeling the potato as a sphere having the thermal properties of water Then, using the thermal systems methods, we can predict how long it will take to bake the potato.

### MATHEMATICAL METHODS
Because system dynamics deals with changes in time, mathematical models of dynamic systems naturally involve diﬀerential equations. Therefore, we introduce differential equation solution methods starting in this chapter. Additional methods, such as those that make use of computers, are introduced in subsequent chapters.

### CONTROL SYSTEMS
Often dynamic systems require a control system to perform properly. Thus, proper control system design is one of the most important objectives of system dynamics. Microprocessors have greatly expanded the applications for control systems. These new applications include robotics, mechatronics, micromachines, precision engineering, active vibration control, active noise cancellation, and adaptive optics. Recent technological advancements mean that many machines now operate at high speeds and high accelerations. It is therefore now more often necessary for engineers to pay more attention to the principles of system dynamics. 

### APPLICATIONS IN MECHANICAL SYSTEMS
Mechanical systems are loosely deﬁned as those whose operating principles are primarily Newton’s laws of motion. The bicycle is an example of a mechanical system. Deal with mechanical systems. The topic of mechanical vibrations covers the oscillations of machines and structures due either to their own inherent ﬂexibility or to the action of an external force or motion. 

### APPLICATIONS IN ELECTRICAL AND ELECTROMECHANICAL SYSTEMS:
Electromechanical systems contain both mechanical elements and electrical elements such as electric motors. Two common applications of system dynamics in electromechanical systems are in (1) motion-control systems and (2) vehicle dynamics. There-
fore, we will use these applications as major themes in many of our examples and problems. Chapter 6 introduces electrical and electromechanical systems. Shows a robot arm, whose motion must be properly controlled to move an object to a desired position and orientation. To do this, each of the several motors and drive trains in the arm must be adequately designed to handle the load, and the motor speeds and angular positions must be properly controlled. Shows a typical motor and drive train for one arm joint. Knowledge of system dynamics is essential to design these subsystems and to control them properly. 
Mobile robots are another motion-control application, but motion-control applications are not limited to robots. Shows the mechanical drive for a conveyor system. The motor, the gears in the speed reducer, the chain, the sprockets, and the drive wheels all must be properly selected, and the motor must be properly controlled for the system to work well. In subsequent chapters we will develop models of these components and use them to design the system and analyze its performance.

### APPLICATIONS IN FLUID SYSTEMS
A fluid system is one whose operation depends on the flow of a fluid. If the fluid is incompressible, that is, if its density does not change appreciably with pressure changes, we call it a liquid, or a hydraulic fluid. On the other hand, if the fluid is compressible, that is, if its density does change appreciably with pressure changes, we call it a gas, or a pneumatic ﬂuid.

### APPLICATIONS IN THERMAL SYSTEMS
A thermal system is one whose behavior depends primarily on the exchange of heat. The oven-potato application we saw earlier is an example of a thermal system. Many thermal systems involve ﬂuid ﬂow, such as with a steam engine or an air conditioner, and so we often speak of thermo-ﬂuid systems. These examples also have mechanical components such as pistons, and so we could refer to them as thermo-ﬂuid-mechanical systems, although we rarely use such cumbersome terminology. The designation as thermal, ﬂuid, or mechanical depends on what aspect of the system we are analyzing. Thermal systems are ﬁrst treated in Chapter 7, with more applications covered in later chapters.

### COMPUTER METHODS
The computer methods used in this text are based on Python. No prior experience with Python is required; we will introduce the necessary methods as we need them. For the convenience of those who prefer to use a software package other than Python, we have placed all the Python material in optional sections at the end of each chapter. They can be skipped without aﬀecting your understanding of the following chapters. 