You can install either [Cygwin](https://cygwin.com/) or [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to use the familiar Unix/Linux tools on Windows.

Cygwin is a free and open-source implementation of GNU/Posix tools (like `ls`, `nano`, `vim`, etc).

### Integrating Cygwin with Cmder
1. Install Cygwin
    * https://cygwin.com/install.html
    * **Recommended** Install apt-cyg: https://github.com/transcode-open/apt-cyg
    * Add Cygwin installation to PATH ([How to?](#Add-Cygwin-to-Path))
2. Install the 'chere' package in Cygwin (e.g. by running `apt-cyg install chere` inside Cygwin console). 
2. Create a new task by clicking the `+` button in Startup > Tasks
3. Edit the name to something more recognizable (Cygwin)
5. Figure out the install directory of Cygwin and replace `<cygwin_dir>` with it in the following instructions
4. Change Task parameters to `/icon <cygwin_dir>\Cygwin-Terminal.ico`
5. Change Commands to `<cygwin_dir>\cygwin.bat -c "/bin/xhere /bin/bash.exe '%V'"`
6. (Optional) Set a Hotkey like `LShift + Alt + 3` to open Cygwin in Cmder

![](http://i.imgur.com/LvDb2ut.png)

### Add Cygwin to Path
After the installation, you can Cygwin binaries to `PATH` so that you can use them natively in a Windows shell (e.g. Cmder).

1. Open **System Properties** using either:
    - _Control Panel_ → System → Advanced system settings
    - <kbd>**⊞** Win</kbd> + <kbd>Pause/Break</kbd>
    - <kbd>**⊞** Win</kbd> + <kbd>R</kbd> → `sysdm.cpl` → <kbd>Enter</kbd>
2. Click on **Environment Variables…** in the _Advanced_ tab
3. From the _System variables_ (or _User variables_ if you are not an admin),  
   select the **Path** variable and click _Edit…_
4. Depending on what version of Windows you have:
    - **Windows 10**: Click on _New…_ button and enter the following:
    - **Windows 7**: Append a `;` character to the end of line, then enter the following:
    ```
    C:\Cygwin\bin
    ```
    ✅ **Note:** In case you didn't install Cygwin to its default folder, you should substitute this path with **your** installation directory.  
    This should the installation directory followed by `\bin` for the binaries directory.  
    e.g.: `C:\cygwin64\bin`

    **Tip:** Don't forget to prepend the **;** on Windows 7 and older, e.g.:  
    `[current_path]`**`;C:\Cygwin\bin`**

5. Press the **Ok** button where needed, until all open windows are saved.

Further discussions can be made [here](https://www.reddit.com/r/cmder/comments/9ih10l/cygwin_integration/).
