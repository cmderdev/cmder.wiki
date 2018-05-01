
### Integrating Cygwin with Cmder
1. Install Cygwin
    * https://cygwin.com/install.html
    * **Recommended** Install apt-cyg: https://github.com/transcode-open/apt-cyg
2. Install the 'chere' package in Cygwin (e.g. by running `apt-cyg install chere` inside Cygwin console). 
2. Create a new task by clicking the `+` button in Startup > Tasks
3. Edit the name to something more recognizable (Cygwin)
5. Figure out the install directory of Cygwin and replace `<cygwin_dir>` with it in the following instructions
4. Change Task parameters to `/icon <cygwin_dir>\Cygwin-Terminal.ico`
5. Change Commands to `<cygwin_dir>\cygwin.bat -c "/bin/xhere /bin/bash.exe '%V'"`
6. (Optional) Set a Hotkey like `LShift + Alt + 3` to open Cygwin in Cmder

![](http://i.imgur.com/LvDb2ut.png)
