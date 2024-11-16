# Overview of Constraint Hypergraphs

A constraint hypergraph is a modeling framework for capturing and synthesizing information at a fundamental level. They can be used to describe different domains such as workplace personnel, project structures, aircraft carriers, and ecological systems. Their primary use is to represent a real system by a sequence of executable actions which can be read by a computer, allowing the computer to reason and predict about information anywhere in the system. In short, if something can be known, then it can be captured in a constraint hypergraph; if something is represented in a constraint hypergraph, then it can be understood by a computer.

## What are they made of
Constraint hypergraphs are composed of nodes and edges. Each node represents a set of values—a variable in other words. Each edge represents a constraint placed between variables, along the lines of "if $X$ is this value, then $Y$ will be this value." Mathematically, these are functions mapping each value of $X$ to a value in $Y$. 

Constraint hypergraphs are *hyper*graphs, meaning that these relationships can involve multiple variables. The framework allows that edges may have many variables in their source set (or domain), which together constrain a single variable as a target (or codomain). For instance, given three variables $A$, $B$, and $C$, we could define an edge stipulating that $A + B = C$. This edge declares that every value in $C$ is constrained to be the sum of the values of $A$ and $B$. This is a hyperedge with $\lbrace A, B \rbrace$ as its source set and $C$ as its target.

## First example
It helps to have a basic example to demonstrate the functionality of a constraint hypergraph. Let's consider a pendulum with a mass $m$, a radius $r$, and an angular position of $\theta$, as shown in  [Figure 1](#figure-1-pendulum-free-body-diagram).

#### Figure 1: Pendulum free body diagram

<img width="200" style="text-align: center;" alt="Pendulum free body diagram" src="https://github.com/user-attachments/assets/c5a77507-bdca-432a-8d3d-b881bec5f26e">

The angular acceleration ($\alpha$) of the pendulum is given as $\alpha = -\frac{g}{m}\sin\theta$. This is a relationship, or in other words a constraint–the values of $\alpha$ are determined by the combined values of $g$, $m$, and $\theta$. We could put these all into a single edge, though it's better practice to break them up into many edges where each edge represents a single operation. This results with more edges, but this allows us to make connections with intermediate variables that we might otherwise hide. The hypergraph is shown in [Figure 2](#figure-2:-constraint-hypergraph-for-a-simple-pendulum), with these intermediate nodes in grey. A constraint hypergraph represents all the knowledge known about a system. In this case, the only thing we know about our pendulum is the original equation, though as seen in [Figure 2](#figure-2:-constraint-hypergraph-for-a-simple-pendulum) we've broken that algebraic expression into 4 different relationships. 

#### Figure 2: Constraint hypergraph for a simple pendulum

<img height="250" style="text-align: center; object-fit: cover;" alt="Constraint hypergraph for a simple pendulum" src="https://github.com/user-attachments/assets/86367294-e0cf-4de3-bfa2-6952529ae693">

