<!-- get a banner thing to put here -->

<h2 align="center"> Requirements </h2>

- Cppm has only been tested on Clang, Clang++, GCC, and G++ so one of these compilers will be needed for c/c++.
- clang-tidy, clangd, and clang-format will be needed if you wish to use cppm's integrated linting and formatting 
- Recommended tools: Git, Visual Studio Code

If you're on Linux, some of these tools may already be installed. **All requirements must be on your PATH** (See Below).


<h2 align="center"> Installation </h2>

There are three ways to get cppm:
1. [Download](https://github.com/Cpp-Project-Manager/Cpp-Project-Manager/releases/latest) the latest build for Windows.
2. Install with Cargo `cargo install cppm`
3. Get with our [custom installer](https://github.com/maou-shimazu/cppm-installer). (Not recommended, is being rewritten at the moment.)

If you installed cppm from GH, you must place it in a directory that is on your PATH (See below)

How to add directories to the path on [windows](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/).
How to add directories to the path on [Linux](https://medium.com/codex/adding-executable-program-commands-to-the-path-variable-5e45f1bdf6ce).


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