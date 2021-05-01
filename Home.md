# Team philosophy
Do what i say ok

# Communication
Update progress on the projects & write in discord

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

### Test
8. Merge DEV BRANCH into TEST BRANCH
9. Build & run tests for untested components and features (on this branch)
10. Push to TEST BRANCH when a test has been established (regardless of succes/failure state).
11. Check tests & code and resolve failed tests
12. Pull test
13. Check for merge conflicts & compatibility issues
14. Push to test

### Main
15. Merge TEST BRANCH to MAIN BRANCH