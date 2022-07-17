## Basic Usage

### Cppm Help

```bash
> cppm --help
cppm 3.0.4
Maou Shimazu <maoushimazu@protonmail.com>, BrandonDoesDev <brandon.powell.dev@gmail.com>, Ruby Star <perhaps-you-know@what-is.ml>
A C++ Project Manager

USAGE:
    cppm.exe [OPTIONS] [SUBCOMMAND]

OPTIONS:
        --clean              Clean up build
        --config             Configure cppm defaults
    -h, --help               Print help information
    -l, --list               Lists all projects configured with cppm
        --no-git             Create a project without initializing an empty git repo
    -q, --quiet              Run or Build without compilation messages
    -r, --remove <REMOVE>    Remove a cppm project
    -s, --status             Compare your current cppm version to the most recent version
        --toml               View and Edit cppm config file
    -V, --version            Print version information

SUBCOMMANDS:
    build       Build your project to build directory
    clean       Clean current build
    git-init    Initialize a new cppm project to an existing git repo
    help        Print this message or the help of the given subcommand(s)
    init        Initialize a cppm project in current directory
    new         Creates a new cppm project
    open        Open a cppm project
    run         Run project's main file
    watch       Constantly watch a file for changes and build/run when changes are detected
```

Commands are likely to change and be updated in the future; this wiki page will be updated frequently during Alpha and Beta testing.

#### Command-Line Flag Functionality
***Note**: Flags may be changed to subcommands in upcomming releases, though their functionality will remain the same.*

`cppm --clean`: cleans out Cppm's `/build` directory

`cppm --config`: configures Cppm's defaults

`cppm --help`: prints the above help message

`cppm --list`: lists all projects configured with cppm

`cppm --no-git`: prevents Cppm from running `git init` automatically after creating a new project

`cppm --remove <PROJECT_NAME>`: removes a cppm project. It takes one argument (required), your project's name. If the project does not exist, Cppm will likely panic

`cppm --toml`: outputs the location of the config file where all project locations are stored

`cppm --version`: prints the current version of cppm

Cppm can be used to only generate a project or used to completely build and run projects.

### Cppm New

```bash
> cppm new
Creates a new cppm project

USAGE:
    cppm.exe new [OPTIONS] <NAME> [EDITOR]

ARGS:
    <NAME>
    <EDITOR>

OPTIONS:
    -c            Generate C files instead of C++ files
    -h, --help    Print help information
```

The command `cppm new` has two arguments; one required, and one optional. The first argument, your project's name, is required. The second argument, your preferred editor, is optional. It should default to your usual editor.

***NOTE**: The editor option currently only takes raw commands for opening a project, such as code, or subl for vscode and sublime. In future releases there will be available aliases and a list of editors that cppm has been tested against.*

The command `cppm new` has a single flag, `cppm -c`, which generates a C project rather than a C++ project.

***NOTE**: `-c` is an optional argument, and when not passed to Cppm, your projects default to C++.*

The `--no-git` flag for `cppm new` has the same functionality as listed in the [Command-Line Flag Functionality](#command-line-flag-functionality) section.

Example `cppm new` usage:
```bash
> cppm new my_project
> cppm new my_project code_editor
> cppm new my_project -c
> cppm --no-git new my_project
```

### Cppm Init

```bash
> cppm init

USAGE:
    cppm.exe init [OPTIONS]

OPTIONS:
    -c            Generate C files instead of C++ files
    -h, --help    Print help information
```

This command is much like `cppm new`, though instead of creating a new directory for your project, it initializes the current directory as a Cppm project.
