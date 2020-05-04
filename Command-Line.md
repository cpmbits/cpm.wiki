The command line is structured around commands, similar to what you can find in other tools (e.g. Git):

```bash
$ cpm <action> [options]
```

# Built-in Actions

## `create`
Create a new CPM project. This command is intended for creating new CPM projects from scratch.

**SYNOPSIS**
```bash
  cpm create <project_name>
```

## `init`
Initialize the current directory as a new CPM project. This command is intended for creating CPM projects from existing sources.

**SYNOPSIS**
```bash
  cpm init <project_name>
```

## `build`
Build CPM project. The build command creates a CMake recipe in the project root directory. It then calls `cmake` and `ninja` to build the project using the `build` directory for the output files. The output binary will have the same name as the `project_name` field in the project descriptor and it will be placed in the project root directory.

**SYNOPSIS**
```bash
  cpm build
```

## `test`
Compile and run project tests. Tests are found recursively starting from the `tests` directory, located in the project root. The tests compilation recipe are placed in the directory `recipes/tests` which is also used during the compilation process. For each test suite found, an executable file with the same name will be built and run.

**SYNOPSIS**
```bash
  cpm test [<pattern>...]
```
  
**OPTIONS**

  `<pattern>...` The pattern option allows you to run only the tests contained in the test files that match the pattern. Multiple patterns can be specified.

## `clean`
Clean CPM project. The clean command basically removes the `recipes` directory, effectively removing any CMake recipes built and all compilation caches.

**SYNOPSIS**
```bash
  cpm clean
```

## `publish`
Publish a CPM project as a plugin in CPM Hub. The publish command packs the project descriptor and its packages into a `zip` file and then uploads it to the CPM Hub plugin repository. The project descriptor file name is changed in the process from `project.yaml` to `plugin.yaml`.

**SYNOPSIS**
```bash
  cpm publish
```

## `install`
Install the latest version of the plugin with the given name. The install command downloads the plugin from CPM Hub and unpacks it into the `plugins` directory. It then modifies the `project.yaml` file to include the plugin and the downloaded version.

**SYNOPSIS**
```bash
  cpm install <plugin_name>
```

## `update`
This command is useful for integration with some IDEs. It generates the would-be CMake recipe so that the IDE can use it as an input for indexing and any other related functionalities.

**SYNOPSIS**
```bash
  cpm update
```

# Project Actions

The user can define project specific actions in the project descriptor. This is done through the `actions` section described in the [project descriptor](https://github.com/jorsanpe/cpm/wiki/Project-Descriptor). Actions defined there will appear in the command line.
