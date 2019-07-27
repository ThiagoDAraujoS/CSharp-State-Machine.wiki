# State
## Description
Abstract Class that defines a generic State to be run my the [Engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).

Each state has to be a nested inside the class holding its state machine's engine.

All states are required to be decorated with _[StateFrom("State Machine Name")]_ attribute.

Every state machine has to have one state decorated with [Initial] attribute.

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