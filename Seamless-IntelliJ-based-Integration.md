#### Android Studio, PHPStorm and other IntelliJ-based IDEs
To run Cmder as any IntelliJ-based IDEs, you may follow these steps:

1. Make sure that [the `CMDER_ROOT` environment variable is set](Setting-up-Environment-Variables) to the correct path.  

   **👉Note:** Also make sure you have updated your Cmder installation to the latest version.  
   The following file should exist:  [`[cmder_root]\vendor\bin\cmder_shell.cmd`](https://github.com/cmderdev/cmder/blob/master/vendor/bin/cmder_shell.cmd)

2. In your IDE environment, press <kbd>Ctrl + Alt + S</kbd> and type `terminal` in the search box.

3. In the **Shell path**, change _cmd.exe_ to one of the following:  
   `cmd.exe /k "%CMDER_ROOT%\vendor\bin\cmder_shell.cmd"`  

   <img width="602" alt="Cmder_IntelliJ" src="https://github.com/cmderdev/cmder/assets/4673812/8e40f6f5-b100-48d1-b557-0231c771abb4">

   If you prefer to use PowerShell edition of Cmder, enter this instead:  
   ```
   cmd.exe /c %SystemRoot%/System32/WindowsPowerShell/v1.0/powershell.exe -ExecutionPolicy Bypass -NoLogo -NoProfile -NoExit -Command "Invoke-Expression '. ''%CMDER_ROOT%/vendor/profile.ps1'''"
   ```

4. Press <kbd>Alt + F12</kbd> to open the IDE's terminal with Cmder.

For more information/issues and a demo, read our guide [here](https://github.com/cmderdev/cmder/issues/282) and [here](https://github.com/cmderdev/cmder/issues/1267).
