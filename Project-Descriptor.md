The project descriptor is a YAML file with the name `project.yaml` that contains the description of the different elements of the application. A folder containing this file with the proper schema will be identified as a CPM project.

## Elements of the project descriptor

### `project_name`

The project name field is a string identifying the project. The application will be compiled into a binary file with this name. The `project_name` should not contain any spaces.

### `description`

This field has currently no practical purpose other than allowing the user to include a larger description of the project.

### `packages`

This section contains the list of packages of the project. A `package` in CPM is the root directory of a set of source files. For example, when declaring an `api` package, CPM will recursively search `*.c` and `*.cpp` source files in the directory with that name.

### `packages.{name}`

Each package has to be declared in the `packages` section with the same name as its root folder. For example, for declaring the `api/json` directory as a package, the project descriptor should be:

```
project_name: SomethingAwesome
packages:
    api/json:
```

### `packages.{name}.cflags`

Packages can be assigned specific compilation flags with the `cflags` property. This allows, among other things, mixing C99 and C++11 code in the same executable.

### `plugins`

After installing a plugin, CPM will include an entry in the project descriptor with the plugin version. The entries in the `plugins` section will be used to access CPM Hub and download the declared version of each plugin.

### `link_options`

This property allows the user to define the link options of the binary.

#### `link_options.libraries`

The libraries section contains a list of strings, each one describing a library that must be used during the final link process. This list translates into a CMake `target_link_libraries` option with the list expanded.

## Sample file

```yaml
project_name: PortalGunFirmware
description: Project description
packages:
    - api:
        cflags: [-std=c++11]
    - domain:
    - infrastructure:
        cflags: [-std=c++11]
plugins:
    - cest: "1.0"
    - mongoose: "6.16"
    - json: "3.7.3"
    - fakeit: "2.0.5"
link_options:
    libraries: ['pthread']
```

