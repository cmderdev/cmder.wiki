#### Install portable version of vsCode

Just follow the [official instructions](https://code.visualstudio.com/docs/editor/portable)

#### VS Code Terminal
To run Cmder as the VS Code terminal, you may follow these steps:

1. In the **Visual Studio Code** environment, press <kbd>Ctrl + ,</kbd> (Control-Comma) to open the _Preferences_ → _User Settings_.
2. Append or modify the following variables into your configuration file:

```json
  "terminal.integrated.shell.windows": "cmd.exe",

  "terminal.integrated.shellArgs.windows": [
      "/k", "[cmder_root]\\vendor\\init.bat"
  ],
```

(Substitute `[cmder_root]` with your Cmder installation directory.)

3. Press <kbd>Ctrl + `</kbd> (Control-Tilde) to open VS Code's terminal.
   You may now use Cmder with VS Code.

For more information/issues, read our [guide](https://github.com/cmderdev/cmder/issues/1704). Here's a [demo](https://imgur.com/RKN3Avl).

### Use PowerShell instead of cmd.exe

Microsoft are trying to make PowerShell the default shell for Windows 10. To integrate cmder with VSCode using PowerShell, use the following settings, everything else is the same as above.

```json
    "terminal.integrated.shell.windows": "C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",

    "terminal.integrated.shellArgs.windows": [
        "-ExecutionPolicy", "Bypass", 
        "-NoLogo", "-NoProfile", "-NoExit", 
        "-Command", ". 'C:\\apps\\cmder\\vendor\\conemu-maximus5\\\\..\\\\profile.ps1'"
    ]
```

#### Automatically open vsCode at startup, as well as use its build-in terminal

Related to [#1758](https://github.com/cmderdev/cmder/pull/1758), make sure your Cmder have the "%flag_exists%" function.

In my case:

1. I put vsCode into `%cmder_root%\bin\vsCode` folder,

(%cmder_root% is the environment variable of your Cmder installation directory.)

2. I use the following variables as my configuration file:

```json

"terminal.integrated.shellArgs.windows": [
  "/k",
  "%cmder_root%\\vendor\\init.bat",
  "/noautorun"
],

```

3. I use the following commands in `user-profile.cmd` to run vsCode at startup:

```batch

set "vsCodeData=%cmder_root%\bin\vsCode\data"

call %flag_exists% NOT "/noautorun" "cmd /c start %cmder_root%\bin\vsCode\Code.exe %* %vsCodeData%\code.code-workspace"

```


Of course, you should change the location of the `profile.ps1` file according to your installation. 

Note the double backslashes which are required. Also note that `C:\apps\cmder\vendor\conemu-maximus5` would be the value of `%ConEmuDir%` (`$env:ConEmuDir` in PowerShell) but that environment variable is not available to VSCode.