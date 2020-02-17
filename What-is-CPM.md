CPM is born as a tool for the modernization of C and C++ based projects. Modern languages have strong development frameworks and really amazing project management tools. Combined with CPM Hub, CPM will provide an ecosystem for creating projects in a much easier way, reducing the high entrance fee required for developing in multi-target environments. It will provide the means for sharing plugins (note that we're not using the term libraries) via source code.

## Design Goals

### Ease of Use

Many of the features that are/will be avaiable in CPM come from other more modern languages and frameworks like NPM or Python. CPM will try to close the gap with those modern frameworks and bring that ease of use to C and C++ project.

### Use on any major OS

As this page is being written, CPM has been tested in MAC OS X and Linux. Development on Windows is pending review but it's also a target development platform. Other platforms are not currently considered.

### Performance

Being compiled languages, C and C++ can provide the best possible performance for a given workload. In some cases, this can allow running heavy loads 

### Multiple Targets

One of the main design goals of CPM is to have a tool that will allow compiling for any platform / architecture, as long as the source code is compatible with the target system. Thus, sharing the plugins via source code will allow to share platform / architecture independent code, but also to compile it to any compatible system.

### Seamless Development

As long as the code is not platform / architecture dependent, the developer will be able to easily compile the project for different systems. For example, the same project could be compiled for Raspbian / Raspberry PI 3 or for a Ubuntu Docker container running on a x86_64.

## Platform vs Architecture

It is important to state the difference between Platform and Architecture. A _Platform_ is a runtime over which our system runs. For example, Linux, Mac OS, Windows or RTEMS are different examples of platforms. The _Architecture_ refers to the CPU, the processor over which our code will run. Examples of architectures are x86_64, arm or sparcv8. Platform and Architecture define a two dimensional target for our application.

We're not claiming that these are the standard way to understand those terms, just that this is the way we'll use them in the CPM domain.
