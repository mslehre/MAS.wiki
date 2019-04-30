## Inheritance and virtual methods

Sometimes objects share **similarities or common properties** or are somehow related to each other. In this case the "common" part can be defined as a base class. The "specialized" objects can then inherit from this base class.

A child class inherits both member functions and member variables from the parent (subject to some access restrictions).
These variables and functions become members of the derived class.

```
class GameObject
{
public:
    virtual void render(...) const = 0;
}
```

Here, `GameObject `has a virtual method called `render`. The compiler knows about the existence (name + input/output types) of such a method, but does not care about its behavior at that point. Child classes deriving from `GameObject` can implement their very specific behavior. 

```
class Player : public GameObject
{
public:
    virtual void render(...) const override
    {
    //render the player
    }
}
```


```
class Enemy : public GameObject
{
public:
    virtual void render(...) const override
    {
    //render the enemy
    }
}
```

The big advantage is now, that rendering a `GameObject` does not require knowledge about the specific type of that object. Given a `GameObject* go` you can simply call `go->render(...)`. 

### Why use `virtual `and `override`?

You technically don't need these keywords, but they can prevent bugs that are hard to find in the long term. Suppose your base class looks like this:

```
class Base
{
public:
    void doSomething(int number) const {}
}
```

And a child class implements `doSomething` with slightly different argument types that are convertible, but not the same, like so:

```
class Child : public Base
{
public:
    void doSomething(float number) const {}
}
```

Here, you expect `doSomething `to override the base class version and because of slightly different computations, you changed the input argument to float instead of int.

This code will compile, but may not work as intended. Suppose you have a pointer `Base* b`. Then calling `b->doSomething(4)` will call the **base class variant instead of a virtual call of the child class variant**. Such behavior can lead to bugs, that are very hard to detect, because you thinks it works different than it actually does. When using `override`, compilation will fail, because types `int` and `float` do not match.


### Graph rendering
* When rendering edges, these edges appear in different modes: Selected, not selected but valid, invalid. They could differ in their visuals (thickness, color, transparency) as well as their behavior (some edges can be clicked, some not). 

### Agents
* Agents are computer controlled "players". They behave according to a policy. Given a "state", a `BaseAgent` could have a virtual method `decide` that returns an action. The behavior of this method `decide` is then implemented in subclasses `RandomAgent`, `ReinforcementLearningAgent` and so on.

### Graph properties 

* For the graph class, we need the same graph in different places of the code base. 
* Depending on the situation, we need different properties of the graph. For instance when rendering, we want to access node colors and 2D coordinates. When running an AI, we need to now which edges are currently selected and still selectable. 
* An idea is to use **Property Maps** for nodes and edges, which are objects that map a node- or edge-index to a "property" for instance a 2D Position. 
* This way, properties are **decoupled** from the graph itself