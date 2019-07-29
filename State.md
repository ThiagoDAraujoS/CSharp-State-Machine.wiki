## Description
Abstract Class that defines a generic State to be run my the [Engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).

Each state has to be a nested inside the class holding its state machine's engine.

All states are required to be decorated with [StateFrom("State Machine Name")] attribute.

Every state machine must have one state decorated with the [Initial] attribute.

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
        
        //reference do the external *Reference* object having this state machine
        Example reference;

        //Happens once when the state machine is initialized
        public override Awake(){
            //Cast the object m saved within the abstract class, onto an Example type.
            reference = (Example)m;
        }

        //Happens every time this state is loaded as current state
        public override Start(){ }

        //Happens every time Engine.Run() is called
        public override Update(){ }

        //Happens every time the state is unloaded.
        public override End(){ }
    }
}
```
## Fields
public __Object__ _m_;
Reference to the main object holding this state machine.

## Public virtual Methods
public override __void__ _Awake_();
#### Description
This method is called by the engine as it's initialized for the first time.
___
public override __void__ _Start_();
#### Description
This method is called by the engine when it loads this state as the current running state.
___
public override __void__ _Update_();
#### Description
This method is called by the engine if this state is the currently running one when its engine.run() is called.
___
public override __void__ _End_();
#### Description
This method is called by the engine when it unloads this state as the current running state.