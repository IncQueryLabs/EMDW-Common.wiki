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
| Data Type in Package                 |      |                       |      |                       | 
| SignalEvent in Package               |      |                       |      |                       | 
|                                      |      |                       |      |                       |
| **Component**                        |      |                       |      |                       |
| Package in Component                 |      |                       |      |                       | 
| Class in Component                   |      |                       |      |                       | 
|                                      |      |                       |      |                       |
| **Class**                            |      |                       |      |                       | 
| Class: Name                          |  FS  |                       |  FS  |                       | 
| Class: isAbstract                    |  NS  |                       |  NS  |                       | 
| Class: isActive                      |      |                       |      |                       | 
| Class: Visibility (Private, Public)|      |                       |      |                       |
| Class Property                     |      |                       |      |                       |
| Class Property: Name               |      |                       |      |                       |
| Class Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Class Property: isDerived         |      |                       |      |                       |
| Class Property: isUnique          |      |                       |      |                       |
| Class Property: isOrdered         |      |                       |      |                       |
| Class Property: Visibility<BR>(Public, Private, Protected)       |      |                       |  |                       |
| Class Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |      |                       |      |                       |
| Class Property: Default Value     |      |                       |      |                       |
| Class: Operation                   |      |                       |      |                       |
| Class Operation: Name              |      |                       |      |                       |
| Class Operation: isStatic          |      |                       |      |                       |
| Class Operation: Constructor (name: Class name)|      |                       |      |                       |
| Class Operation: Destructor (name: destroy) |      |                       |      |                       |
| Class Operation Parameter          |      |                       |      |                       |
| Class Operation Parameter: Name    |      |                       |      |                       |
| Class Operation Parameter: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Class<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types<BR>* Class  |      |                       |      |                       |
| Class Operation Parameter: isUnique  |      |                       |      |                       |
| Class Operation Parameter: isOrdered  |      |                       |      |                       |
| Class Operation Parameter: Direction<BR>(in, out, inout, return)       |      |                       |  |                       |
| Class Operation Parameter: Multiplicity<BR> (1,0..1,0..\*,1..\*)|      |                       |      |                       |
| Class: Reception                   |      |                       |      |                       |
| Class Reception: Name              |      |                       |      |                       |
| Class Reception: Signal            |      |                       |      |                       |
| Class: Signal               |      |                       |      |                       |
| Class: Port                 |      |                       |      |                       |
| Class: State Machine as OwnedBehavior (marked as Classifier Behavior)  |      |                       |      |                       |
| Class: Generalization (single, multiple) |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Signal**                         |      |                       |      |                       |
| Signal Property                     |      |                       |      |                       |
| Signal Property: Name               |      |                       |      |                       |
| Signal Property: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Signal Property: isUnique          |      |                       |      |                       |
| Signal Property: isOrdered         |      |                       |      |                       |
| Signal Property: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |      |                       |      |                       |
| Signal Property: Visibility (Public)|      |                       |      |                       |
| Signal Single Generalization       |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **State Machine**                    |      |                       |      |                       |
| Initial PseudoState                  |      |                       |      |                       |
| Terminate PseudoState (only in a Class)|      |                       |      |                       |
| Transition                           |      |                       |      |                       |
| Transition: Name                     |      |                       |      |                       |
| Transition: Kind<BR>(External, Internal)   |      |                       |      |                       |
| Transition: Effect (rALF OpaqueBehavior)|      |                       |      |                       |
| Transition: multiple Trigger      |      |                       |      |                       |
| Transition: SignalEvent as Trigger|      |                       |      |                       |
| Transition: Guard Constraint (rALF OpaqueExpression)|      |                       | |                       |
| State                           |      |                       |      |                       |
| State: Name                     |      |                       |      |                       |
| State: Entry (rALF OpaqueBehavior)|      |                       |      |                       |
| State: Exit (rALF OpaqueBehavior)|      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Association**                      |      |                       |      |                       |
| Association: Name                    |      |                       |      |                       |
| Association Member End: Name         |      |                       |      |                       |
| Association Member End: Owner (Association)|      |                       |      |                       |
| Association Member End: Navigability  |      |                       |      |                       |
| Association Member End: Multiplicity<BR>(1,0..1,0..\*,1..\*)|      |                       |      
| Association Member End: isOrdered|      |                       |      |                       |
| Association Member End: isUnique    |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Association Class**                |      |                       |      |                       |
| Elements from Class                  |      |                       |      |                       |
| Elements from Association            |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Data Type**                        |      |                       |      |                       |
| UML Primitive Types (Boolean, Integer, String, Real)|      |                       |      |                       |
| Enumeration                          |      |                       |      |                       |
| Named Primitive Types (Data Type generalizing a primitive type)|      |                       |      |                       |
| Constrained Types                    |      |                       |      |                       |
|                                      |      |                       |      |                       |
| **Structured Data Type**                        |      |                       |      |                       |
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
| **Port**                             |      |                       |      |                       |
|                                      |      |                       |      |                       |




