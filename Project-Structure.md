A CPM project is structured as follows:

```
Project/
    main.cpp
    project.yaml
    package/
        code.cpp
        code.h
```

## `project.yaml`

The project description is stored in this file following the [CPM project schema](cpm-project-schema). This file contains the description of the project, the packages that compose the source code, the plugins it depends on and the rules for specific targets.

## `main.cpp`

This file shall exist in the root folder and it is expected to contain the `main` function of the application.

## Packages

Packages allows the user to structure the code however needed. The too old `src <-> include` separation is removed, as it tends to become painful having the interfaces separated from the code. Instead, source code and header files are stored next to each other, creating a proper structure for packages.

## Tests

When testing, CPM will find for files matching the `test_*.cpp` pattern and will consider them as test suites. Each test suite will be compiled separately as a binary application and run. CPM leaves the choice of the testing framework to the developer.
