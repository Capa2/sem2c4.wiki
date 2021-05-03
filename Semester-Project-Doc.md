# Team philosophy

# Progress tracking
Tasks must be defined as an item in one of the projects at github. Projects should be kept up to date at all times. For development, that means updating every time a branch change occurs.

# Naming conventions
### Classes
Class names should be title case: i.e. ExampleClass.

### Variables
Variables should be camel case: i.e. exampleVariable.
Variables should reflect only the data it contains, without additional information or identifiers. For example, the class Person should have variables called name, age, id, and not personName, personAge, personId, etc.

### Methods
Methods should be camel case: i.e. exampleMethod.
Methods should be named as <action><identifier><object>. Identifiers should only be added if the class contain 2 or more methods of the same data and with similar context. For example, the class person could have getFirstName and getLastName. If there was only one method for retrieving names, it should be getName and not getFullName, because the identifier is redundant.

# Scheduling
Dev Cycle

# Development Cycle
### Adding features to the development branch
1. Pull DEV BRANCH
2. Create a new unique branch from DEV BRANCH for your target component or feature
3. Develop your target component or feature (on this branch)
4. Merge the unique branch into (local) DEV BRANCH
5. Pull DEV BRANCH
6. Check for merge conflicts & compatibility issues
7. Push DEV BRANCH

### Testing features on the test branch
8. Merge DEV BRANCH into TEST BRANCH
9. Build & run tests for untested components and features (on this branch)
10. Push to TEST BRANCH when a test has been established (regardless of succes/failure state).
11. Check tests & code and resolve failed tests
12. Pull test
13. Check for merge conflicts & compatibility issues
14. Push to test

### Adding complete & tested components to the main branch
15. Complete step 1-14
16. Pull MAIN BRANCH
17. Merge TEST BRANCH into MAIN BRANCH
18. Check for merge conflicts & compatibility issues
19. Push to MAIN BRANCH
20. PARTY