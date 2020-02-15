The command line is structured around commands, similar to what you can find in other tools (e.g. Git):

```bash
$ cpm <action> [options]
```

## `create`
Create a new CPM project. 

**SYNOPSIS**
```bash
  cpm create <project_name>
```

## `build`
Build CPM project.

SYNOPSIS
```bash
  cpm build
```

## `test`
Compile and run project tests. Tests are found recursively starting from the `tests` directory, located in the project root.

**SYNOPSIS**
```bash
  cpm test [<pattern>...]
```
  
**OPTIONS**

  `<pattern>...` The pattern option allows you to run only the tests contained in the test files that match the pattern. You can specify multiple patterns.
