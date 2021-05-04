### Classes
Class names should be title case, i.e: **ExampleClass**.

### Variables
Variables should be camel case, i.e: **exampleVariable**.

Variables should reflect only the data it contains, without additional information or identifiers. For example, the class Person should have variables called name, age, id, and not personName, personAge, personId, etc.

### Methods
Methods should be camel case, i.e: **exampleMethod**.


Methods have 3 levels of complexity:
**[action][variable]**.

This method is sufficient when the method interacts with a single variable

**[action][target][variable]**. Targets should be specified in the following scenarios:
* other methods returns the same type of data in the same context.

Example: Person object has a _String firstname_ variable and a _String lastname_ variable. Because they share datatype and context, the corresponding methods should be _getFirstname_ and _getLastname_

* the source of the data returned is a child object
Example: DatabaseMapper has a Database child object. Any method that interacts with the database such as getDatabaseIp() isDatabaseOnline()
For example, the class person could have getFirstName and getLastName. If there was only one method for retrieving names, it should be getName and not getFullName, because the identifier is redundant.
