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

1. **[action][variable]**
This method is applicable when performing a interaction with a singular variable, and no other similar interactions exists.
Example: The person class has the variable <int age> and the method <getAge()>.

1. **[action][identifier][variable]**
This method is applicable when two or more variable share data type and context, or the data source lies within a child object.
Example: The Person class has the variables <String firstname> and <String lastname> and the methods <getFirstname()> and <getLastname()>. The DatabaseMapper class has a child object of the Database class, which has the <int IP> variable. The DatabaseMapper has a <getDatabaseIp()> method. 

1. **[action][object][relationship][object][variable]**
This method is applicable when the primary object creates an interaction between two secondary objects.
Example: The UserSystem class has the <addUsertoUserList()> method, to add User objects to an UserList objects' internal list.