However, we can describe more relationships in the system. For instance, if we know the damping coefficient $c$ and the angular velocity $\omega$  for the pendulum, then we can expand the initial equation to say that $\alpha = -\frac{g}{m}\sin\theta - c\omega$. But before we add this new relationship to the graph, we should note that many of the variables used in the second equation are already in the graph (as shown in [Figure 2](#figure-2-constraint-hypergraph-for-a-simple-pendulum)). The solution is to add new edges to the preexisting variables, so that we don't have duplicate nodes in the final hypergraph. The expanded hypergraph is shown in [Figure 3](#figure-3-expanded-constraint-hypergraph-for-a-pendulum-with-damping).

#### Figure 3: Expanded constraint hypergraph for a pendulum with damping

<img height="250" alt="Expanded constraint hypergraph for a pendulum with damping" src="https://github.com/user-attachments/assets/07e06962-9e8e-41b4-bda0-a5705f8a58d6">

Take note that the $\alpha$ node in [Figure 3](#figure-3-expanded-constraint-hypergraph-for-a-pendulum-with-damping) has two edges leading to it, showing that there are two possible ways to constrain its values. This is a quirk of constraint hypergraphs that permits competing constraints–a normal constraint network would not allow a variable to be related by two different, overlapping constraints. But in this case by allowing the dual relationships we have indicated that there are at least two possible models that can be used to solve for $\alpha$ (in this case one with and one without damping). During simulation, if we have a damping coefficient, the solver has to select which model will be active at any given time. 

The takeaway is that the constraint hypergraph shows not just a single way to simulate the system, it shows *every* way to simulate the system—every possible model we can construct.<sup id="a1">[1](#f1)</sup> We could add more edges and nodes to the graph if we knew relationships between $\alpha$ and $\omega$, or $\omega$ and $\theta$, or any other variable we want to virtually observe. The constraint hypergraph captures them all and provides the solver the ability to distinguish between them, chain edges together (path finding), and select preferred models. For a full implementation see the [Pendulum demo](https://github.com/jmorris335/ConstraintHg/blob/main/demos/demo_pendulum.py) in the package.

## What are they used for
A constraint hypergraph is a base-level representation of information—it fully captures the virtual domain, which includes everything that is understood about the real world. And it does so in a way that enables computer simulation. Here's some examples of what they can be used for:

### System unification
Models are often composed in formats that don't talk to each other, but a constraint hypergraph is fundamental enough to capture the complexities of any system model in a single framework. That allows for a single, universal model to be created for a system that contains information about every sub-domain, unifying multi-domain projects. For instance, a model of a product might include the models for the product geometry, materials, requirements, assembly instructions, supply chain, economic forecasts, cost estimates, project status, involved personnel, revisions, and more. Each of these can be included in a single constraint hypergraph, allowing a systems engineer to understand how (for example) changing the loading requirements might impact shipping time.

### Organization
Developers, stakeholders, modelers, and engineers often only work within a single subsystem: marketing, electrical, propulsion, supply chain, etc. But they might need to know information from the entire system. A constraint hypergraph allows individuals to add the relationships they know to the system graph, with the advantage that the constraint hypergraph format will structure the model to keep inconsistencies from occurring (mostly). Organization comes as a result of the graph structure, without requiring each person to know what's going on in the rest of the system.

### Simulation
A simulation is the artificial generation of data. A simulation requires inputs and outputs, which are connected to each other via the relationships of the model. The underlying idea is: "given I know $a$, $b$, and $c$, what do I know about $x$, $y$, and $z$?" Simulation is not just an engineering term, we use it everyday in understanding the world. When the weather reporter says it's *10º Fahrenheit* outside, we infer that the feeling of the outside air is *cold*. This wasn't said to us, but was rather simulated along our mental model of temperature. Similarly when the boss says she wants a report due *ASAP*, we simulate that the priority of the report is *important*. This value was not explicitly stated, but rather implied by our model. 

Simulation in a constraint hypergraph is natural and powerful. Because of how the edges are constructed, simulation is enforced at every level of the system. You can choose any variables in the hypergraph and a solver can imply any other values of the system (if there are relationships that constrain them). You can also call this a reasoner, that given knowledge about a system, a constraint hypergraph enables an agent to reason over the system and come to new conclusions based on the existing models.

### Digital twins
A digital twin is a set of models being fed data from a real world system. Typically digital twins are spread across the digital ecosystem, with models existing in multiple locations, data being pulled in from different sensors and stored in varied databases, all spun together into a messy, volatile system managed by the digital thread. Constraint hypergraphs simplify this setup by bringing each variable and each model together into a single place. Further benefit is obtained by the simulation abilities of constraint hypergraphs, which allow agents (both human and autonomous) to extract information about the twinned system from the model/data combination.

### Model selection
A hypergraph represents all possible models of a system. This often means models can compete with each other. By assigning weights to the graph edges, a solver can determine the optimum model to use in a specific circumstance, such as one that minimizes uncertainty, computation time, or achieves a certain output. This can even happen mid-simulation, such as jumping between a linear and non-linear model as variables change throughout a simulation run.

<b id="f1">1:</b> The definition of a model employed here is of a set of relationships between a set of variables. That means that every algebraic equation you have used is a model and every system of equations. CAD models fit this context as well, as they constrain the positions of geometric features relative to each other. This definition also covers flow charts, Markov processes, block diagrams, Petri nets, and really most modeling frameworks! We call the combination of known relationships and variables the *model space*. [back](#a1)

