## Downloads

## Required Eclipse
* [Eclipse IDE for Eclipse Committers (Mars)](https://www.eclipse.org/downloads/packages/eclipse-ide-eclipse-committers-450/marsr)

## Installation from update site

#### Composite Update site

* EMDW-MC and Runtime composite update site
  * Update site: ```http://static.incquerylabs.com/projects/ericsson/milestones/latest/```
  * Username/password: **ericsson/ericsson2015**
  * Select and install the **EMDW** category
  * CI update site: ```http://static.incquerylabs.com/projects/ericsson/emdw-ci/```
    * ***Warning:*** while we work hard to keep the CI build usable at all times, you may run into installation and usability issues!
* Categories:
  * **EMDW**: Installs the core EMDW-MC and EMDW Runtime features and all of their essential requirements.
    * Note that compiling and running the generated code is not considered a *feature* and therefore the Eclipse CDT is not installed if you select all features of this category.
  * **EMDW Developer Features**: Includes a full-featured version of the tools needed for developing the EMDW framework 
    * EMF-IncQuery SDK
    * VIATRA Tranformation API
    * Eclipse C/C++ Development Tools (CDT) (please note that if you would like to execute the generated C++ code segments within Eclipse you need this feature)
    * CUTE C++ testing framework

![Update site selection](./images/installFromUpdateSite.png)

Some security warnings may appear regarding unsigned content, this is normal for Eclipse plugins not provided by Eclipse.org, just click OK. In addition, accept all licenses as well.

After the installation has completed and Eclipse has restarted, you should see the new features in the installation details window and in the `Installation history`.

![Installation History](./images/installationHistory.png)


## User guide

# Opening models with Papyrus

## If you did not install CDT features

Papyrus has its own perspective defined for working with UML models. In the `Project explorer` related files of a given "model set" (files with same name as a UML model but using different extensions) are collapsed into a virtual element (the virtual element's name will be the same as contained elements'). You can open this virtual element like a directory to access the individual files. Note that double-clicking on any of these files will open the Papyrus editor, instead use the `Open` action from the local menu. Since the Model Compiler generates additional files with the same name as the UML model, these will also be put under the model set (`.xtuml`, `.trace` and `.cppmodel`).

## If you installed CDT features

In Papyrus perspective in the Project Explorer you will not see the model by default. Open **Customize View...** and check out **Di view** then you will see the original files (not the virtual element mentioned before).


# Invoking the code generation

The model compiler can be executed using the local menu of the Papyrus editor when the selection is a Model object. `Generate CPP code for selected UML model` entry. This just appears when right clicking in any diagram placed under the Model directly.

![Context menu](./images/codegenContextMenu.png)

This transforms the xtUML model to the CPPModel and generates the C++ code.

The following files/directories are generated:
 - .xtuml and .cppmodel with source model's name
 - directory for components
 - directory for packages in components
 - body (.cc) and header (.hh) files for classes into their owner component's/package's directory (please only use packages in components)

The followings are not generated yet:
 - body and header files for components and packages


## Troubleshooting

* In some cases, you may find that the xtUML model is not created or does not contain every information that you wanted to model in your UML model. This may be caused by not satisfying some of the assumed validation rules, as described on [[this page|Validation-Rules#uml]].
* The UML-to-xtUML transformation starts immediately after opening the Papyrus editor and modifications are mapped as they are made. However, you have to *save* your UML model in order to trigger the saving of the `.xtuml` file as well.
* In some cases, the C++ code generation may fail without writing anything on the disk or showing any errors. This may be caused by not satisfying some of the assumed validation rules, as described on [[this page|Validation-Rules#xtuml-common]]

## Known issues

* Exceptions on saving the UML model in Papyrus
  * Symptom: 

    ```
org.eclipse.emf.ecore.resource.Resource$IOWrappedException: The object 'A' is not contained in a resource.
Caused by: org.eclipse.emf.ecore.xmi.DanglingHREFException: The object 'A' is not contained in a resource.
    ```
  * Cause: Some UML elements that are not part of the model are transformed partially, see [#57](../../issues/57)
  * Solution: Ignore the error, the result of the save is still correct.
* Exception when running the C++ Code generation
  * Symptom: 
    
    ```
EMF-IncQuery encountered an error in processing the EMF model. This happened while trying to add the object: CPPFormalParameterImpl
!STACK 0 java.lang.IllegalStateException at org.eclipse.incquery.runtime.rete.tuple.MaskedTupleMemory.add(MaskedTupleMemory.java:80)
    ```
  * Cause: For some reason the parameters of operations invoke duplicate notification on the Rete network, see [#86](../../issues/86)
  * Solution: Ignore the error, the result of the code generation is still correct.


## Demo files

Sample model structure:

![Sample model structure](./images/sampleModelStructure.png)

Generated directories/files:
 - .\emdw-cpp-gen: main directory for the generated codes near the source model
 - .\emdw-cpp-gen\Comp: directory for uml component which name is "Comp"
 - .\emdw-cpp-gen\Comp\Package1: directory for uml package called "Package1"
 - .\emdw-cpp-gen\Comp\Package1\Ping.hh: header file for uml class called "Ping"
 - .\emdw-cpp-gen\Comp\Package1\Ping.cc: body file for uml class called "Ping"
 - .\emdw-cpp-gen\Comp\Package1\Pong.hh: header file for uml class called "Pong"
 - .\emdw-cpp-gen\Comp\Package1\Pong.cc: body file for uml class called "Pong"

## Release notes

### July 2015

* Code generation is now performed from Papyrus Model Explorer (right click on root Model object)
* One-click project generation, the generated structure code contains all needed includes and is put in a correct folder hierarchy
* 

