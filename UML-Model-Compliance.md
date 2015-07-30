This page contains the UML modeling elements supported in the xUML-RT language and the support level from Model Executor, Model Compiler point of view. 

**Note:** The elements not listed in the table below will not be supported by xUML-RT

FS: Fully Supported

PS: Partly Supported

NS: Not Supported

| UML Model Element                         |  MC  | MC Comment            |  ME  |      ME Comment       |
|-------------------------------------------|------|-----------------------|------|-----------------------|
| **Model**                                 |      |                       |      |                       |
| Package in Model                          | FS   |                       |      |                       |
| Capsule in Model                          |      |                       |      |                       |
| Component in Model                        | FS   |                       |      |                       |
|                                           |      |                       |      |                       |
| **Package**                               |      |                       |      |                       |
| Class in Package                          |  PS  | Classes in packages inside components are supported |  FS  |                       |
| Data Type in Package                 |  NS    |                       |      |                       | 
| SignalEvent in Package               |      | Class Event or Protocol Signal, please clarify this part -> A: Both can bde defined in a package |      |                       | 
|                                      |      |                       |      |                       |
| **Component**                        |      |                       |      |                       |
| Package in Component                 | FS   |                       |      |                       | 
| Class in Component                   | FS   |                       |      |                       | 
|                                      |      |                       |      |                       |
| **Class**                            |      |                       |      |                       | 
| Class: Name                          |  FS  |                       |  FS  |                       | 
| Class: isAbstract                    |  NS  |Is this feature is required? -> A: yes please support this|  NS  |                       | 
| Class: isActive                      | NS   |                       |      |                       | 
| Class: Visibility (Private, Public)|   NS   |                       |      |                       |
| Class Property                     |   FS   |                       |      |                       |
| Class Property: Name               |   FS   |                       |      |                       |
| Class Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |   PS   |                       |      |                       |
| Class Property: isDerived         |  NS    |                       |      |                       |
| Class Property: isUnique          |  FS    |                       |      |                       |
| Class Property: isOrdered         |  FS    |                       |      |                       |
| Class Property: Visibility<BR>(Public, Private, Protected)       |  FS    |                       |  |                       |
| Class Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |  FS    |                       |      |                       |
| Class Property: Default Value     |   NS   | How to define this for complex types? |      |                       |
| Class: Operation                   |  FS    |                       |      |                       |
| Class Operation: Name              |  FS    |                       |      |                       |
| Class Operation: isStatic          |  FS    |                       |      |                       |
| Class Operation: Constructor (name: Class name)| FS   | Based on name  |      |                       |
| Class Operation: Destructor (name: destroy) |  FS   | based on name -> A: the method name should be destroy and should have the destroy stereotype    |      |                       |
| Class Operation Parameter          |  FS    |                       |      |                       |
| Class Operation Parameter: Name    | FS     |                       |      |                       |
| Class Operation Parameter: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Class<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types<BR>* Class  | PS     |                       |      |                       |
| Class Operation Parameter: isUnique  |  FS    |                       |      |                       |
| Class Operation Parameter: isOrdered  |   FS   |                       |      |                       |
| Class Operation Parameter: Direction<BR>(in, out, inout, return)       |  ?    | Specify behaviour |  |                       |
| Class Operation Parameter: Multiplicity<BR> (1,0..1,0..\*,1..\*)| FS     |                      |      |                       |
| Class: Reception                   |  FS    |                       |      |                       |
| Class Reception: Name              |      | Not used -> please specify how to use this information  |      |                       |
| Class Reception: Signal            | FS     |                       |      |                       |
| Class: Signal               |   FS   |                       |      |                       |
| Class: Port                 |   NS   |                       |      |                       |
| Class: State Machine as OwnedBehavior (marked as Classifier Behavior)  |  FS    |                       |      |                       |
| Class: Generalization (single, multiple) |  NS    |                       |      |                       |
|                                      |      |                       |      |                       |
| **Signal**                         |      |                       |      |                       |
| Signal Property                     |  FS    |                       |      |                       |
| Signal Property: Name               |  FS    |                       |      |                       |
| Signal Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |  PS    |                       |      |                       |
| Signal Property: isUnique          |   FS   |                       |      |                       |
| Signal Property: isOrdered         |   FS   |                       |      |                       |
| Signal Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |   FS   |                       |      |                       |
| Signal Property: Visibility (Public)|  FS    |                       |      |                       |
| Signal Single Generalization       |   FS   |                       |      |                       |
|                                      |      |                       |      |                       |
| **State Machine**                    |      |                       |      |                       |
| Initial PseudoState                  |   FS   |                       |      |                       |
| Terminate PseudoState (only in a Class)|  FS    |                      |      |                       |
| Transition                           |      |                       |      |                       |
| Transition: Name                     |  FS    |                       |      |                       |
| Transition: Kind<BR>(External, Internal)   |   ?   | As internal trigger?                       |      |                       |
| Transition: Effect (rALF OpaqueBehavior)| PS     | Not yet integrated with rALF generator |      |                       |
| Transition: single/multiple Trigger      |  PS    | Currently only single is supported ( We have an explicit validation rule NOT to allow multiple triggers ) |      |                       |
| Transition: SignalEvent as Trigger|  FS    |                       |      |                       |
| Transition: Guard Constraint (rALF OpaqueExpression)|  PS    |  Not yet integrated with rALF generator  | |                       |
| State                           |   FS   |                       |      |                       |
| State: Name                     |   FS   |                       |      |                       |
| State: Entry (rALF OpaqueBehavior)|   PS   | Not yet integrated with rALF generator  |      |                       |
| State: Exit (rALF OpaqueBehavior)|  PS    |  Not yet integrated with rALF generator  |      |                       |
| State Machine redefinitoin           |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Association**                      |      |                       |      |                       |
| Association: Name                    |   FS   |                       |      |                       |
| Association Member End: Name         |   FS   |                       |      |                       |
| Association Member End: Owner (Association)|  ?    | What to do with this information? -> A: this is the only way how associations ends can be owned|      |                       |
| Association Member End: Navigability  |  PS    | Currently only bidirectional is supported |      |                       |
| Association Member End: Multiplicity<BR>(1,0..1,0..\*,1..\*)|  FS    |                       |      
| Association Member End: isOrdered|  FS    |                       |      |                       |
| Association Member End: isUnique    | FS     |                       |      |                       |
|                                      |      |                       |      |                       |
| **Association Class**                |  NS    |                       |      |                       |
| Elements from Class                  |      |                       |      |                       |
| Elements from Association            |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Data Type**                        |      |                       |      |                       |
| UML Primitive Types (Boolean, Integer, String, Real)|  FS    |                       |      |                       |
| Enumeration                          |  NS    |                       |      |                       |
| Named Primitive Types (Data Type generalizing a primitive type)|  NS    |                       |      |                       |
| Constrained Types                    |  NS    |                       |      |                       |
|                                      |      |                       |      |                       |
| **Structured Data Type** |   NS   |                       |      |                       |
| Structured Type: Name |      |                       |      |                       |
| Structured Type Property |      |                       |      |                       |
| Structured Type Property |      |                       |      |                       |
| Structured Type Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Structured Type Property: isUnique          |      |                       |      |                       |
| Structured Type Property: isOrdered         |      |                       |      |                       |
| Structured Type Property: Visibility (Public)|      |                       |      |                       |
| Structured Type Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |      |                       |      |                       |
| Structured Type Single generalization |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Port**                             |  NS    |                       |      |                       |
|                                      |      |                       |      |                       |
