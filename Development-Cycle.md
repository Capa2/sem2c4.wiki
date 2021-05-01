### Adding features to the development branch
1. Pull DEV BRANCH
1. Create a new unique branch from DEV BRANCH for your target component or feature
2. Develop your target component or feature (on this branch)
3. Merge the unique branch into (local) DEV BRANCH
4. Pull DEV BRANCH
5. Check for merge conflicts & compatibility issues
6. Push DEV BRANCH

### Test
7. Merge DEV BRANCH into TEST BRANCH
8. Build & run tests for untested components and features (on this branch)
9. Push to TEST BRANCH when a test has been established (regardless of succes/failure state).
10. Check tests & code and resolve failed tests
11. Pull test
12. Check for merge conflicts & compatibility issues
13. Push to test

### Main
14. Merge TEST BRANCH to MAIN BRANCH