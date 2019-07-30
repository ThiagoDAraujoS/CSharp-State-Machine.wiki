public delegate __bool__ __Link__();

Links are special [predicates](https://docs.microsoft.com/en-us/dotnet/api/system.predicate-1?view=netframework-4.8) that helps the engine to evaluate if its _current state_ [state](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State) should or not transition to a new state.  
These special methods should be placed inside their owning state and decorated with the special attributes.

## Decorators
### Link To _State_
[_LinkTo_(__String__ _stateName_)]  
[_LinkTo_(__Type__ _stateType_)]

The _LinkTo_ decorator tells the engine what is this link's follow up [state](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State).  
The special keyword _"All"_ can be used here as an argument alternately in order to indicate that rather than linking to a particular state, this link will be planted in every state pointing back to its owner State instead.

_Is important to be aware that an _Link to_ "All" will also build a link from its owning state into itself, in order to avoid this behavior a [Mask("State")] is advised._  
_"All" command is useful on situations like a "death state" on a character state machine, where every other state should navigate to the death state regardless when it link evaluate true_

__Parameters__

- _name_ is the unique name Id for the state this ling will segue to, it can also be the keyword _"All"_.







