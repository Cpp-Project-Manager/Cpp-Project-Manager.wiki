<!-- get a banner thing to put here -->

<h2 align="center"> Requirements </h2>

- Cppm has only been tested on Clang, Clang++, GCC, and G++ so one of these compilers will be needed for c/c++.
- clang-tidy, clangd, and clang-format will be needed if you wish to use cppm's integrated linting and formatting 
- Recommended tools: Git, Visual Studio Code

If you're on Linux, some of these tools may already be installed. **All requirements need to be on your [PATH]()**.

<h2 align="center"> Quick Start </h2>
<p> Cppm needs to be configured on fresh install, after that, unless you install new tools, you don't need to worry about this step again. </p>
<p> Run <code> cppm --config </code> and cppm will configure itself. You can begin using cppm after this. There are some things that may not work with just this step and require you to do a few more things, refer to the next few pages to learn about that. </p>

```
$ cppm --config
Default editor: nvim
Clang is installed.
Clang++ is installed.
Location: /some/path/.cppm/defaults.toml
```

<h2 align="center"> Table of contents </h2>

* [Installation](https://github.com/Maou-Shimazu/Cpp-Project-Manager/wiki/Installation)
* [Usage](https://github.com/Maou-Shimazu/Cpp-Project-Manager/wiki/Usage)