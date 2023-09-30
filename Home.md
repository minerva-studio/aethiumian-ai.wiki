# Welcome to the Library-of-Meialia-AI wiki!

## This AI system uses the structure of [Behaviour Tree](https://en.wikipedia.org/wiki/Behavior_tree_%28artificial_intelligence,_robotics_and_control%29)

<details>
  <summary>English Version</summary>

# Library-of-Meialia AI

the documentation of the AI used by the project Library of Meialia (LOM)

([ZH](./DOC_ZH.md)|EN)

This AI system uses the structure of [Behaviour Tree](https://en.wikipedia.org/wiki/Behavior_tree_%28artificial_intelligence,_robotics_and_control%29) (behavior tree)

# Important concept

## AI (MonoBehaviour)

[Code](AI.cs) `<br>`
AI Component is a script that runs AI, adds an AI to a `gameObject`and assigns a `BehaviourTreeData` to the AI to run the specified behavior tree

## BehaviourTreeData (ScriptableObject)

[Code](BehaviourTreeData.cs) `<br>`
Behaviour Tree Data stores the data required for an AI to run, created through the directory `Create/Library of Meialia/AI/Behaviour Tree`
edit AI via `AI Editor`

> You can open a Behaviour Tree Data directly in Unity Inspector, but you can only see each node after being serialized, it is not recommended to edit the serialized data directly.
>
> If you open the Behaviour Tree Data in the Inspector, the top of the Inspector will warn you not to edit the content of the Asset directly, and there will be a Button to open the AI Editor directly

## AIEditor (Editor Window)

[Code](Editor/AIEditor.cs) `<br>`
AI Editor is an AI editing window, consisting of a node editor and a variable table

## BehaviourTree (Class)

[Code](BehaviourTree.cs) `<br>`
`class BehaviourTree` is the core part of AI and is responsible for the process control of the entire AI

When the behavior tree is never executed (the game starts) or the execution ends, the AI Component will start a new round of execution of the behavior tree before the next update

## TreeNode (Class)

[Code](TreeNode.cs)
`</br>`
The base type of the node, each node tells the AI what to do at this node
<\br>
The way a node is executed is controlled by the return value of its child nodes, each node of the behavior tree will give its parent a `bool` return value after execution :

- `true` when node execution ends result is true
- `false` when node execution ends result is false

If the node has no return value, Behaviour Tree will wait for the node to provide a return value

### head (root node)

The root node is the entry of the entire behavior book. Every time the behavior tree is executed, it will start from this node.

## Variable

Currently six different variables are supported

|          Type          | [VariableType](Variable/Variable.cs) |       Action       |
| :--------------------: | :-------------------------------: | :-----------------: |
|       `String`       |        VariableType.String        |          -          |
|        `Bool`        |         VariableType.Bool         |    record state    |
|       `Float`       |        VariableType.Float        |   record decimals   |
|        `Int`        |         VariableType.Int         |   record integer   |
|      `Vector2`      |       VariableType.Vector2       |          -          |
|      `Vector3`      |       VariableType.Vector3       |          -          |
| `UnityEngine.Object` |     VariableType.UnityObject     | record unity object |
|       `object`       |       VariableType.Generic       |  record any object  |

Variables with the same name are not allowed in the same AI, even if they are of different types.

Some variable type within the AI allow direct conversion:

| Target Type\Source Type | VariableType.String |          VariableType.Bool          |     VariableType.Float     |     VariableType.Int     |     VariableType.Vector2     |     VariableType.Vector3     |
| :---------------------: | :-----------------: | :----------------------------------: | :-------------------------: | :-----------------------: | :---------------------------: | :---------------------------: |
|   VariableType.String   |          -          | Convert to `true`/`false` string | Convert to `float` string | Convert to `int` string | Convert to `Vector2` string | Convert to `Vector3` string |
|    VariableType.Bool    |          x          |                  -                  |         float != 0         |         int != 0         |       vector2 != (0,0)       |      vector3 != (0,0,0)      |
|   VariableType.Float   |          x          |             bool ? 1 : 0             |              -              |        (float)int        |               x               |               x               |
|    VariableType.Int    |          x          |             bool ? 1 : 0             |         (int)float         |             -             |               x               |               x               |
|  VariableType.Vector2  |          x          |         bool ? (1,1) : (0,0)         |              x              |             x             |               -               |       (Vector2)vector3       |
|  VariableType.Vector3  |          x          |       bool ? (1,1,1) : (0,0,0)       |              x              |             x             |       (Vector3)vector2       |               -               |

> Note:
>
> `VariableType.UnityObject` and `VariableType.Generic` cannot do implicit casting unless type is specified
>
> The types and initial values of all variables are generated before the instance of the behavior tree is generated, and the types of variables cannot be changed at runtime.

Variable types in a Node :

|            |             `VariableReference`             |                          ` VariableField`                          |             - (no type) |
| :---------: | :--------------------------------------------: | :------------------------------------------------------------------: | ----------------------: |
|   `<T>`   | The location can be a variable of type <`T`> | The location can be a variable of type <`T`> or **constant** |                       - |
| Non-Generic |  The location can be a variable of any type *  |  The location can be a variable of any type* or a**constant**  | a constant of that type |

|         Declaration         |            Explanation            |
| :--------------------------: | :--------------------------------: |
|          `float`          |           float constant           |
|   `VariableField<float>`   |     float variable or constant     |
| `VariableReference<float>` |           float variable           |
|      `VariableField`      | **any** variable or constant |
|    `VariableReference`    |       **any** variable       |

> In fact, even though of Non-Generic VariableReference/VariableField allows variables of any type, the actual type of variable depends on the types allowed by the node operation. For example, the parameter of the node of the Boolean operation `Or` cannot be given a string as parameter: this is not supported.

# Get started

First create BehaviourTreeData from here :

<img src ="Documentation/Start0.png" width="800"/>

Then, find the AI Editor under the Window directory and open it. Select the Behaviour Tree Data you just created in the Behaviour Tree or directly open the file you just created, and open it through the Open AI Editor below the warning message in the inspector

![Menu](Documentation/Start4.png)![Menu](Documentation/Start5.png)

After opening the newly created BehaviourTreeData you will see this interface :

<img src ="Documentation/Start1.png" width="800"/>

At this point, there is no head node in the tree, click the Create node next to No Head Node. This window will pop up on the right

<img src ="Documentation/Start2.png" width="200"/>

Select the node you want to create (example : Sequence), click. This node will be created and set as the head node

<img src ="Documentation/Start3.png" width="800"/>

This completes the basic setup.

Introduction to AI Editor

## Node editor

<img src ="Documentation/Overview1.png" width="600"/>

General layout :

|   Left   |   Middle   |     Right     |
| :------: | :---------: | :------------: |
| Overview | Node Editor | Node Selection |

- Overview
- The overview section is an overview of the entire Behaviour Tree. The entire behavior tree will be displayed in a hierarchical manner. You can directly open the node by clicking on a node.

  <img src ="Documentation/OverviewWindow.png" width="200"/>

  > Unused nodes in the behavior tree cannot be displayed inside the hierarchy, because the hierarchy is generated by the parent-child relationship of the nodes. All unused nodes will be listed separately under the hierarchy section
  >
- Node Editor

  <img src ="Documentation/Start3.png" width="400"/>
- Node Selection

  - Node Selection will open when you need to select a Node or create a new Node
    `<img src ="Documentation/Start2.png" width="200"/>`
  - Existed Node: all existing nodes
  - New... creates a new node

## Variable Table

The variable table is used to preview all variables in the behavior tree.

<img src ="Documentation/Overview2.png" width="600"/>

## Property Window

control special properties of this behavior tree
`<img src ="Documentation/PropertyWindow.png" width="600"/>`

- Target Script The script controlled by the AI
  Specify the script that the AI will control
- Disable Action Time Limit to turn off action time setting
  The behavior tree will not force an action to end if it takes too long
- Maximum Execution Time
  If the behavior tree monitors the execution time of the action, the action that exceeds this time will be forcibly ended

# Create a custom node

If you want to create a custom node, be sure to place the node under AI/Custom/corresponding type ([here](Custom))

If the custom node does not need to use any namespace other than System, Unity, or Amlos.Module, Amlos.AI.PathFinder, you can put the Node in AI/Core/corresponding type

Custom nodes must be implemented by inheriting from these base types of nodes:

- Action
- Arithmetics
- Call
- Determine/ComaparableDetermine
- Flow (customizing new Flow nodes is strongly NOT recommended)
- Service

Please review the special requirements for each type of node

A example node implementation: [Wait(Action)](Core/Actions/Wait.cs)

```c#
//if there is no reference other than System, Unity, Amlos.Module, Amlos.AI.PathFinder, you can put the Node in the Core
using Amlos.Module;
using System;
using UnityEngine;
namespace Amlos.AI
{
    [Serializable]
    //Set the Tip in AI Editor
    [NodeTip("let Behaviour Tree wait for given time")]
    public sealed class Wait : Action
    {
    //Wait's time measurement method, real time or frame number
        public enum mode
        {
            realTime,
            frame
        }

        public Mode mode;
        public VariableField<float> time;
        private float currentTime;

        // Action.BeforeExecute()
        // Initialize before each action starts, reset currentTime to 0
        public override void BeforeExecute()
        {
            currentTime = 0;
        }

        // Action.FixedUpdate()
        // Each update update time, if the expected waiting time has been reached, end the node
        public override void FixedUpdate()
        {
            switch (mode)
            {
                caseMode.realTime:
                    currentTime += Time.fixedDeltaTime;
                    if (currentTime > time)
                    {
                        //Use End(bool) to return the result of the execution
                        End(true);
                    }
                    break;
                case Mode.frame:
                    currentTime++;

                    if (currentTime > time)
                    {
                        //Use End(bool) to return the result of the execution
                        End(true);
                    }
                    break;
                default:
                    break;
            }
        }

    }
}


```

# Debug

These are some helpful tips of debuging in AI：

1. AI Component Menu

   <img src="Documentation/Debug.png" width="600" />

   You can access the menu by click the three dots on the up-right corner

- Reload Behaviour Tree

  If you made some changes to the behaviour tree in runtime, it will not reflect to the tree. But you can use this reload method to reload the behaviour tree. So you don't have to restart the game
- Pause

  Pause the execution of the behaviour tree, which the behaviour tree will stop in its current stage
- Continue

  Continue the execution of the behaviour tree

2. DebugPrint

   [See Reference](#DebugPrint)

   Use DebugPrint node to print the variables/messages to the game console
3. Lovely Visual Studio and break point

   <img src="Documentation/Debug1.png" width="600" />

   use the `attach to unity` to debug (the green play button)

   especially useful if you are encountering crash of the engine (which could be the internal error of Unity or the AI system itself)

# Reference

This section is the documentation for all nodes

## base type

### TreeNode (base class)

base class for all nodes

````c#
//When the instance of the behavior tree is generated, initialize this node
public abstract void Initialize();

//execute the node
public abstract State Execute();

//Receive the return value of its own child node
public virtual State ReceiveReturnFromChild (bool @return);

//pass the return value to its own parent node
public virtual void End(bool @return);

//stop the execution of this node
public virtual void Stop();

//Copy the instance of the node and return a new node instance with the exact same value
public virtual TreeNode Clone();

//List a node as the next node to execute
public void SetNextExecute (TreeNode child);

//Return all direct child nodes of this node
public List<UUID> GetAllChildrenUUIDs();
````

### NodeProgress (parameters for ComponentCall nodes and ComponentAction nodes)

Used to control the execution state of a node. In ComponentAction and ComponentCall, if the specified method has this parameter, the method can control the tree by controlling NodeProgress

#### method

````c#
//Pause the execution of Behaviour Tree
public void Pause();

//Continue the execution of Behaviour Tree
public void Resume();

//End the node execution in Behaviour Tree
public void End(bool value);

//When the monoBehaviour is destroyed, end the execution of the node in the Behaviour Tree
public void RunAndReturn(MonoBehaviour monoBehaviour, bool @value);
````

#### Example:

````c#
//example: use ComponentCall to execute the Attack method in the script
public void Attack(NodeProgress progress){
	if (...){
		//Make the ComponentCall node return false
		progress.End(false);
	}
	//Make the ComponentCall node return true
	else progress.End(true);
}
````

> Don't write two methods with the same name in the script, otherwise the AI will not be able to determine which method it is.

````c#
public void MethodName (NodeProgress node);
public bool MethodName ();//ComponentCall only
public void MethodName ();
//It is illegal when the above methods appear at the same time
````

## Action Node (AI/Actions)

Performing an action sometimes requires the cooperation of an AI -controlled script

### Action (base class)

The parent class of the action type node. All Actions cannot Override `Execute`.

````c#
//If you need to implement initialization before the Execute stage, you need to Override
public virtual void BeforeExecute();

//Executed after BeforeExecute and only execute once when the action start execute
public virtual void ExecuteOnce();

//you cannot override the method Execute() of an action
//otherwise you might forget to setup the delegate calls the 3 Updates
public sealed override void Execute();

//At the same time, the execution of all Actions is implemented through the following two different Updates

//Executed at MonoBehaviour.Update()
public virtual void Update();

//Executed at MonoBehaviour.LateUpdate()
public virtual void LateUpdate();

//Executed at MonoBehaviour.FixedUpdate()
public virtual void FixedUpdate();
````

### Movement (base class)

> Note: All node that inherit from this class is not considered as part of AI Core, because it repquires more than `namespace Amlos.AI` but also other namespaces

Parent class for nodes of movement type.

Movement node is only responsible for moving to its final destination (the destination is determined by the mode)

All Movements cannot override `Update`and `LateUpdate`, because movement involves physics, and the physics system is implemented in FixedUpdate.

#### `enum Movement.Behaviour` _

mobile performance

|     Members     |        Introduction        |
| :--------------: | :-------------------------: |
|   towardPlayer   |   Rush toward the player   |
|      wander      |   Wander around aimlessly   |
| fixedDestination | Move to a fixed destination |

#### `enum Movement.PathMode`

path mode

| Members |                  Introduction                  |
| :-----: | :--------------------------------------------: |
| simple | Approaching the destination in a straight line |
|  smart  | Find the path by using a pathfinding algorithm |

> the entity may not necessarily reach the destination if `simple` mode is used as the movement mode

#### `enum Movement.WanderMode`

wandering mode

|     Members     |        Introduction        |
| :--------------: | :------------------------: |
|   selfCentered   |     Rush to the player     |
| absoluteCentered | Wandering around aimlessly |

- Parameters
- `Behaviour type`: the behavior of the movement, see [Movement.Behaviour](#enum-movementbehaviour)
- `PathMode path`: The path mode for movement, see [Movement.PathMode](#enum-movementpathmode)
- `VariableField<int> maxIdleDuration` : The maximum time the entity stays in place when moving, beyond this time, the entity will be considered unable to reach the destination due to force majeure and return false
- Wandering:
- `WanderMode wanderMode` : entity wandering mode, see [Movement.WanderMode](#enum-movementwandermode)
- `VariableField<Vector2> centerOfWander` : the absolute center of the selected point when the entity is wandering
- `VariableField<float> wanderRadius` : the wandering range, the maximum distance the entity moves each time

### Fly

flight move

- Parameters
  - `VariableField<float> speed`: flight speed
  - `VariableField<float> arrivalErrorBound`: When the entity is closer to the destination than this distance, the node will consider it has arrive the destination
  - `VariableField<float> flexibility`: the flexibility of the entity, higher the more flexible
- Return
  - `true` : when the entity reaches the destination
  - `false` : When the entity stays for too long due to force majeure, or the entity cannot find a way to the destination

### Jump

jump move

- parameters

  - `VariableField<float> jumpHeight`: The jump height of the entity
  - `VariableField<float> arrivalErrorBound`: When the entity is closer to the destination than this distance, the node will consider it has arrive the destination
  - `VariableField<float> jumpInterval`: The time between two jumps
- Return

  - `true` : when the entity reaches the destination
  - `false` : When the entity stays for too long due to force majeure, or the entity cannot find a way to the destination

### Walk

walk and move

- Parameters

  - `VariableField<float> speed`：horizontal movement speed
  - `VariableField<float> jumpHeight`：The jump height of the entity, when the entity must jump to pass obstables
  - `VariableField<float> xArrivalErrorBound`: aceptable marginal error on x axis
- Return

  - `true` : when the entity reaches the destination
  - `false` : When the entity stays for too long due to force majeure, or the entity cannot find a way to the destination

### Idle

Make the entity stop, if Idle is not used, the entity will only stop by itself through Physics2D friction or collision

- Return
  - `true` : always
  - `false` : -

### Wait

Let Behaviour Tree wait for the specified time before executing the next step

- Parameters
- `Mode mode` : wait time mode

|   Mode   |                            |
| :------: | :------------------------: |
| realTime | According to real time (s) |
|  frame  |          By frame          |

- `VariableField <float> time` : time
- Return
  - `true` : always
  - `false` : -

### ComponentAction

Repeatedly execute the method specified in the script

- Parameters
  - `string methodName` the name of the method to be executed in the script

    > The way to find this method is special, refer to the chapter[NodeProgress](#nodeprogress-parameters-for-ComponentCall-nodes-and-ComponentAction-nodes)
    >
  - `ActionCallTime actionCallTime`The time when the method was executed, UpdateEndType must be `UpdateEndType.byMethod`

| ActionCallTime | Explanation                                    |
| :------------- | :--------------------------------------------- |
| Update         | Executed at `MonoBehaviour.Update ()`        |
| FixedUpdate    | Executed when `MonoBehaviour.FixedUpdate ()` |
| Once           | Executed only once at the beginning            |

> If ActionCallTime is specified as `ActionCallTime.Once`

- `UpdateEndType endType` The way the Action ends

| UpdateEndType | Explanation                                                                         |
| :------------ | :---------------------------------------------------------------------------------- |
| byCounter     | End the Action when `count` is executed                                           |
| byTimer       | End the Action after `duration` times                                             |
| byMethod      | End the Action within the specified method return (must use `NodeProgress.End()`) |

> ComponentAction cannot accept a method with no parameter `NodeProgress` if the end method of the specified Action is byMethod, because then the Action will not end

- `VariableField<float> duration` The duration of the Action (time)
- `VariableField<int> count` The duration of the Action
- Return

  - `true` : when call is complete
  - `false` : when ComponentCall cannot find the function

## Arithmetic node (AI/Arithmetic)

Perform operations on variables in the behaviour tree
The goal of this node type is trying to resolve issues with variable operations / transfer non-boolean result accross the behaviour tree. So in general, the parameter of Arithmetic nodes should be only `Variables` or constant [See also: Variables](#variable)

```c#
//initialize the node
public override void Initialize();

//Execute the node
public override void Execute();

//you cannot override End or Stop for the node, because Arithmetic nodes are there to provide calculation only
public sealed override void End();
public sealed override void Stop();
```

### Arithmetic (base class)

[code](Arithmetic/Arithmetic.cs)

### Absolute

absolute value
absolute value

- Parameters

  - `a` input value (int/float)
  - `result` return value : |a|
- Return

  - `true` : Completion of operation
  - `false`:`a` is not an int/float

### Add

perform addition of two int/float
addition

perform concatenation on at least one String
concatenation

- Parameters

  - `a` input value (int/float/String)
  - `b` input value (int/float/String)
  - `result` return value : a+b
- Return

  - `true` : Completion of operation
  - `false`:`a` or `b` has a bool

### And

AND gate
logical and

- Parameters

  - `a` input value (mandatory bool)
  - `b` input value (mandatory bool)
- Return

  - the value of `a` AND `b`

### Arccosine

Inverse of cosine
arccos

- Parameters

  - `a` input value (int/float)
  - `result` return value : arccos (a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not in domain or `a` is not an int/float

### Arcsine

Inverse operation of sine
arcsin

- Parameters

  - `a` input value (int/float)
  - `result` return value : arcsin (a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not in domain or `a` is not an int/float

### Arctangent

Inverse operation of tangent
arctan

- Parameters

  - `a` input value (int/float)
  - `result` return value : arctan(a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not an int/float

### Arctangent2

Inverse operation of tangent (handling special case : tangent = ±∞)
arctan

- Parameters

  - `a` input value (int/float)
  - `b` input value (int/float)
  - `result` return value : arctan(a/b)
- Return

  - `true` : Completion of operation
  - `false`:` a``b` are both 0 or ` a``b` are not int/float

### Compare

compare the size of two variables

- Parameters

  - `a` input value (int/float)
  - `b` input value (int/float)
  - `Mode` input value : less(<), lessOrEquals (<=), equals(=), greaterOrEquals (>=), greater(>)
- Return

  - `a`b` are both int/float and the comparison result is returned
  - `false`:`a` or `b` are not int/float

### Copy

copy a value

- Parameters

  - `from` input value (int/float/String/bool)
  - `to` return value : to = from
- Return

  - `true` : copy complete

### Cosine

cosine
cos

- Parameters

  - `a` input value (int/float)
  - `result` return value : cos(a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not an int/float

### Divide

Perform integer division on two ints
integer division
perform real division on at least one float
real number division

- Parameters

  - `a` input value (int/float)
  - `b` input value (int/float)
  - `result` return value : a/b
- Return

  - `true` : Completion of operation
  - `false`:`b` is 0 or ` a`b` is not an int/float

### Equals

are two variables equal

- Parameters

  - `a` input value (int/float/String/bool)
  - `b` input value (int/float/String/bool)
- Return

  - `true`: the values of `a` and `b` are equal
  - `false`: the values of `a` and `b` are not equal or `a` and `b` are not the same type of variable

### GetValue

get the value of a variable

- Parameters

  - `a` input value (int/float/String/bool)
  - `result`return value : the value of `a`
- Return

  - `true` : Completion of operation

### Multiply

perform multiplication on two int/float: multiplication

Perform String multiplication for a String and an int: Repeat this String several times

- Parameters

  - `a` input value (int/float/String)
  - `b` input value (int/float/String)
  - `result` return value : a*b
- Return

  - `true` : Completion of operation
  - `false`:` a``b` is not two int/float or a String and an int

### Or

OR gate
logical or

- Parameters

  - `a` input value (mandatory bool)
  - `b` input value (mandatory bool)
- Return

  - the value of `a`OR `b`

### SetValue

assign a value to a variable

- Parameters

  - `a` input value (int/float/String/bool)
  - `value`input value : the value assigned to `a`
- Return

  - `true` : Completion of operation
  - `false`: the value of `value`cannot be assigned to `a`

### Sine

Sine
sin

- Parameters

  - `a` input value (int/float)
  - `result` return value : sin(a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not an int/float

### SquareRoot

Prescribing
sqrt

- Parameters

  - `a` input value (int/float)
  - `result` return value : √a
- Return

  - `true` : Completion of operation
  - `false`:`a`<0 or `a` is not an int/float

### Subtract

subtraction

Only allows int, float, Vector2, and Vector3

- Parameters

  - `a` input value (int/float)
  - `b` input value (int/float)
  - `result` return value : ab
- Return

  - `true` : Completion of operation
  - `false`:` a``b` is not an int/float

### Tangent

Tangent
tan

- Parameters

  - `a` input value (int/float)
  - `result` return value : tan(a)
- Return

  - `true` : Completion of operation
  - `false`:`a` is not an int/float

### VectorComponent

[Code](Nodes\Arithmetics\VectorComponent.cs)

Get a component

- Parameters

  - `VariableField vector` Input Vector
- Return

  - `true` : Complete
  - `false` : Failed to get component

## Execution node (AI/Calls)

### Call (base class)

[Code](Core/Calls/Call.cs) `<br>`

The goal of having this node type is for controlling some other component/the target component. These type of code can execute some functions such like switch animations, execute a method on controlling component

```c#
public class Call : TreeNode {
  //Nothing sepcial about node call, same as its parent
}
```

### ComponentCall

[Code](Core/Calls/ComponentCall.cs) `<br>`
Execute the specified method in the script

- Parameters `string methodName` the name of the method to be executed in the script

  > The way to find this method is special, refer to the chapter [NodeProgress](#nodeprogress applies to ComponentCall nodes and ComponentAction nodes)
  >
- Return

  - `true` : when call is complete
  - `false` : when ComponentCall cannot find the function

### Instantiate

[Code](Core/Calls/Instantiate.cs)

Generate an instance of Prefab

- Parameters
- `AssetReference<GameObject> original`: Prefab
- `ParentMode parentOfObject`: the parent of the new GameObject

| ParentMode |                                                                                    |
| :--------: | :---------------------------------------------------------------------------------: |
|    self    |        The newly generated Game Object will be under the current Game Object        |
|   parent   | The newly generated Game Object is under the same parent as the current Game Object |
|   global   |           The newly generated Game Object will be directly in the global           |

- `OffsetMode offsetMode`: The position of the new GameObject

  |  OffsetMode  |                                                                          |
  | :----------: | :-----------------------------------------------------------------------: |
  |    center    |       The newly generated GameObject will be located at the center       |
  | centerOffset | The newly generated Game Object will be located at the center + an offset |
  | worldOffset |             The newly generated Game Object will be at offset             |
- `Vector3 offset`: offset
- Return

  - `true` : if prefab is valid
  - `false` : if prefab is invalid

### DebugPrint

[Code](Core/Calls/DebugPrint.cs)

A Debug-only node that prints message to the console

Use this Node to print values of variables in the behaviour tree

- Parameters:
  - `VariableField message`: the variable/constant this node should print to the game console
  - `bool returnValue`: the return value of this node (in the behaviour tree)

## Determines node (AI/Determines)

Nodes that determine about the situation in the game scene

There are 2 different type of determine, one is the `Determine`, and the other one is the `ComparableDetermine`.

The `Determine` can only make assertion, for example, the return of Determine Node `IsPlayingAnimation` can only be `true` or `false`.

The `ComparableDetermine` can not just the assertion, but also store the data it get (player position etc) and compare the current value and expected value (if they are comparable).

> all Determines should not have any child nodes

### Determine (base class)

[Code](Determines/Determine.cs)
`<br>`
The parent class of the node of the determine type

```c#
public abstract class Determine : DetermineBase{
  //the result to be stored, is determine is set to store result
  public VariableReference<bool> result;

  //the method to override to impliment the node
  public abstract bool GetValue();

  //cannot override execute because the execution is defined already
  public sealed override void Execute();
}

```

### ComparableDetermine `<T>` (base class)

[Code](Core/Determines/Determine.cs)
`<br>`
The parent class of the node of the determine type

```c#
public abstract class ComparableDetermine<T> : DetermineBase {
  //whether to compare the data
  public bool compare = true;
  //the compare sign (>, =, < etc)
  public CompareSign mode;
  //the expect value
  public VariableField<T> expect;
  //the result to be stored, is determine is set to store 
  public VariableReference<T> result;
  //the compare result to be stored, is determine is set to store 
  public VariableReference<bool> compareResult;

  //the method to override to impliment the node
  public abstract T GetValue();

  //cannot override execute because the execution is defined already
  public sealed override void Execute();
}
```

### DistanceToPlayer

> Note: All node that inherit from this class is not considered as part of AI Core, because it repquires more than `namespace Amlos.AI` but also other namespaces

[Code](Core/Determines/DistanceToPlayer.cs)
<\br>

- Parameters
- Return
  - `true` :
  - `false` :

### IsPlayingAnimation

[Code](Core/Determines/IsPlayingAnimation.cs)
<\br>

- Parameters
- Return
  - `true` :
  - `false` :

## Flow node (AI/Flow)

Flow nodes are suitable for the execution of the control tree

### Always

return a fixed value/variable

- Parameters
  - `TreeNode node`
    execution nodeThe node will always be executed But his return value will be ignored
  - `VariableField <bool > returnValue`
    The return value to be returned by the node
- Return
  - `true`: when returnValue is `true`
  - `false`: when returnValue is `false`

### Condition

Determine which node to execute according to Condition

- Parameters
  - `TreeNode condition`
    condition node
  - `TreeNode trueNode`
    execution node
    Executed when the condition node execution result is True
  - `TreeNode falseNode`
    execution node
    Executed when the condition node execution result is False
- Return
  - `true`: returns `true` when executing the node
  - `false`: returns `false` when executing the node

### Decision

When the execution result of one of the child nodes is true, the node ends

- Parameters
  - `List< TreeNode >events`
    all child nodes that will be tried
    All nodes in the list will be executed in order If the return value of the currently executing node is `false`, the next node in Events will be executed until the currently executing child node scope value is `true`
- Return
  - `true`: when any child node returns `true`
  - `false`: no node returns `true`

### Inverter

Invert the return value of a node

- Parameters
  - `TreeNode node`
    execution node
- Return
  - `true`: returns `false` when executing the node
  - `false`: returns `true` when executing the node

### Loop

Loop through child nodes

> Attention! Although the Loop can be completed instantaneously, when the Loop has no events, the node will pause for 1 frame to prevent the condition from being executed infinitely. When a Loop is in the Service, no event will return false directly to the Loop

> According to the above characteristics, Loop can be used as Wait While at the same time.

- Parameters
- `LoopType  loopType`
  Loop type
  There are three types :
  - For : Fixed number of cycles
  - While : loop when `condition`returns `true`
- DoWhile : execute a loop first, and continue the loop when `condition`returns `true`
- `VariableField <int> loopCount (For-Loop only)`
  number of executions
- `TreeNode condition (While-Loop/DoWhile -Loop only)`
  condition node
- `List< TreeNode >events`
  child node list
- Return
  - `true`: almost always
  - `false` : only when the node appears in the Service without any event

### Pause

Pause behavior tree execution

Not sure why you want to do this, but you can

- parameters
  - None
- return
  - None, the behavior tree will be directly paused and never return

### Probability

Randomly select a child node and execute it, the probability of the byte point being selected is based on the specified weight

- Parameters
  - `List<EventWeight> events`
    All possible executions of child nodes and the weights at which the child nodes are selected
  - `EventWeight`
    - `weight` node is selected weight
    - `node` node
    - `Weight` the weight performed by this node
- Return
  - `true`: Returns True when the child node node is executed
  - `false` : Returns False when the child node node is executed

### Sequence

All child nodes are executed in order, regardless of the return value of the child node.

- Parameters
  - `List<TreeNode> events`: all child nodes that will be tried
    Events will be executed sequentially Regardless of the return value of the child node, the Sequence will continue the execution of the next node
- Return
  - `true`: always
  - `false` :-

## Service Node (AI/Service)

The service node can control the node execution process

> All service nodes and their children must be transient nodes, for example : an Action cannot be in a Service, because an Action will take at least one frame to execute.

Service nodes cannot be added directly to the tree, they can only be added on a non- Service node.

### Break

Terminate the execution of a node

- Parameters
  - `TreeNode condition`
    condition node
    When the condition result is true, the behavior tree will return to the node to which the Service is bound
    The behavior tree will re-execute the node to which the Service is bound, that is, the node can reset the behavior tree
- Return
  - `true`: always
  - `false` :-

## Attribute Attribute

### NodeTipAttribute [code](Core/Attributes/NodeTipAttribute.cs)

Add a comment to a node to display in AIEditor

### AllowServiceCallAttribute

Allow the Service routine to execute this node

### DoNotReleaseAttribute

Forbid the node to become a officially released node (forbid the node to appear in the create node menu)

### TypeExcludeAttribute

Restrict the type of the generic variable, the types in the parameter will be excluded

### TypeLimitAttribute

Restrict the type of generic variables, allowing only the types in the parameter to be selected

## Editor area `namespace Amlos.AI.Editor`

> Attention! All scripts under this namespace are only allowed to be used in the Editor, which means that they cannot exist in the game after the game is compiled.

### CustomNodeDrawerBase [code](Editor/CustomNodeDrawers.cs)

all NodeDrawers, providing various tools to draw a node

### DefaultDrawer [code](Editor/DefaultNodeDrawer.cs)

Default Node Painter

> When a node does not have a drawer set, the node is drawn by the default drawer

### CustomNodeDrawerAttribute [code](Editor/CustomNodeDrawerAttribute.cs)

Customize the Attribute of Node Drawer, for example :

````c#
[CustomNodeDrawer(typeof(Always))]
public class AlwaysDrawer : CustomNodeDrawerBase
{
...
}
````

custom draw script responsible for drawing the node Always

### AIEditor [code](Editor/AIEditor.cs)

AI Editor window

</details>

<details>
  <summary>中文版本</summary>
# Library-of-Meialia AI

这是项目 Library of Meialia (LOM) 所使用的AI的文档

(ZH|[EN](./DOC_EN.md))

本AI系统使用 [Behaviour Tree](https://en.wikipedia.org/wiki/Behavior_tree_%28artificial_intelligence,_robotics_and_control%29) (行为树) 的结构

# 重要概念

## AI (MonoBehaviour)

[Code](AI.cs)
AI Component为运行AI的脚本,给一个 `gameObject`添加一个AI 并且给AI指定一个 `BehaviourTreeData` 以运行指定的行为树

## BehaviourTreeData (ScriptableObject)

[Code](BehaviourTreeData.cs)
Behaviour Tree Data 储存一个AI运行所需要的数据,通过目录 `Create/Library of Meialia/AI/Behaviour Tree`创建
请通过 `AI Editor` 编辑AI

> 你可以直接在Unity Inspector中打开一个Behaviour Tree Data,但是你只能看到被序列化后的每个节点,不推荐直接对序列化的数据进行编辑.
>
> 如果你在Inspector中打开Behaviour Tree Data, Inspector的最上面将警告你不要直接编辑该Asset的内容,并且会有一个Button可以直接打开AI Editor

## AIEditor (Editor Window)

[Code](Editor/AIEditor.cs)
AI Editor 为AI 编辑窗口,由节点编辑器与变量表组成

## BehaviourTree (Class)

[Code](BehaviourTree.cs)
`class BehaviourTree` 为AI的核心部分,负责整个AI的流程控制

当行为树从未被执行(游戏开始)或者执行结束,AI Component将在下一次Update前开始新一轮的行为树的执行

## TreeNode (Class)

[Code](TreeNode.cs)
节点的基类型，每一个节点都告诉AI需要在这个节点的时候做什么 `<br>`
节点的执行方式由其子节点的返回值控制,行为树的每一节点在执行后将给它的父节点一个 `bool`返回值:

- `true` 当节点执行结束 结果为真
- `false` 当节点执行结束 结果为假

如果节点没有返回值,Behaviour Tree 将一直等待该节点提供返回值

### 头(根节点)

根节点为整个行为书的入口.行为树每次执行时都将从这一节点开始执行

## Variable 变量

当前支持六种不同的变量

|          类型          | [VariableType](Variable/Variable.cs) |         作用         |
| :--------------------: | :-------------------------------: | :-------------------: |
|       `string`       |        VariableType.String        |           -           |
|        `bool`        |         VariableType.Bool         |       记录状态       |
|       `float`       |        VariableType.Float        |       记录小数       |
|        `int`        |         VariableType.Int         |       记录整数       |
|      `Vector2`      |       VariableType.Vector2       |           -           |
|      `Vector3`      |       VariableType.Vector3       |           -           |
| `UnityEngine.Object` |     VariableType.UnityObject     | 记录Unity内部的Object |
|       `object`       |       VariableType.Generic       |   记录任意类型变量   |

在同一个AI中不允许出现同名的变量,即使类型不同.

AI内的部分变量允许直接进行转化：

|  目标类型\来源类型  | VariableType.String |         VariableType.Bool         |    VariableType.Float    |   VariableType.Int   |    VariableType.Vector2    |    VariableType.Vector3    |
| :------------------: | :-----------------: | :-------------------------------: | :----------------------: | :------------------: | :------------------------: | :------------------------: |
| VariableType.String |          -          | 转化为 `true`/`false`的字符串 | 转化为 `float`的字符串 | 转化为 `int`字符串 | 转化为 `Vector2`的字符串 | 转化为 `Vector3`的字符串 |
|  VariableType.Bool  |          x          |                 -                 |        float != 0        |       int != 0       |      vector2 != (0,0)      |     vector3 != (0,0,0)     |
|  VariableType.Float  |          x          |           bool ? 1 : 0           |            -            |      (float)int      |             x             |             x             |
|   VariableType.Int   |          x          |           bool ? 1 : 0           |        (int)float        |          -          |             x             |             x             |
| VariableType.Vector2 |          x          |       bool ? (1,1) : (0,0)       |            x            |          x          |             -             |      (Vector2)vector3      |
| VariableType.Vector3 |          x          |     bool ? (1,1,1) : (0,0,0)     |            x            |          x          |      (Vector3)vector2      |             -             |

> 注意:
>
> `VariableType.UnityObject` 与 `VariableType.Generic` 在不确定类型的情况下无法进行 Cast
>
> 所有的变量的类型与初始值都在行为树的实例生成前就已经生成,变量的类型不可以在运行的时候更改.

Variable在一个Node中的种类:

|            |        `VariableReference`        |                  `VariableField`                  |  - (无类型)  |
| :---------: | :---------------------------------: | :-------------------------------------------------: | :----------: |
|   `<T>`   | 该位置可以是一个类型为<`T`>的变量 | 该位置可以是一个类型为<`T`>的变量或**常量** |      -      |
| Non-Generic |     该位置可以是任意类型*的变量     |     该位置可以是任意类型*的变量或**常量**     | 该类型的常量 |

|             声明             |           解释           |
| :--------------------------: | :----------------------: |
|          `float`          |        float常量        |
|   `VariableField<float>`   |     float变量或常量     |
| `VariableReference<float>` |        float变量        |
|      `VariableField`      | **任何**变量或常量 |
|    `VariableReference`    |    **任何**变量    |

> 事实上,即使Non-Generic的位置允许给任意类型的变量,但是实际情况要根据节点运算时允许的类型来进行.例如,Boolean运算 `Or`的节点的参数不可以给出一个string:这样是不受支持的.

# 开始使用

先从此处创建BehaviourTreeData:

<img src="Documentation/Start0.png" width="800" />

然后,在Window目录底下找到AI Editor并打开.在Behaviour Tree中选中你刚刚创建的Behaviour Tree Data或者直接打开刚刚创建的文件,通过inspector中的警告信息下方的Open AI Editor打开

![菜单](Documentation/Start4.png)![菜单](Documentation/Start5.png)

在打开新建的BehaviourTreeData后你将看到这样的界面:

<img src="Documentation/Start1.png" width="800" />

此时树没有头部节点,点击No Head Node边上的创建节点.右侧会弹出这样的窗口

<img src="Documentation/Start2.png" width="200" />

选择你想要创建的节点(举例:Sequence),点击.这个节点将被创建并且设置为头节点

<img src="Documentation/Start3.png" width="800" />

这样基础设置就完成了.

# AI Editor 介绍

## 节点编辑器

<img src="Documentation/Overview1.png" width="600" />

大致布局:

|   Left   |   Middle   |     Right     |
| :------: | :---------: | :------------: |
| Overview | Node Editor | Node Selection |

- Overview

  - overview部分是整个Behaviour Tree的总览图,整个行为树将以一个hierarchy的方式显示.可以通过点击一个节点直接打开该节点。

  <img src="Documentation/OverviewWindow.png" width="200" />

  > 行为树中未被使用的节点无法显示在hierarchy中,因为hierarchy是通过节点的父子关系生成的.所有未被使用的节点将会在hierarchy底下单独列出
  >
- Node Editor

  通过Node Editor来设置每个节点的参数

  <img src="Documentation/Start3.png" width="400" />
- Node Selection

  - Node Selection 会在需要选择一个Node或者创建一个新的Node的时候打开

    <img src="Documentation/Start2.png" width="200" />
  - Existed Node: 所有现有的节点
  - New... 创建新的节点

## Variable Table 变量表

变量表用于预览该行为树中所有变量.
`<img src="Documentation/Overview2.png" width="600" />`

## Property窗口

控制该行为树的特殊属性
`<img src="Documentation/PropertyWindow.png" width="600" />`

- Target Script 该AI所控制的脚本 `<br>`
  指定AI会去控制的脚本
- Disable Action Time Limit 关闭行动时间设置 `<br>`
  行为树将不会管行动执行过久而强行结束该行动
  - Maximum Execution Time 最长执行时间 `<br>`
    如果行为树监视行动执行时长，超过该时长的行动将被强行结束

# 创建一个自定义节点

如果想创建一个自定义节点，请务必将该节点放在AI/Custom/<对应类型>下方
如果自定义的节点不需要用到任何System,Unity,或者Amlos.Module,Amlos.AI.PathFinder以外的namespace则可以将该Node放在AI/Core/<对应类型>内

自定义节点可以通过继承节点的几个基类型来实现：

- Action 动作
- Arithmetics 运算
- Call 执行
- Determine/ComaparableDetermine 推断
- Flow 流程节点（不推荐自定义新流程节点）
- Service 服务

请查看每一个类型的节点的特殊要求

参考例子 [Wait(Action)](Core/Actions/Wait.cs)

```c#
//不需要用到System,Unity,或者Amlos.Module,Amlos.AI.PathFinder外的节点
//则可以将该Node放在Core内
using Amlos.Module;
using System;
using UnityEngine;

namespace Amlos.AI
{
    [Serializable]
	//设置AI Editor内的Tip
    [NodeTip("let Behaviour Tree wait for given time")]
    public sealed class Wait : Action
    {
		//Wait的时间计量法，现实时间或者帧数
        public enum Mode
        {
            realTime,
            frame
        }

        public Mode mode;
        public VariableField<float> time;
        private float currentTime;

		// Action.BeforeExecute()
		// 在action每次开始前初始化，将currentTime重置为0
        public override void BeforeExecute()
        {
            currentTime = 0;
        }

		// Action.FixedUpdate()
		// 每次update更新时间，如果已经到达预期等待时间则结束该node
        public override void FixedUpdate()
        {
            switch (mode)
            {
                case Mode.realTime:
                    currentTime += Time.fixedDeltaTime;
                    if (currentTime > time)
                    {
						//用End(bool) 返回执行的结果
                        End(true);
                    }
                    break;
                case Mode.frame:
                    currentTime++;

                    if (currentTime > time)
                    {
						//用End(bool) 返回执行的结果
                        End(true);
                    }
                    break;
                default:
                    break;
            }
        }

    }
}
```

## Debug

以下工具对于行为树的Debug很具有帮助：

1. AI 组件菜单

   <img src="Documentation/Debug.png" width="600" />

   您可以通过单击右上角的三个点来访问菜单

- Reload Behaviour tree

  如果您在运行时对行为树进行了一些更改，它不会反映到树中。但是你可以使用这个 reload 方法来重新加载行为树。所以你不必重新开始游戏
- Pause

  暂停行为树的执行，行为树将在当前阶段停止
- Continue

  继续执行行为树

2. DebugPrint

   [参考资料](#DebugPrint)

   使用 DebugPrint 节点将变量/消息打印到游戏控制台
3. 可爱的Visual Studio和断点

   <img src="Documentation/Debug1.png" width="600" />

   使用 `附加到Unity` 进行调试

   如果您遇到引擎崩溃（可能是 Unity 的内部错误或 AI 系统本身）特别有用

   (比如写寻路算法的时候导致卡死之类的)

# 参考

此部分为所有节点的文档

## 基础类型

### TreeNode (基类)

所有节点的基类

```c#
// 当行为树的实例生成的时候,对这个节点进行初始化
public abstract void Initialize();

// 执行该节点
public abstract State Execute();

// 接收自己的子节点的返回值
public virtual State ReceiveReturnFromChild(bool @return);

// 将返回值传给自己的父节点
public virtual void End(bool @return);

// 停止该节点的执行
public virtual void Stop();

// 复制该节点的实例,返回一个值完全相同的新节点实例
public virtual TreeNode Clone();

// 将一节点列为下一个执行的节点
public void SetNextExecute(TreeNode child);

// 返回该节点所有直接的子节点
public List<UUID> GetAllChildrenUUIDs();
```

### NodeProgress（适用于ComponentCall节点和ComponentAction节点的参数）

用于控制一个节点的执行状态。在ComponentAction与ComponentCall中，被指定的方法如果具有该参数，则该方法可以通过控制NodeProgress来实现对树的控制

#### 方法

```c#
//暂停Behaviour Tree的执行
public void Pause();

//继续Behaviour Tree的执行
public void Resume();

//结束该节点在Behaviour Tree中执行
public void End(bool value);

//当monoBehaviour被销毁后，结束该节点在Behaviour Tree中执行
public void RunAndReturn(MonoBehaviour monoBehaviour, bool @value);
```

#### 举例：

```c#
//example: 用ComponentCall来执行脚本中的Attack方法
public void Attack(NodeProgress progress){
	if(...){
		//使得ComponentCall节点返回false
		progress.End(false);
	}
	//使得ComponentCall节点返回true
	else progress.End(true);
}
```

> 不要在脚本内写两个同名的方法，否则AI无法确定是哪个方法。

```c#
public void MethodName(NodeProgress node);
public bool MethodName(); //仅ComponentCall
public void MethodName();
//以上方法同时出现时非法的
```

## 行动节点 (AI/Actions)

执行一个动作，有时候需要AI所控制的脚本的配合

### Action (基类)

行动类型的节点的父类，所有的Action无法Override `Execute`，

```c#
//如果需要实现在Execute阶段前的初始化，需要Override 
public virtual void BeforeExecute();

//在BeforeExecute之后执行，并且只在action开始执行时执行一次
public virtual void ExecuteOnce();

//你不能override一个Action的Execute()方法
//否则你可能会忘记设置delegate调用 3 update
public sealed override void ExecuteOnce();
//同时，所有的Action的执行都是通过以下两种不同的Update实现的

//在MonoBehaviour.Update时执行
public virtual void Update();

//在MonoBehaviour.LateUpdate时执行
public virtual void LateUpdate();

//在MonoBehaviour.FixedUpdate()时执行
public virtual void FixedUpdate();
```

### Movement (基类)

> 注意：从这个类继承的所有节点不被视为 AI Core 的一部分，因为它需要的不仅有 `namespace Amlos.AI`，还需要其他namespace

移动类型的节点的父类。

Movement节点只负责移动到它的最终目的地（目的地由模式决定）

所有的Movement都无法override `Update`与 `LateUpdate`，因为移动涉及物理，而物理系统是在FixedUpdate中实现的。

#### `enum Movement.Behaviour`

移动表现

|       成员       |        介绍        |
| :--------------: | :----------------: |
|   towardPlayer   |      冲向玩家      |
|      wander      | 在附近漫无目的游走 |
| fixedDestination |  向固定目的地移动  |

#### `enum Movement.PathMode`

路径模式

|  成员  |               介绍               |
| :----: | :------------------------------: |
| simple |          直线接近目的地          |
| smart | 使用寻路算法找到到达目的地的方法 |

> 如果使用 `simple`作为移动模式，实体不一定可以到达目的地

#### `enum Movement.WanderMode`

游荡模式

|       成员       |        介绍        |
| :--------------: | :----------------: |
|   selfCentered   |      冲向玩家      |
| absoluteCentered | 在附近漫无目的游走 |

- 参数
  - `Behaviour type`: 移动的表现，见[Movement.Behaviour](#enum-movementbehaviour)
  - `PathMode path`: 移动的路径模式，见[Movement.PathMode](#enum-movementpathmode)
  - `VariableField<int> maxIdleDuration`: 实体移动时停留在原地的最长时间，超过该时间，实体将被认定因为不可抗力无法到达目的地并且返回false
  - 游荡：
    - `WanderMode wanderMode`：实体游荡模式，见[Movement.WanderMode](#enum-movementwandermode)
    - `VariableField<Vector2> centerOfWander`：实体游荡时选点的绝对中心
    - `VariableField<float> wanderRadius`：游荡范围，实体每次最远移动距离

### Fly

飞行移动

- 参数
  - `VariableField<float> speed`: 飞行速度
  - `VariableField<float> arrivalErrorBound`：当实体接近目的地小于该距离时，节点将认为已到达目的地
  - `VariableField<float> flexibility`: 飞行的机动性，越高机动性越高
- 返回
  - `true` : 当实体到达目的地
  - `false` : 当实体因为不可抗力滞留过久，或者实体找不到到达目的地的路径

### Jump

跳跃移动

- 参数

  - `VariableField<float> jumpHeight`: 跳跃高度
  - `VariableField<float> arrivalErrorBound`：当实体接近目的地小于该距离时，节点将认为已到达目的地
  - `VariableField<float> jumpInterval`: 每次跳跃间隔时间
- 返回

  - `true` : 当实体到达目的地
  - `false` : 当实体因为不可抗力滞留过久，或者实体找不到到达目的地的路径

### Walk

行走移动

- 参数

  - `VariableField<float> speed`：移动速度
  - `VariableField<float> jumpHeight`：跳跃高度，当走路遇到障碍物时的最高跳跃高度
  - `VariableField<float> xArrivalErrorBound`: x轴可接受的误差
- 返回

  - `true` : 当实体到达目的地
  - `false` : 当实体因为不可抗力滞留过久，或者实体找不到到达目的地的路径

### Idle

使实体停下，如果不使用Idle，实体将只能通过Physics2D的摩擦力或者碰撞自己停下

- 返回
  - `true` : 总是
  - `false` : -

### Wait

让Behaviour Tree等待指定时间再执行下一步

- 参数

  - `Mode mode`: 等待时间模式

  |   Mode   |                  |
  | :------: | :--------------: |
  | realTime | 按照真实时间 (s) |
  |  frame  |      按照帧      |


  - `VariableField<float> time`:时间
- 返回

  - `true` : 总是
  - `false` : -

### ComponentAction

重复执行脚本中指定方法

- 参数

  - `string methodName` 脚本中被执行的方法的名称

  > 该方法的寻找方式较为特殊，参考章节 [NodeProgress](#nodeprogress适用于ComponentCall节点和ComponentAction节点)
  >

  - `ActionCallTime actionCallTime` 方法被执行的时间，UpdateEndType必须为 `UpdateEndType.byMethod`

  | ActionCallTime | 解释                                         |
  | :------------- | :------------------------------------------- |
  | Update         | 在 `MonoBehaviour.Update()`的时候执行      |
  | FixedUpdate    | 在 `MonoBehaviour.FixedUpdate()`的时候执行 |
  | Once           | 仅在开始时执行一次                           |


  > 如果指定ActionCallTime为 `ActionCallTime.Once`，
  >

  - `UpdateEndType endType` 该Action结束的方式

  | UpdateEndType | 解释                                                             |
  | :------------ | :--------------------------------------------------------------- |
  | byCounter     | 当执行完 `count`次数后的时候结束该Action                       |
  | byTimer       | 在经过 `duration`次数后的时候结束该Action                      |
  | byMethod      | 在指定方法返回内结束该Action （必须通过 `NodeProgress.End()`） |

  > 如果指定的Action的结束方式为byMethod，则ComponentAction不可以接受一个没有参数 `NodeProgress`的方法，因为这样该Action将无法结束
  >

  - `VariableField<float> duration` 该Action的持续时长(时间)
  - `VariableField<int> count` 该Action的持续次数
- 返回

  - `true` : 当可以执行该方法
  - `false` : 当无法执行指定方法的时候

## 运算节点 (AI/Arithmetic)

进行树中变量的运算
这种节点类型是为了在行为树中解决变量运算/传输非布尔值结果。一般情况下，算术节点的参数应该只有 `Variables` 或常量 [另见：变量](#variable)

### Arithmetic (基类)

[code](Arithmetic/Arithmetic.cs)

```c#
//initialize the node
public override void Initialize();

//Execute the node
public override void Execute();

//you cannot override End or Stop for the node, because Arithmetic nodes are there to provide calculation only
public sealed override void End();
public sealed override void Stop();
```

### Absolute

绝对值
absolute value

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : |a|
- 返回

  - `true` : 运算完成
  - `false` : `a`不是int/float

### Add

对两个int/float执行加和
addition

对至少一个String执行串接
concatenation

- 参数

  - `a` 输入值(int/float/String)
  - `b` 输入值(int/float/String)
  - `result` 返回值 : a+b
- 返回

  - `true` : 运算完成
  - `false` : `a`或 `b`有一个bool

### And

与门
logical and

- 参数

  - `a` 输入值(强制bool)
  - `b` 输入值(强制bool)
- 返回

  - `a`AND `b`的值

### Arccosine

余弦的逆运算
arccos

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : arccos(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`不在定义域内或 `a`不是int/float

### Arcsine

正弦的逆运算
arcsin

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : arcsin(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`不在定义域内或 `a`不是int/float

### Arctangent

正切的逆运算
arctan

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : arctan(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`不是int/float

### Arctangent2

正切的逆运算(处理特殊情况:正切值 = ±∞)
arctan

- 参数

  - `a` 输入值 (int/float)
  - `b` 输入值 (int/float)
  - `result` 返回值 : arctan(a/b)
- 返回

  - `true` : 运算完成
  - `false` : `a``b`均为0或 `a``b`不是int/float

### Compare

比较两个变量的大小

- 参数

  - `a` 输入值 (int/float)
  - `b` 输入值 (int/float)
  - `Mode` 输入值 : less(<), lessOrEquals(<=), equals(=), greaterOrEquals(>=), greater(>)
- 返回

  - `a``b`均为int/float则返回比较结果
  - `false` : `a`或 `b`不是int/float

### Copy

复制一个值

- 参数

  - `from` 输入值 (int/float/String/bool)
  - `to` 返回值 : to = from
- 返回

  - `true` : 复制完成

### Cosine

余弦
cos

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : cos(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`不是int/float

### Divide

对两个int执行整数除法
integer division
对至少一个float执行实数除法
real number division

- 参数

  - `a` 输入值(int/float)
  - `b` 输入值(int/float)
  - `result` 返回值 : a/b
- 返回

  - `true` : 运算完成
  - `false` : `b`为0或 `a``b`不是int/float

### Equals

两个变量是否相等

- 参数

  - `a` 输入值(int/float/String/bool)
  - `b` 输入值(int/float/String/bool)
- 返回

  - `true` : `a`与 `b`的值相等
  - `false` : `a`与 `b`的值不相等或 `a`与 `b`不是同一类变量

### GetValue

获取一个变量的值

- 参数

  - `a` 输入值(int/float/String/bool)
  - `result` 返回值 : `a`的值
- 返回

  - `true` : 运算完成

### Multiply

对于两个int/float执行乘法
multiplication
对于一个String和一个int执行String multiplication
将这个String重复写出若干次

- 参数

  - `a` 输入值(int/float/String)
  - `b` 输入值(int/float/String)
  - `result` 返回值 : a*b
- 返回

  - `true` : 运算完成
  - `false` : `a``b`不是两个int/float或一个String一个int

### Or

或门
logical or

- 参数

  - `a` 输入值(强制bool)
  - `b` 输入值(强制bool)
- 返回

  - `a`OR `b`的值

### SetValue

将一个值赋给一个变量

- 参数

  - `a` 输入值(int/float/String/bool)
  - `value` 输入值 : 赋给 `a`的值
- 返回

  - `true` : 运算完成
  - `false` : `value`的值不能赋给 `a`

### Sine

正弦
sin

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : sin(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`不是int/float

### SquareRoot

开方
sqrt

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : √a
- 返回

  - `true` : 运算完成
  - `false` : `a`<0或 `a`不是int/float

### Subtract

减法

只允许对 int, float, Vector2, Vector3进行操作

- 参数

  - `VariableField a` 输入值 a
  - `VariableField b` 输入值 b
  - `VariableReference result` 返回值 : a-b
- 返回

  - `true` : 运算完成
  - `false` : `a``b`不是int/float

### Tangent

正切
tan

- 参数

  - `a` 输入值 (int/float)
  - `result` 返回值 : tan(a)
- 返回

  - `true` : 运算完成
  - `false` : `a`, `b`不是int/float/Vector2/Vector3

### VectorComponent

[Code](Nodes\Arithmetics\VectorComponent.cs)

获取Vector的一个或者多个Component

- 参数

  - `VariableField vector` 输入的Vector
- 返回

  - `true` : 运算完成
  - `false` : `从不`

## 执行节点 (AI/Calls)

### Call (基类)

[Code](Calls/Call.cs) `<br>`
这种节点类型的作用是为了控制一些其他组件/目标组件。 这些类型的代码可以执行一些功能，例如切换动画，执行控制组件的方法

```c#
public class Call : TreeNode {
  //Nothing sepcial about node call, same as its parent
}
```

### ComponentCall

[Code](Calls/ComponentCall.cs)
执行脚本中的指定方法

- 参数

  - `string methodName` 脚本中被执行的方法的名称

  > 该方法的寻找方式较为特殊，参考章节[NodeProgress](#nodeprogress适用于ComponentCall节点和ComponentAction节点)
  >
- 返回

  - `true` : 当可以执行该方法
  - `false` : 当无法执行指定方法的时候

### Instantiate

生成一个Prefab的实例

- 参数

  - `AssetReference<GameObject> original`: Prefab
  - | `ParentMode parentOfObject`: 新的GameObject的parent |                         ParentMode                         |
    | :---------------------------------------------------: | :--------------------------------------------------------: |
    |                         self                         |       新生成的 Game Object 将在当前Game Object 底下       |
    |                        parent                        | 新生成的 Game Object 与当前 Game Object 在同一个parent底下 |
    |                        global                        |            新生成的 Game Object 将直接在全局中            |
  - | `OffsetMode offsetMode`: 新的GameObject的位置 |                  OffsetMode                  |
    | :---------------------------------------------: | :-------------------------------------------: |
    |                     center                     |      新生成的 Game Object将位于位于中心      |
    |                  centerOffset                  | 新生成的 Game Object将位于位于中心+一个offset |
    |                   worldOffset                   |       新生成的 Game Object将位于offset       |
  - `Vector3 offset`: offset
- 返回

  - `true` : 结束时，总是
  - `false` : -

### DebugPrint

[Code](Core/Calls/DebugPrint.cs)
将消息打印到控制台的调试节点

使用此节点打印行为树中的变量值

- 参数：
  - `VariableField message`：这个节点应该打印到游戏控制台的变量/常量
  - `bool returnValue`：该节点的返回值（在行为树中）

## 判断节点 (AI/Determines)

对游戏场景内的情况做出判断的节点
一共有 2 种不同类型的Determine，一种是 `Determine`，另一种是 `ComparableDetermine`。

`Determine`只能进行判断，例如Determine Node `IsPlayingAnimation`的返回只能是 `true`或 `false`。

`ComparableDetermine` 不仅可以进行判断，还可以储存当前值与比较当前值和期望值（如果它们具有可比性）。

> 所有的Determine都不应该有任何子节点

### Determine (基类)

[Code](Core/Determines/Determine.cs) `<br>`
判断类型的节点的父类

```c#
public abstract class Determine : DetermineBase{
  //the result to be stored, is determine is set to store result
  public VariableReference<bool> result;

  //the method to override to impliment the node
  public abstract bool GetValue();

  //cannot override execute because the execution is defined already
  public sealed override void Execute();
}
```

### ComparableDetermine `<T>` (base class)

[Code](Core/Determines/Determine.cs)
`<br>`
ComparableDetermine的基类

```c#
public abstract class ComparableDetermine<T> : DetermineBase {
  //whether to compare the data
  public bool compare = true;
  //the compare sign (>, =, < etc)
  public CompareSign mode;
  //the expect value
  public VariableField<T> expect;
  //the result to be stored, is determine is set to store 
  public VariableReference<T> result;
  //the compare result to be stored, is determine is set to store 
  public VariableReference<bool> compareResult;

  //the method to override to impliment the node
  public abstract T GetValue();

  //cannot override execute because the execution is defined already
  public sealed override void Execute();
}
```

### 流程节点 (AI/Flow)

流程节点适用于控制树的执行

### Always

返回一个固定的值/变量

- 参数
  - `TreeNode node`
    执行节点该节点永远会被执行 但是他的返回值将被无视
  - `VariableField<bool> returnValue`
    节点要返回的返回值
- 返回
  - `true`:当returnValue为 `true`
  - `false`:当returnValue为 `false`

### Condition

根据Condition决定执行哪一个节点

- 参数
  - `TreeNode condition`
    条件节点
  - `TreeNode trueNode`
    执行节点
    当条件节点执行结果为True时执行
  - `TreeNode falseNode`
    执行节点
    当条件节点执行结果为False时执行
- 返回
  - `true`:当执行节点返回 `true`
  - `false`:当执行节点返回 `false`

### Decision

当其中一个子节点执行结果为真,该节点结束

- 参数
  - `List<TreeNode> events`
    所有将被尝试的子节点
    列表中的所有节点将被按顺序执行 如果当前执行的节点的返回值为 `false`,Events中的下一个节点将被执行,直到当前执行的子节点范围值为 `true`
- 返回
  - `true` :当任意子节点返回 `true`
  - `false`:没有任何节点返回 `true`

### Inverter

反转一个节点的返回值

- 参数
  - `TreeNode node`
    执行节点
- 返回
  - `true`:当执行节点返回 `false`
  - `false`:当执行节点返回 `true`

### Loop

循环执行子节点

> 注意！虽然Loop可以在瞬时完成，但是当Loop没有任何event的时候，该节点会暂停1帧以防止无限次执行condition。当一个Loop在Service中的时候，没有任何event将是的Loop直接返回false

> 根据上述特性，Loop可以同时充当 Wait While 使用。

- 参数
  - `LoopType  loopType`
    循环类型
    一共有三种类型:
    - For : 循环固定次数
    - While :当 `condition`返回 `true`时循环
    - DoWhile :先执行一次循环,当 `condition`返回 `true`时继续循环
  - `VariableField<int> loopCount (For-Loop only)`
    执行次数
  - `TreeNode condition (While-Loop/DoWhile-Loop only)`
    条件节点
  - `List<TreeNode> events`
    子节点列表
- 返回
  - `true`:几乎总是
  - `false`:仅当该节点出现在Service中，且没有任何event

### Pause

暂停行为树执行

虽然不知道为什么你想这么做，但是你可以

- 参数
  - 无
- 返回
  - 无，行为树会被直接暂停

### Probability

随机挑选一个子节点并执行,字节点被选中的概率依照指定的权重

- 参数
  - `List<EventWeight> events`
    所有可能执行的子节点以及子节点被选中的权重
  - `EventWeight`
    - `weight` 节点被选中的权重
    - `node` 节点
    - `Weight` 该节点执行的权重
- 返回
  - `true`:当执行的子节点节点返回True
  - `false`:当执行的子节点节点返回False

### Sequence

按顺序执行完所有的子节点,无论子节点的返回值.

- 参数
  - `List<TreeNode> events`

    所有将被尝试的子节点

    Events中的所有节点将被按顺序执行 无论子节点的返回值,Sequence都会继续下一个节点的执行
- 返回
  - `true`:总是
  - `false`:-

## 服务节点 (AI/Service)

服务节点可以控制节点执行流程

> 所有的服务节点以及其子节点都必须是瞬时节点,举例:一个Action不可以在Service中,因为一个Action将花费至少一帧的时间执行.

服务节点不可以被直接添加进行为树中,他们只能添加在一个非Service的节点上.

### Break

终止一个节点的执行

- 参数
  - `TreeNode condition`
    条件节点当condition结果为true,行为树将回到该Service所绑定的节点
    > 行为树将重新执行一次该Service所绑定的节点,也就是说,该节点可以重置行为树
    >
- 返回
  - `true`:总是
  - `false`:-

### Parallel

执行一个分支

- 参数
  - `TreeNode subTreeHead`
    一个子树的头节点
- 返回
  - `true`:总是
  - `false`:-

### Update

重复执行一个子树

- 参数
  - `VariableField<bool> forceStopped`
    如果当前子树没有在重复周期内执行完成，是否强制结束并重新开始
  - `TreeNode subTreeHead`
    一个子树的头节点
- 返回
  - `true`:总是
  - `false`:-

## 特性 Attribute

### NodeTipAttribute [code](Core/Attributes/NodeTipAttribute.cs)

给一个节点添加在AIEditor中显示的注释

### AllowServiceCallAttribute

允许Service routine执行该节点

### DoNotReleaseAttribute

禁止节点成为正式发布的节点（禁止节点出现在创建节点菜单内）

### TypeExcludeAttribute

限制泛型变量的类型，参数的type将被排除

### TypeLimitAttribute

限制泛型变量的类型，只允许选择参数的type

## 编辑器区 `namespace Amlos.AI.Editor`

> 注意！位于这个namespace底下的所有脚本只允许在Editor中使用，意味着他们不可能在游戏编译完成后存在于游戏中

### CustomNodeDrawerBase [code](Editor/CustomNodeDrawerBase.cs)

所有NodeDrawer的基类型，提供各类工具来绘制一个节点

### DefaultDrawer [code](Editor/DefaultNodeDrawer.cs)

默认节点绘制器

> 当一个节点没有设置一个绘制器时，该节点就会被默认绘制器所绘制

### CustomNodeDrawerAttribute [code](Editor/CustomNodeDrawerAttribute.cs)

自定义Node Drawer的Attribute，举例:

```c#
[CustomNodeDrawer(typeof(Always))]
public class AlwaysDrawer : CustomNodeDrawerBase
{
    ...
}
```

这是一个负责绘制节点Always的自定义绘制脚本

### AIEdtor [code](Editor/AIEditor.cs)

AI Editor窗口的脚本

</details>