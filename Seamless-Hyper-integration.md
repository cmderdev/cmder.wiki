## Introduction

[Hyper](https://linkify.me/Zwll6yb) is a new type of terminal emulator, built with web-technologies such as [xterm.js](https://xtermjs.org/) and [Electron](https://electronjs.org/).

Hyper has a range of [awesome plugins](https://github.com/bnb/awesome-hyper) and can be used as an alternative to _ConEmu_ as the terminal emulator.

#### Here's a demo of Hyper with Cmder:

<img src="https://i.imgur.com/dCFqcnF.png" width="500" alt="Cmder on Hyper" />

&nbsp;

✅ You can call this installation **Hyper Cmder** (_read Hyper Commander_).

## Instructions

To run Cmder with Hyper instead of ConEmu, follow these steps:

1. Download and install the latest version of Hyper for Windows:  [download page](https://linkify.me/Zwll6yb)

2. Follow the instructions in [this page](Setting-up-Environment-Variables) to set-up the `%CMDER_ROOT%` environmental variable  
   <sup>**✍ Tip:** If you already have a working environment variable, skip this step</sup>

2. Open **Hyper** terminal, then press <kbd>Ctrl + ,</kbd> (Control-Comma) to open the _Preferences_ settings file.  

   **✍ Tip:** You can also open the file directly from `%userprofile%\.hyper.js`.  

   The settings file will be opened for edit with your default text editor program.

3. Navigate to the near end of the configuration file,  
   look for and modify the variables according to the values provided below:

```javascript
    shell: 'cmd.exe',
    shellArgs: ['/k', '[cmder_root]\\vendor\\init.bat'],
    env: { 'TERM':'cygwin' }, // required for git-for-windows
```

**👉 Note:** Substitute `[cmder_root]` with your Cmder installation directory, e.g. `C:\apps\cmder` or `%CMDER_ROOT%`.  

<sup>**✍ Tip:** Make sure to [define the environment variable](Setting-up-Environment-Variables) before using `%CMDER_ROOT%` as the `[cmder_root]` portion.</sup>

4. In the `plugins` array, add the following plugins to use the Monokai color scheme and get a more Cmder-like user interface:  

```javascript
    'hyperterm-monokai',
    'hyper-tab-icons',
    'hyper-statusline',
```

5. Additional configuration

    * You can set the tab name as follows:
        ```javascript
        shellArgs: ['/k', 'title Cmder & %CMDER_ROOT%\\vendor\\init.bat'],
        ```

    * To start Hyper in a _custom_ default directory, you can use the following configuration
        ```javascript
        shellArgs: ['/k', 'cd /d D:\\Custom^ Folder & %CMDER_ROOT%\\vendor\\init.bat'],
        ```

        **⚠ Note:** You must prepend a `^` symbol before _all_ space characters in path, such that `C:\Test folder\foo bar\baz` becomes `C:\\Test^ folder\\foo^ bar\\baz`.

        **✍ Tip:** Please read <a href="https://github.com/zeit/hyper/issues/2794#issuecomment-387763225">this solution</a> for the Powershell profile.

### Combining both options
```javascript
    shellArgs: ['/k', 'cd /d D:\\Custom^ Folder & title Cmder & %CMDER_ROOT%\\vendor\\init.bat'],
```

## Optional shells

### Bash shell
You may use a bash shell (available with Cmder full, and/or Cmder mini with [Git](https://gitforwindows.org/), [Cygwin](Integrating-Cygwin) or WSL:

**👉 Note:** The `bash.exe` executable must be present in the `%PATH%` environment variable.

```javascript
    shell: '[CMDER_ROOT]\\vendor\\git-for-windows\\bin\\bash.exe', // ... or path to Cygwin/WSL's bash
    shellArgs: ['--login', '-i'],
    env: { 'TERM':'cygwin' },
```

<sup>**✍ Tip:** If the environment variable doesn't work, replace `[CMDER_ROOT]` with the actual path (e.g. `C:\apps\cmder`) to specify the path to Cmder!</sup>

### Powershell
You can use Powershell instead of Cmder's default cmd/clink shell:

```javascript
    shell: 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe',
    shellArgs: ['-ExecutionPolicy', 'Bypass', '-NoLogo', '-NoProfile', '-NoExit', '-Command', 'Invoke-Expression [CMDER_ROOT]\\vendor\\profile.ps1'],
    env: { 'TERM':'cygwin' },
```

<sup>**✍ Tip:** If the environment variable doesn't work, replace `[CMDER_ROOT]` with the actual path (e.g. `C:\apps\cmder`) to specify the path to Cmder!</sup>

### Need more help?
* Post a comment on the issue [here](https://github.com/cmderdev/cmder/issues/2026) and mention @DRSDavidSoft for help

---

Guide courtesy of @DRSDavidSoft (David Refoua)