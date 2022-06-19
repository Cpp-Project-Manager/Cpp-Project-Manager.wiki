## Basic usage of cppm

### Getting Started

So the first thing needed when cppm has just been installed is to run `cppm --config`, and it'll ask for your default editor.
You should see something like this:
```
$ cppm --config
Default editor: nvim
Clang is installed.
Clang++ is installed.
Location: /some/path/.cppm/defaults.toml
```
If you don't, it is still fine.

After that you are free to start using cppm.

Running `cppm --help` produces this output

```
cppm 3.0.3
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

Commands may change or be updated in the future. The wiki will be frequently updated during Alpha and Beta testing.

General flag functionality: \
NOTICE: Flags may be changed to subcommands in upcomming releases but their functionality will still be the same. \
`cppm --clean` cleans out cppm's /build directory \
`cppm --config` configures cppm's defaults \
`cppm --help` prints the help message \
`cppm --list` lists all projects configured with cppm \
`cppm --no-git` disables cppm's git integration \
`cppm --remove` removes a cppm project. It takes 1 required argument \<REMOVE> which is the name of the project you want to remove. If the project does not exist, the program might panic or just not do anything. \
`cppm --toml` outputs the location of the config file where all project locations are stored \
`cppm --version` prints the current version of cppm

Cppm can be used to only generate a project or used to completely build and run projects.

```
cppm.exe-new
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

cppm new takes 1 required argument, \<NAME> which is the name of your project, 1 optional argument, \*\<EDITOR> which is the editor you want to use to open the project.

\*The editor option currently only takes raw commands for opening a project, such as code, or subl for vscode and sublime. In future releases there will be available aliases and a list of editors that cppm has been tested against.

cppm new has 1 flag, -c which generates a C project and compiles it as such.

The `--no-git` flag generates a project without initalizing an empty git repository in it.

Examples: \
`cppm new my_project` \
`cppm new my_project code` \
`cppm new my_project -c` \
`cppm --no-git new my_project`

```
cppm.exe-init

USAGE:
    cppm.exe init [OPTIONS]

OPTIONS:
    -c            Generate C files instead of C++ files
    -h, --help    Print help information
```

`cppm init` is much like new, but it creates a project in the current working directory(the directory the terminal is in).