This page contains the UML modeling elements supported in the xUML-RT language and the support level from Model Executor, Model Compiler point of view. 

**Note:** The elements not listed in the table below will not be supported by xUML-RT

FS: Fully Supported

PS: Partly Supported

NS: Not Supported

| UML Model Element                    |  MC  | MC Comment            |  ME  |      ME Comment       |
|--------------------------------------|------|-----------------------|------|-----------------------|
| Class in a package                   |  NS  |                       |  FS  |                       |
| Class in a component                 |  FS  |                       |  NS  |                       | 
| Class: Name                          |  FS  |                       |  FS  |                       | 
| Class: isAbstract                    |  NS  |                       |  NS  |                       | 
| Class: isActive                      |      |                       |      |                       | 
| Class: Visibility (Private, Public)|      |                       |      |                       |
| Class Attribute                    |      |                       |      |                       |
| Class Attribute: Name              |      |                       |      |                       |
| Class Attribute: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Class Attribute: isDerived         |      |                       |      |                       |
| Class Attribute: isUnique          |      |                       |      |                       |
| Class Attribute: isOrdered         |      |                       |      |                       |
| Class Attribute: Visibility<BR>(Public, Private, Protected)       |      |                       |  |                       |
| Class Attribute: Multiplicity<BR> (1,0..1,0..\*,1..\*)      |      |                       |      |                       |
| Class Attribute: Default Value     |      |                       |      |                       |
| Class: Operation                   |      |                       |      |                       |
| Class Operation: Name              |      |                       |      |                       |
| Class Operation: isStatic          |      |                       |      |                       |
| Class Operation Parameter          |      |                       |      |                       |
| Class Operation Parameter: Name    |      |                       |      |                       |
| Class Operation Parameter: Type<BR>* UML Primitive Types<BR>* Enumeration<BR>* Class<BR>* Structured Type<BR>* Named Primitive Types<BR>* Constrained Types     |      |                       |      |                       |
| Class Operation Parameter: isUnique  |      |                       |      |                       |
| Class Operation Parameter: isOrdered  |      |                       |      |                       |
| Class Operation Parameter: Direction<BR>(in, out, inout, return)       |      |                       |  |                       |
| Class Operation Parameter: Multiplicity<BR> (1,0..1,0..\*,1..\*)|      |                       |      |                       |
| Class: Reception                   |      |                       |      |                       |
| Class: nested signal               |      |                       |      |                       |
| Class SM as a classifier behavior  |      |                       |      |                       |





