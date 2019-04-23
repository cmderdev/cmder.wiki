## Introduction

[Hyper](https://hyper.is/) is a new type of terminal emulator, built with web-technologies such as [xterm.js](https://xtermjs.org/) and [Electron](https://electronjs.org/).

Hyper has a range of [awesome plugins](https://github.com/bnb/awesome-hyper) and can be used as an alternative to _ConEmu_ as the terminal emulator.

#### Here's a demo of Hyper Cmder:

<img src="https://i.imgur.com/dCFqcnF.png" width="500" alt="Cmder on Hyper" />

## Instructions

To run Cmder with Hyper instead of ConEmu, follow these steps:

1. If you're not using a recent version of Hyper, update to the latest version.
1. Download and install the latest release of Fluent Terminal:  [instructions here](https://github.com/felixse/FluentTerminal#automatic-install)
1. In your **Hyper** terminal environment, press <kbd>Ctrl + ,</kbd> (Control-Comma) to open the _Preferences_ config file.  Alternatively, you may edit the file from `%userprofile%\.hyper.js` with your favorite text editor.
3. Navigate to the near end of the configuration file, find and modify these variables according to the values provided here:

```javascript
    shell: 'cmd.exe',
    shellArgs: ['/k', '[cmder_root]\\vendor\\init.bat'],
    env: { 'TERM':'cygwin' }, // required for git-for-windows
```

Substitute `[cmder_root]` with your Cmder installation directory.  
<sup>**Tip:** You can [define an environment variable](Setting-up-Environment-Variables) to use as `[cmder_root]`.</sup>

✅ You can call this installation **Hyper Cmder** (read Hyper Commander).

#### Recommended Optional Steps:
* In the `plugins` array, you can add the following plugins to use the Monokai color scheme and get a more Cmder-like user interface:
    - `'hyperterm-monokai'`
    - `'hyper-tab-icons'`
    - `'hyper-statusline'`

### Additional configuration
* You can set the tab name as follows:
    ```javascript
    shellArgs: ['/k', 'title Cmder & %CMDER_ROOT%\\vendor\\init.bat'],
    ```

* To start Hyper in a _custom_ default directory, you can use the following configuration
    ```javascript
    shellArgs: ['/k', 'cd /d D:\\Custom^ Folder & %CMDER_ROOT%\\vendor\\init.bat'],
    ```

    ⚠ **NOTE:** You must prepend a `^` symbol before _all_ space characters in path, such that `C:\Test folder\foo bar\baz` becomes `C:\\Test^ folder\\foo^ bar\\baz`.

    **Tip:** Please read <a href="https://github.com/zeit/hyper/issues/2794#issuecomment-387763225">this solution</a> for the Powershell profile.

#### Combining both options
```javascript
    shellArgs: ['/k', 'cd /d D:\\Custom^ Folder & title Cmder & %CMDER_ROOT%\\vendor\\init.bat'],
```

### Optional shells

#### Bash shell
You may use a bash shell (available with Cmder full, and/or Cmder mini with [Cygwin](Integrating-Cygwin) or WSL:

```javascript
    shell: '[CMDER_ROOT]\\vendor\\git-for-windows\\bin\\bash.exe', // ... or path to Cygwin/WSL's bash
    shellArgs: ['--login', '-i'],
    env: { 'TERM':'cygwin' },
```

<sup>**Tip:** Environment variables will not work to specify the path to Cmder, replace `[CMDER_ROOT]` with the actual path!</sup>

#### Powershell
You may use Powershell instead of Cmder's default cmd with clink shell:

```javascript
    shell: 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe',
    shellArgs: ['-ExecutionPolicy', 'Bypass', '-NoLogo', '-NoProfile', '-NoExit', '-Command', 'Invoke-Expression [CMDER_ROOT]\\vendor\\profile.ps1'],
    env: { 'TERM':'cygwin' },
```

<sup>**Tip:** Environment variables will not work to specify the path to Cmder, replace `[CMDER_ROOT]` with the actual path!</sup>

### Need more help?
* Post a comment on the issue [here](https://github.com/cmderdev/cmder/issues/2026) and mention @DRSDavidSoft for help

---

Guide courtesy of @DRSDavidSoft (David Refoua)