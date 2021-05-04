### Classes
Class names should be title case, i.e: **ExampleClass**.

### Variables
Variables should be camel case, i.e: **exampleVariable**.

Variables should reflect only the data it contains, without additional information or identifiers. For example, the class Person should have variables called name, age, id, and not personName, personAge, personId, etc.

### Methods
Methods should be camel case, i.e: **exampleMethod**.


Methods have 4 levels of complexity:
1. **[action]**
This method type is applicable when the context pf the method, and primary function of the class, can be derived from the class name.
Example: the UserList class has the methods <add(User)> and <delete(User)>. The Runnable interface has the method run().

1. **[action][variable]**.
This method is applicable when performing a interaction with a singular variable, and no other similar interactions exists.
Example: The person class has the variable <int age> and the method <getAge()>.
1. **[action][identifier][variable]
This method is applicable when two or more variable share data type and context, or the data source lies within a child object.
Example: The Person class has the variables <String firstname> and <String lastname> and the methods <getFirstname()> and <getLastname()>. The DatabaseMapper class has a child object of the Database class, which has the <int IP> variable. The DatabaseMapper has a <getDatabaseIp()> method. 
1  **[action][object][interaction][object][variable]

**[action][target][variable]**. Targets should be specified in the following scenarios:
* other methods returns the same type of data in the same context.

Example: Person object has a _String firstname_ variable and a _String lastname_ variable. Because they share datatype and context, the corresponding methods should be _getFirstname_ and _getLastname_

* the source of the data returned is a child object
Example: DatabaseMapper has a Database child object. Any method that interacts with the database such as getDatabaseIp() isDatabaseOnline()
For example, the class person could have getFirstName and getLastName. If there was only one method for retrieving names, it should be getName and not getFullName, because the identifier is redundant.
