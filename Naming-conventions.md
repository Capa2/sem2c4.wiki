### Classes
Class names should be title case, i.e: **ExampleClass**.

### Variables
Variables should be camel case, i.e: **exampleVariable**.

Variables should reflect only the data it contains, without additional information or identifiers. For example, the class Person should have variables called name, age, id, and not personName, personAge, personId, etc.

### Methods
Methods should be camel case, i.e: **exampleMethod**.

Methods should be named like so: **[action][identifier][object]**. Identifiers should only be added if the class contain 2 or more methods of the same data and with similar context. For example, the class person could have getFirstName and getLastName. If there was only one method for retrieving names, it should be getName and not getFullName, because the identifier is redundant.
