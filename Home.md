# ConstraintHg
This page introduces the ConstraintHg package. For the theory of constraint hypergraphs, see the [Overview](https://github.com/jmorris335/ConstraintHg/wiki/Overview) page.

## Tutorial
The goal of the ConstraintHg package is to allow developers to create universal, simulatable system models. To help motivate the concepts, this tutorial will follow along with the pendulum demo in the [demos package](https://github.com/jmorris335/ConstraintHg/blob/main/demos/demo_pendulum.py). This example builds a model of a pendulum with damping, with dynamic equations given as:
- $\alpha = -\frac{g}{r}\sin\theta$ *(no damping)*
- $\alpha = -\frac{g}{r}\sin\theta - c\omega$ *(damping)*
- $\omega_{i+1} = \Delta{}t * \alpha_{i+1} + \omega_i$
- $\theta_{i+1} = \Delta{}t * \omega_{i+1} + \theta$

Where $r$ is the radius, $g$ is the gravitational acceleration, and $\theta$, $\omega$, and $\alpha$ are the angular position, velocity, and acceleration respectively. Note that the last two equations define a Eulerian first-order integration. 

### Initialization
You'll need to start by importing the package into your script.
```python
from constrainthg.hypergraph import Hypergraph, Node
import constrainthg.relations as R
```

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

### Edges
Each edge in a constraint hypergraph maps the values of its source set to the value of its target node. Mathematically this is just function mapping, though you can think of it as assigning a value of a node to every ordered pair of another set of variables. For example, given nodes $A, B \coloneq \lbrace 1, 2 \rbrace$, and $C \coloneq \lbrace -1, 0, 1 \rbrace$, we could define a hyperedge that such that:
| **A** | **B** | **C** |
| --- | --- | --- |
|1 | 1 | 0 |
|1 | 2 | -1 |
|2 | 1 | 1 |
|2 | 2 | 0 |

Note that every possible pair $A$ and $B$ need to be mapped to a corresponding value in $C$. We'll see later on how to take a subset of values  in the relation only. Such a method could encode this table, or we could just note that $C = A - B$. To pass this relationship into the hypergraph, we would just need to pass along a method that took in a value of $A$, a value of $B$, and returned the correct value of $C$. The package requires these methods to take in an arbitrary set of inputs specified by `*args, **kwargs`, as well as any keywords for specific arguments. For the example above, we might write a method like the following:

```python
def subtract_A_from_B(A, B, *args, **kwargs):
   return A - B
```

To simplify coding, many relationships with the proper format have been specified in the [relations.py](https://github.com/jmorris335/ConstraintHg/blob/main/src/constrainthg/relations.py) module. These are imported into the script with `import constrainthg.relations as R`, and then called as `R.Rsubtract` for example. 

Returning to the pendulum, let's put in some of the more simple edges. First we need to make the hypergraph:
```python
hg = Hypergraph()
```

and then call the `Hypergraph.add_edge()` method. The syntax is `add_edge([<node1>, <node2>, ...], <target_node>, <relation>, <label>)`. You can also pass specific keyword arguments by passing a dictionary of source nodes rather than a list, this allows you to reference the nodes by the passed keywords in the constraint method.

```python
hg.add_edge(theta0, theta, R.Rmean, label='theta0->theta')
hg.add_edge(omega0, omega, R.Rmean, label='omega0->omega')
hg.add_edge({'s1': g, 's2': r}, 'g/r', R.Rdivide, label='(g,r)->b1') #dictionary of source nodes ensures 'g' is the numerator.
hg.add_edge(theta, s_theta, R.Rsin, label='theta->sine')
hg.add_edge([s_theta, 'g/r'], F, R.Rmultiply, label='(sine, b1)->F')
hg.add_edge([omega, c], 'beta2', R.Rmultiply, label='(omega, c)->b2')
```

### Cycles
Normal constraint networks do not permit cycles, and for good reason. A cycle indicates that the value of a variable is dependent upon itself, an illogical proposition. However, there are many instances where variables can have multiple values, such as a variable that varies in time. In this case each progressive value of the variable *can* be dependent upon previous values of itself. This kind of relationships can be modeled easily enough: just make a different node for every instance of a variable. Let's say for example, that we wanted to solve for the position $x$ of a car moving at constant velocity $v$. The first step would be to set the starting position $x_0$ and add it to the hypergraph. We can then add another node for the position after $\Delta{}t$ seconds had gone by and call it $x_1$. The relationship between $x_1$ and $x_0$ is $x_1 = x_0 + v\Delta{}t$, which we can easily make into a hyperedge. We could repeat this process for the position after $2\Delta{}t$ seconds had gone by, noting that $x_2 = x_1 + v\Delta{}t$. This results in a drawn out hypergraph similar to the one shown in [Figure 1](#figure-1-a-simple-hypergraph-explicitly-mapping-out-the-relationships-between-variables).

#### Figure 1: A simple hypergraph explicitly mapping out the relationships between variables.
<img width="681" alt="image" src="https://github.com/user-attachments/assets/d42a03a5-9fd8-4e62-81bd-92a99c94b77e">

But it's not difficult to recognize a more succinct relationship: $x_{i+1} = x_i + v\Delta{}t$. But how do we add the variables $x_i$ and $x_{i+1}$ to the hypergraph? The trick is to use cycles. Cycles enable arbitrary indexing of a variable, allowing us to express these recursive type expressions without have to explicitly map out every singe instance of a variable, as shown in [Figure 2](#figure-2-a-non-simple-hypergraph-with-a-cycle). 

#### Figure 2: A non-simple hypergraph with a cycle.
<img width="681" alt="image" src="https://github.com/user-attachments/assets/cb8387cc-e005-4ed9-9247-2599f76f323b">
