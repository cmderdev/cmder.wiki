[Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal-preview/9n0dx20hk701) is a new, modern, feature-rich, productive terminal emulator for Windows 10 by Microsoft.

Its main features include multiple tabs, panes, Unicode and UTF-8 character support, a GPU accelerated text rendering engine, and custom themes, styles, and configurations.

**Here's a demo of Windows Terminal with Cmder:**

<img src="https://i.imgur.com/804ejQI.png" width="600" alt="Cmder on Windows Terminal" />

&nbsp;

## Instructions

1. Download and install the Windows Terminal from the Microsoft store:  [download page](https://www.microsoft.com/en-us/p/windows-terminal-preview/9n0dx20hk701)

2. Follow the instructions in [this page](Setting-up-Environment-Variables) to set-up the `%CMDER_ROOT%` environmental variable  
   <sup>**✍ Tip:** If you already have a working environment variable, skip this step</sup>

3. Open **Windows Terminal**, then press <kbd>Ctrl + ,</kbd> (Control-Comma) to open the Settings file (`settings.json`).  

   The settings file will be opened for edit with your default text editor program.

4. Navigate to `profiles` and add the following item to the `list` attribute. You can place it at the top if you want cmder to be the first item in the dropdown selection window.

      ```javascript
          {
                "guid": "{00000000-0000-0000-ba54-000000000132}",
                "name": "Cmder", // You can give a custom name here
                "commandline": "cmd.exe /k %cmder_root%/vendor/init.bat",
                "icon" : " %cmder_root%/icons/cmder.ico",
                "hidden": false
          },
      ```

**👉 Note:** Substitute `[cmder_root]` with your Cmder installation directory, e.g. `C:\apps\cmder` or `%CMDER_ROOT%`.  
<sup>**✍ Tip:** Make sure to [define the environment variable](Setting-up-Environment-Variables) before using `%CMDER_ROOT%` as the `[cmder_root]` portion.</sup>

5. Additional configuration
    * You can make cmder the default console by changing the `defaultProfile` attribute in the settings file to the `guid` of cmder in the settings file. For example, if the `guid` for the cmder is `{00000000-0000-0000-ba54-000000000132}`, change `defaultProfile` value to:
      ```javascript
        "defaultProfile": "{00000000-0000-0000-ba54-000000000132}",
      ```
    * You can specify a starting directory. The default starting directory is `C:\Users\username\`. If you can want to change it, make the following changes.
      ```javascript
          {     
                "guid": "{00000000-0000-0000-ba54-000000000132}",
                "name": "Cmder",
                "commandline": "cmd.exe /k %cmder_root%/vendor/init.bat",
                "startingDirectory": "E:/Codes/", // Specify your directory of choice
                "icon" : " %cmder_root%/icons/cmder.ico",
                "hidden": false
          },
      ```

***

This guide was developed from issue [#2121](https://github.com/cmderdev/cmder/issues/2121)
