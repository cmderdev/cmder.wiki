#### Android Studio, PHPStorm and other IntelliJ-based IDEs
To run Cmder as any IntelliJ-based IDEs, you may follow these steps:

1. Create a new `cmder_shell.bat` file in your Cmder installation directory, with the following contents:
```
@echo off
@cmd.exe /k %~dp0\vendor\init.bat
```

2. In your IDE environment, press <kbd>Ctrl + Alt + S</kbd> and type `terminal` in the search box.
3. In the **Shell path**, change _cmd.exe_ to the following:
`[cmder_root]\cmder_shell.bat`

Substitute `[cmder_root]` with your Cmder installation directory.<br />
<sup>**Tip:** You can [define an environment variable](Setting-up-Environment-Variables) to use as `[cmder_root]`.</sup>

4. Press <kbd>Alt + F12</kbd> to open the IDE's terminal with Cmder.

For more information/issues and a demo, read our guide [here](https://github.com/cmderdev/cmder/issues/282) and [here](https://github.com/cmderdev/cmder/issues/1267).