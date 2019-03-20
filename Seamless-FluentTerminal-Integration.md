### FluentTerminal
[FluentTerminal](https://github.com/felixse/FluentTerminal) is a terminal emulator based on UWP _– i.e. Universal Windows Platform –_ and built with web-technologies, that can be used as an alternative to ConEmu.  

A neat feature of [UWP apps](https://docs.microsoft.com/windows/uwp) in general is that they can leverage the [Acrylic](https://docs.microsoft.com/en-us/windows/uwp/design/style/acrylic) effect of Microsoft's [Fluent](https://www.microsoft.com/design/fluent) Design, which can produce awesome blurred-behind visuals.  

#### Demo of the Acrylic Terminal Effect
[![Cmder on FluentTerminal UWP, a transparent terminal for Windows with acrylic effect](https://user-images.githubusercontent.com/4673812/51953290-1385d680-2451-11e9-9b06-46978cf738da.jpg)](https://user-images.githubusercontent.com/4673812/51953308-213b5c00-2451-11e9-9820-30760d786b2f.png)

**FluentTerminal uses [xterm.js](https://xtermjs.org/) and is GPU-accelerated.**

### To run Cmder under FluentTerminal, follow these steps:

1. Download and install the latest release of FluentTerminal:  [instructions](https://github.com/felixse/FluentTerminal#automatic-install)
2. Save the following file under `Monokai.flutecolors` on your Desktop:  
   [**📦 Monokai.flutecolors**](https://gist.githubusercontent.com/DRSDavidSoft/efe8dec3d0982226326299cd23be0386/raw/e8fdf937333447bd04b2a730061f93d47addd8f3/Monokai.flutecolors)  
   <sup>**Tip:** Make sure your filename doesn't end in `.txt` when you save it.</sup>  
3. Follow the instructions in [this page](Setting-up-Environment-Variables) to set-up the `%CMDER_ROOT%` environmental variable  
   <sup>If you already have a working environment variable, skip this step</sup>
4. Open Fluent Terminal and go to **⚙ Settings**, using <kbd>Ctrl + ,</kbd> (Control-Comma) hotkey
5. Navigate to Themes → **🖌 Import**, select **Monokai.flutecolors** from your Desktop,  
   then click on **✓ Set Active**
6. Navigate to Profiles → **➕ Create new**, and enter the following into the fields:

    - **Name:** Cmder/Cmd
    - **Shell executable location:** `C:\Windows\System32\cmd.exe`
    - **Working directory:** `C:\Users\[Username]`  
      <sup>**Tip:** Substitute `[Username]` with your username, e.g.: `C:\Users\David`.</sup>
    - **Arguments:**
      ```batch
      /k title Cmder/Cmd & "%CMDER_ROOT%\vendor\init.bat"
      ```
    - **Theme:** Monokai
    - **Keyboard Shortcut:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>c</kbd> or whatever you prefer.

      <sup> **Tip:** So you can launch more tabs.</sup>

4. Click **💾 Save**

5. Click **✓ Set Default**

6. _(Optional)_ In the Terminal tab, reduce the "Background opacity" to around `0.30` for a better effect

7. Close _FluentTerminal_, and re-open it.  
   Done!

### Optional Profiles
You may add the following optional shells in addition to Cmder's default clink shell:

#### Cmder/Bash Profile
1. Navigate to Profiles → **➕ Create new**, and enter the following into the fields:
    - **Name:** Cmder/Bash
    - **Shell executable location:** `[CMDER_ROOT]\vendor\git-for-windows\bin\bash.exe`  
      <sup>**Tip:** Environment variables will not work to specify the path to Cmder, replace `[CMDER_ROOT]` with the actual path!</sup>
    - **Working directory:** `C:\Users\[Username]`  
      <sup>**Tip:** Substitute `[Username]` with your username, e.g.: `C:\Users\David`.</sup>
    - **Arguments:**
      ```bash
      --login -i
      ```
    - **Theme:** Monokai
    - **Keyboard Shortcut:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>b</kbd> or whatever you prefer.  
      <sup>**Tip:** So you can launch more tabs.</sup>

2. Click **💾 Save**

#### Cmder/Powershell
1. Navigate to Profiles → **➕ Create new**, and enter the following into the fields:
    - **Name:** Cmder/Powershell
    - **Shell executable location:** `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
    - **Working directory:** `C:\Users\[Username]`  
      <sup>**Tip:** Substitute `[Username]` with your username, e.g.: `C:\Users\David`.</sup>
    - **Arguments:**
      ```powershell
      -ExecutionPolicy Bypass -NoLogo -NoProfile -NoExit -Command "Invoke-Expression '. ''[CMDER_ROOT]\vendor\profile.ps1'''"
      ```
      <sup>**Tip:** Environment variables will not work to specify the path to Cmder, replace `[CMDER_ROOT]` with the actual path!</sup>
    - **Theme:** Monokai
    - **Keyboard Shortcut:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>p</kbd> or whatever you prefer.  
      <sup>**Tip:** So you can launch more tabs.</sup>

2. Click **💾 Save**

&nbsp;

### Spaces in path

⚠ **CAUTION:** The command line interpreter in Windows has some issues with _spaces in the path_, such as `C:\Program Files (x86)\Cmder`.  We do _not recommended_ to install Cmder in a path that contains spaces.

The instructions outlined above should work correctly, but in case you are having a problem, please read below.

To avoid any conflicts, it is recommended to install Cmder in a path that does not contain any spaces, such as: `C:\apps\Cmder` or `C:\tools\Cmder`.

You may _also_ have to escape the parentheses `(` and `)` as well as spaces. Here's an example:
```
C:\Program Files (x86)\Cmder  →  "C:\\Program^ Files^ ^(x86^)\\Cmder"
```

For more information, please read [this](https://github.com/cmderdev/cmder/issues/2026#issuecomment-458873541) comment.

&nbsp;

### Need more help?
* Post a comment on the issue [here](https://github.com/cmderdev/cmder/issues/2026) and mention @DRSDavidSoft for help
