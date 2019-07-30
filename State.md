States are Abstract Classes that define a generic State to be run by the [Engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).  
Each state has to be a nested inside the class holding its state machine's [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).  
All states are required to be decorated with [[StateFrom](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State#state-from-name)("State Machine Name")] attribute.  
Every state machine must have one state decorated with the [[Initial](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/State#initial-state)] attribute.

```
public class Example {
    Engine stateMachine;

    public Example(){
        stateMachine = new Engine("state machine name", this);
    }
    public void Update(){
        stateMachine.Run();
    }

    [Initial][StateFrom("state machine name")]
    public class FirstState : State{
        
        //reference to the external *Reference* object having this state machine
        Example reference;

        //Happens once when the state machine is initialized
        public override Awake(){
            //Cast the object m saved within the abstract class, onto an Example type.
            reference = (Example)m;
        }

        //Happens every time this state is loaded as current state
        public override Start(){ }

        //Happens every time Engine.Run() is called and its the current state
        public override Update(){ }

        //Happens every time the state is unloaded.
        public override End(){ }
    }
}
```
## Fields
### Owner's reference  
public __Object__ _m_;

Reference to the object holding this state machine.

## Public virtual Methods
### Awake
public override __void__ _Awake_();

This method is called by the [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine) as it's initialized for the first time.

### Start
public override __void__ _Start_();

This method is called by the [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine) when it loads this state as the current running state.

### Update
public override __void__ _Update_();

This method is called by the [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine) if this state is the currently running one when its [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).run() is called.

### End
public override __void__ _End_();

This method is called by the [engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine) when it unloads this state as the current running state.

## Decorators
### State From _Name_
[_StateFrom_(__String__ _name_)]

The _StateFrom_ decorator binds the nested __State__ class as part of a state machine of name _"name"_.  
This decorator can only target state machines declared on the outer class or a parent of it, effectively enhancing its inherited state machine with new states.

__Parameters__

- _name_ is the unique name Id for the state machine system bound to this state.

### Initial State
[_Initial_]

Sets the decorated state as the first state loaded in the state machine, 

### Override State
[_Override_]

Overrides a state previously declared on a parent state machine.