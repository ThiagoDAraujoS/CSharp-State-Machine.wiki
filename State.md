# State
## Description
Abstract Class that defines a generic State to be run my the [Engine](https://github.com/ThiagoDAraujoS/CSharp-State-Machine/wiki/Engine).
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
        //reference do the external *Reference* object having this state machine, so it can be accessed inside the state
        Example reference;
        public override Awake(){
            //Cast the object m saved within the abstract class, onto an Example type.
            reference = (Example)m;
            //Happens once when the state machine is initialized
        }
        public override Start(){
            //Happens every time this state is loaded as current state
        }
        public override Update(){
            //Happens every time Engine.Run() is called
        }
        public override End(){
            //Happens every time the state is unloaded.
        }
    }


}
```
## Constructor
public Engine(
    string     *Name*, 
    Object     *Owner*
);

#### Parameters
- *Name* is the unique name Id for the state machine system bound to this object type, it must be unique unless in the case of inherited states machines. An object type can have more than one state machine systems with different names bound to it.
- *Owner* a reference to the object owning this state machine.
#### Description
Initialize an instance of the state machine marked on this class.

## Public Methods
public void Run();

#### Description
Steps forward the state machine state.
Every time this method is called, the current state resolves its update and then its links are checked,
in case of a state swap, the *end* and *start* methods of the old and new states are also resolved.
