# ConstraintHg
This page introduces the ConstraintHg package. For the theory of constraint hypergraphs, see the [Overview](https://github.com/jmorris335/ConstraintHg/wiki/Overview) page.

The goal of the ConstraintHg package is to allow developers to create universal, simulatable system models. To help motivate the concepts, this tutorial will follow along with the pendulum demo in the [demos package](https://github.com/jmorris335/ConstraintHg/blob/main/demos/demo_pendulum.py). This example builds a model of a pendulum with damping, with dynamic equations given as:
- $\alpha = -\frac{g}{r}\sin\theta$ *(no damping)*
- $\alpha = -\frac{g}{r}\sin\theta - c\omega$ *(damping)*
- $\omega_{i+1} = \Delta{}t * \alpha_{i+1} + \omega_i$
- $\theta_{i+1} = \Delta{}t * \omega_{i+1} + \theta$

Where $r$ is the radius, $g$ is the gravitational acceleration, and $\theta$, $\omega$, and $\alpha$ are the angular position, velocity, and acceleration respectively. Note that the last two equations define a Eulerian first-order integration. 

Each variable in the system should have its own node in the hypergraph. The easiest way to do this is to initialize the variables as nodes. The syntax is `Node(<label>, <initial value>)`. Other parameters can be called such as units and descriptions which are convenient for documentation. 
```python
g = Node("gravity", -10)
r = Node("radius", 0.5)
theta0 = Node("theta0", 3.14159/6)
theta = Node("theta")
d_theta = Node("delta theta")
s_theta = Node("sine theta")
F = Node("gravitational force")
omega0 = Node("omega0", 0.0)
omega = Node("omega")
d_omega = Node("delta omega")
c = Node("damping coeff", 1.5)
alpha = Node("alpha")
time_step = Node("time_step", .03)
```
In the above we also defined some intermediate notes, these are variables that didn't show up in the original equations, but which will show up in the graph. This is because algebra often condenses multiple operations into a single equation, though for the hypergraph its better to break these operations out so that we can interface with the hidden variables. 



