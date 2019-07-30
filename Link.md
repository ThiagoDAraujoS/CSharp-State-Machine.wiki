public delegate __bool__ __Link__();

Links are special [predicates](https://docs.microsoft.com/en-us/dotnet/api/system.predicate-1?view=netframework-4.8) that helps the engine to evaluate if its _current state_ [state](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State) should or not transition to a new state.  
These special methods should be placed inside their related state and decorated with the special attributes.

## Decorators
### Link To _State_
[_LinkTo_(__String__ _stateName_)]  
[_LinkTo_(__Type__ _stateType_)]

The _LinkTo_ decorator tells the engine this link's follow up [state](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State).  
The special keyword _"All"_ can be used here alternately as an argument in order to indicate that rather than linking to a particular state, this link will be planted in every state pointing back to its owner State instead.

```
//Generic LinkTo predicate
[LinkTo(typeof(WalkState))]
public bool IsWalking(){
    return Input.GetAxis("Horizontal") > 0f;
}
```

> _Is important to be aware that an _Link to_ "All" will also build a link from its owning state into itself, in order to avoid this behavior a [Mask(__State__)] is advised._  
_For instance the "All" command is useful on a character's state machine where every other state should navigate to a "death state" regardless when that link evaluate true_

__Parameters__

- _stateName_ is the unique name Id for the state this link will segue to, it can also be the keyword _"All"_.
- _stateType_ is the type of the state this link will segue to.

### Mask _States_
[_Mask_(__params Type[]__ _maskedStateList_)]

The _Mask_ attribute is to be used together with the [LinkTo(_"All"_)] attribute, it tells the _Link To_ "_All_" decorator what states it should avoid.


```
//Link To All with masks predicate
[LinkTo(typeof("All"))][Mask(typeof(DeadState), typeof(ImmortalState)]
public bool IsDead(){
    return ((Character)m).Hp = 0;
}
```

__Parameters__

- _maskedStateList_ is a list of state types that the _Link To_ "_All_" will avoid to connect with.

### Reverse

[_Reverse_]

The _Reverse_ decorator forces the link to be implemented in the object it points towards the state owning the link instead.

```
//Reverse link to state predicate
[Reverse][LinkTo(typeof(OnGroundState))]
public bool IsFlying(){
    return Input.GetAxis("Jump") && CanFly;
}
```

> _Reverse it useful specifically for inherited state machines systems, for instance:  
Imagine you have an already set up state machine system on a parent master object, and you want to make a child class with new states extending the parent's state machine.  
Since the parent object doesn't know anything about its child's implementation, you cant declare links from a parent state into a "theoretical" child state normally.  
To work around that you can set up reverse links on a child state instead, and that link will be built on the parent state pointing towards the child state implementing it, effectively extending the parent's state machine with new states._