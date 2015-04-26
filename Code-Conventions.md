The following code conventions apply to all the repositories in the y-js organization.

## Spaces
We always use two spaces.

## Names
In order to distinguish between common types and shared types, we prefix shared types with an *y*. This applies to variables, classes, repository names, and bower/npm modules.

**Variables**  
All variables are written in underscore_case. In order to distinguish a common object from a shared object, you may prefix it with a single *y*. For example, the shared dom object is named `ydom`.

**Classes**  
Of course, Javascript has no support for classes in the classic sense. But we say that functions that are supposed to create new objects, are classes. Classes are named in CamelCase. Furthermore, a class that realizes a shared object is supposed to live on the `Y` object (e.g. Y.Xml).

**Methods**  
Functions, that are properties of objects, are named in camelCase. Private properties are prefixed with an underscore

**Repositories & Bower & NPM**  
An implementation that realizes XML as a shared type is called y-xml. For repositories, and NPM/Bower modules it applies that they are written lower case, without delimiters (except for the dash after the y). Therefore, the rich text implementation is named y-richtext, not y-rich-text.

## Contribution
We never work on the master branch. You create a pull request if you are sure that the code works. Then it is reviewed by other contributors, before it is merged into the master branch.

