### Launch from `CMD.EXE`
You can start Cmder's shell in other terminals.

1. Create a `cmder_shell.bat` file with the following content:
   ```batch
   @if "%cmder_init%" == "1" (goto :eof) else (set cmder_init=1)
   @pushd %CMDER_ROOT%
   @call "%CMDER_ROOT%\vendor\init.bat" /f
   @popd
   ```

2. Save it in your Cmder installation folder:  
   `[cmder_root]\cmder_shell.bat`

3. **Important** Add Cmder's installation path to `%PATH%`:  
   https://github.com/cmderdev/cmder/wiki/Setting-up-Environment-Variables#3-adding-to-path

4. Type `cmder_shell` from CMD to get the Cmder's shell:

   <img width="416" alt="cmd-cmder" src="https://user-images.githubusercontent.com/4673812/54699710-c8319f80-4b46-11e9-913e-913951bad349.png">

5. _Optional_ Install **OneHalfDark** color scheme:
   1. Install Microsoft's [`ColorTool.exe`](https://github.com/microsoft/terminal/tree/master/src/tools/ColorTool#installing) from [here](https://github.com/microsoft/terminal/releases/download/1904.29002/ColorTool.zip)
   2. Download [OneHalfDark.itermcolors](https://raw.githubusercontent.com/microsoft/terminal/main/src/tools/ColorTool/schemes/OneHalfDark.itermcolors)
   3. Read this [guide](https://devblogs.microsoft.com/commandline/introducing-the-windows-console-colortool/) to apply the color scheme, for example:
   ```batch
   colortool -b OneHalfDark
   ```

   **Demo:**
   
   <img width="498" alt="cmder_shell_in_cmd exe" src="https://user-images.githubusercontent.com/4673812/54700720-cec11680-4b48-11e9-8077-6f76e02a40df.png">

#### Add to `AutoRun`
If you add `cmder_shell.bat` to the `AutoRun` registry key, the Cmder shell will start in `CMD.EXE` each time you open a new cmd window.

1. Open `RegEdit.exe` and navigate to the following key (Create the Key if it doesn't exist):
   - For *Current User Only:* `HKEY_CURRENT_USER\Software\Microsoft\Command Processor`
   - For *All users on the PC:* `HKEY_LOCAL_MACHINE\Software\Microsoft\Command Processor`
2. Either _Edit_ or _Create a new_ key to create a String (`REG_SZ`) and enter the name as `AutoRun`, then enter the following as Data:
```
cmder_shell.bat
```

3. Assuming that you have followed the [`%PATH%` instructions](https://github.com/cmderdev/cmder/wiki/Setting-up-Environment-Variables#3-adding-to-path) correctly, every time you open the `CMD.EXE`, you'll have the Cmder shell in your terminal.