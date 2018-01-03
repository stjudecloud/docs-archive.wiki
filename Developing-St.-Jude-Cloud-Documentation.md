# Introduction

The St. Jude Cloud 'technical documentation' is a set of documents that advise users of SJCloud on how to interact with the site. Each of the tools exposed at https://platform.stjude.cloud/tools has detailed user guide describing briefly what each pipeline does, then giving detailed instruction on how operation of the tool is conducted and how results can be interpreted. It is _crucially_ important that the documentation be comprehensive and accessible to all different audiences for your tool to be adopted as an official offering of SJCloud.

# Development

## Dependencies

The following software is required for writing St. Jude Cloud technical documentation. Please click on the install links for each of the software below and ensure that the install process completes for each. If you have questions, please visit https://stjude.cloud/contact and specify "Technical Question".

| Dependency | Links | Notes |
|---|---|---|
| Git | [Install](https://gist.github.com/derhuerst/1b15ff4652a867391f03) | Windows: install with default settings |
| Python 3 | [Install](https://www.python.org/downloads/) | Windows: ensure you select the "Add to PATH" option |
| Visual Studio Code _(Recommended)_ | [Install](https://code.visualstudio.com/) | |
| ConEmu _(Recommended for Windows)_ | [Install](https://conemu.github.io/en/Downloads.html) | Use instead of `cmd.exe` |

## Windows Development

**Setup Environment**

1. Open a command prompt by clicking the Start button (bottom left corner) and typing 'cmd.exe'.
2. Type `git` and press `<Enter>`. You should see a long usage guide as output. If you see something resembling 'command not found', please ensure that you've installed `git` correctly.
3. Run `git clone https://github.com/stjude/sjcloud-docs.git` to get a local copy of the repository that you can work inside.
4. Run `cd sjcloud-docs` to change to the correct directory.
5. Run `call make.bat install-deps` to install all of the dependencies of the project.

**Develop Documentation**

1. Open a command prompt by clicking the Start button (bottom left corner) and typing 'cmd.exe'.
2. Run `cd sjcloud-docs/` to change to the correct directory.
3. Run `call make.bat livehtml`. This command will run in the background for as long as you are developing the documentation.
4. If it does not open up automatically after 10 or so seconds, open your web browser to `http://localhost:8000`. You should see the documentation rendered as an HTML page.
5. Start the Visual Studio Code editor (or your favorite editor) and open the `sjcloud-docs` folder.
6. As you make changes to the documentation, you should see the HTML update in the browser (after reloading the page).


## Mac/Linux Development

**Setup Environment**

1. Open a terminal by pressing `<Command-Space>`, typing "Terminal", and pressing `<Enter>`.
2. Type `git` and press `<Enter>`. You should see a long usage guide as output. If you see something resembling 'command not found', please ensure that you've installed `git` correctly.
3. Run `git clone https://github.com/stjude/sjcloud-docs.git` to get a local copy of the repository that you can work inside.
4. Run `cd sjcloud-docs` to change to the correct directory.
5. Run `make install-deps` to install all of the dependencies of the project.

**Develop Documentation**

1. Open a terminal by pressing `<Command-Space>`, typing "Terminal", and pressing `<Enter>`.
2. Run `cd sjcloud-docs/` to change to the correct directory.
3. Run `make livehtml`. This command will run in the background for as long as you are developing the documentation.
4. If it does not open up automatically after 10 or so seconds, open your web browser to `http://localhost:8000`. You should see the documentation rendered as an HTML page.
5. Start the Visual Studio Code editor (or your favorite editor) and open the `sjcloud-docs` folder.
6. As you make changes to the documentation, you should see the HTML update in the browser (after reloading the page).

# Writing Documentation

TODO