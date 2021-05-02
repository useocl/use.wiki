The UML allows to define so-called Protocol State Machines (PSM) to define the correct usage of the operations defined by a classifier. Using PSMs, the valid call-sequences of operations can be specified using not only states and transitions, but also using guards and post-conditions. 

# Definition in a USE model

To define a PSM in a USE model, the USE grammar allows a `statemachines` section inside of a class definition:

```
classDefinition ::=
   ["abstract"] "class" id [specialization]
   ["attributes"] { attributeDefinition }
   ["operations"] { operationDefinition }
   ["constraints"] { invariantClause }
   ["statemachines"] { stateMachine }
```

The state machine definition starts with the keyqord `psm` to be able to support other kinds of state machines in the future. After the `psm` keyword, a name for the state machine must be given. Next, the sates and the transitions can be specified. For a valid state machine one pseude state of kind inital and at least one custom state must be defined. Further, the initial state must have one outgoing transition to another state.

```
stateMachine ::=
   "psm" id
   "states" { stateDefinition }
   "transitions" { transitionDefinition }
   "end"
```

For a _normal_ state, i. e., a state which is not a pseudostate, just a name needs to be provided. Pseudo states can be defined by the kind of the pseude state after a colon following the name. Normal states can further define an invariant which is a boolean OCL expression. The owning object can be accessed inside of the state invariant using the keyword `self`.

