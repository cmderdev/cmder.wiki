## Introduction

🖥 **[Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701)** is a modern, feature-rich, productive terminal emulator for Windows by Microsoft.  It comes pre-installed on Windows 11, and can also be installed on Windows 10.

Some of the features include multiple tabs, panes, Unicode and UTF-8 character support, a GPU-accelerated text rendering engine, and custom themes, styles, and configurations.

It has support for font ligatures, colorful emojis, and a cool blurred-behind background.

**Here's a demo of Windows Terminal with Cmder:**

<img src="https://user-images.githubusercontent.com/4673812/231006693-157863bf-526f-44e2-bc06-fd7a2b833955.png" alt="Cmder on Windows Terminal" width="700" height="454" />

**Note:**
- If you want to replicate the above screenshot with the exact settings, you can use the `settings.json` file from here:  [**📦 TerminalSettings.zip**](https://github.com/cmderdev/cmder/files/11194371/TerminalSettings.zip).  

- Also, you need to download the latest `Agave-Regular.ttf` font from here: [**📜agave.ttf**](https://github.com/blobject/agave/releases)

- The default color palette in the above screenshot is **🖌️ OneHalf Dark**, which is included in the settings.json file and already set as default.  

Alternatively, follow the instructions below to add Cmder as the shell profile:

&nbsp;

## Instructions

1. If not already installed, locate the Windows Terminal from the Microsoft store and install it:  [download page](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701)  
**👉 Note:** Windows 11 comes with Windows Terminal already pre-installed.

2. Follow the instructions in [this page](Setting-up-Environment-Variables) to set up the `%CMDER_ROOT%` environmental variable.  
   <sup>**✍ Tip:** If you already have a working environment variable, skip this step.</sup>

3. Open **Windows Terminal**, then press ⌨️ <kbd>Ctrl</kbd> + <kbd>,</kbd> (Control-Comma) to open the Settings file ⚙️ (`settings.json`).  
   If you see the GUI settings page, from the left side click on the ⚙ icon at the bottom of the sidebar.

   The settings file will be opened in your default text editor program for editing.

4. Navigate to `profiles` section and add the following profile to the `list` attribute. You can place it at the top if you want Cmder to be the first item in the dropdown selection window.

    ```javascript
            {
                "guid": "{00000000-0000-0000-ba54-000000000132}",
                "commandline": "cmd.exe /k \"%cmder_root%/vendor/init.bat\"",
                "icon": "%cmder_root%/icons/cmder.ico",
                "name": "Cmder", // You can give a custom name here
                "closeOnExit": "graceful",
                "hidden": false
            },
    ```

    **👉 Note:** Make sure to [define the environment variable](Setting-up-Environment-Variables) before using the `%CMDER_ROOT%` portion.  
    <!-- <sup>**✍ Tip:** You may instead substitute `%cmder_root%` with the path to your Cmder installation directory, e.g. `C:\apps\cmder`.  However, this is not recommended as the optimal method.</sup> -->

5. Additional configuration
    - You can make **Cmder** the default shell-environment/profile by changing the `defaultProfile` attribute in the settings file to the name of Cmder's profile (i.e. `cmder`) in the settings file.  For example, if the `name` of the Cmder profile is `cmder`, change `defaultProfile` value to:

      ```javascript
        "defaultProfile": "cmder",
      ```

    &nbsp;

    - You can specify a starting directory.  The default starting directory is `C:\Users\username\`, i.e. the home directory.  You can set it to anything you want by making the following changes:

      ```javascript
          {     
                "guid": "{00000000-0000-0000-ba54-000000000132}",
                "commandline": "cmd.exe /k \"%cmder_root%/vendor/init.bat\"",
                "startingDirectory": "E:/Codes/", // Specify your directory of choice
                "name": "Cmder",
                "icon": "%cmder_root%/icons/cmder.ico",
                "hidden": false
          },
      ```

    &nbsp;

    - You can also add the **Monokai-Cmder** color scheme into Terminal's `"schemes": []`  
      (source: https://atomcorp.github.io/themes/?theme=Monokai+Cmder)

      ```javascript
        {
            "name": "Monokai Cmder",
            "black": "#272822",
            "red": "#a70334",
            "green": "#74aa04",
            "yellow": "#b6b649",
            "blue": "#01549e",
            "purple": "#89569c",
            "cyan": "#1a83a6",
            "white": "#cacaca",
            "brightBlack": "#7c7c7c",
            "brightRed": "#f3044b",
            "brightGreen": "#8dd006",
            "brightYellow": "#cccc81",
            "brightBlue": "#0383f5",
            "brightPurple": "#a87db8",
            "brightCyan": "#58c2e5",
            "brightWhite": "#ffffff",
            "background": "#272822",
            "foreground": "#cacaca",
            "selectionBackground": "#cccc81",
            "cursorColor": "#ffffff"
        },
      ```

      After that, modify the Cmder profile with `"colorScheme": "Monokai Cmder",` like this:

      ```javascript
        {
            "guid": "{00000000-0000-0000-ba54-000000000132}",
            "commandline": "cmd.exe /k \"%cmder_root%/vendor/init.bat\"",
            "colorScheme": "Monokai Cmder", // Set the color scheme to "Monokai Cmder"
            "icon": "%cmder_root%/icons/cmder.ico",
            "name": "Cmder",
            "closeOnExit": "graceful",
            "hidden": false
        },
      ```

      #### Monokai Cmder on Windows Terminal
      <img src="https://user-images.githubusercontent.com/4673812/92968014-8cec0480-f48f-11ea-84dc-e839d150a511.png" width="398" height="263" />

    &nbsp;

    - To use Powershell instead of the default clink shell, use the following values:

      ```javascript
          {     
                "guid": "{00000000-0000-0000-ba54-000000000127}",
                "name": "Cmder :: Powershell",
                "commandline": "%SystemRoot%/System32/WindowsPowerShell/v1.0/powershell.exe -ExecutionPolicy Bypass -NoLogo -NoProfile -NoExit -Command \"Invoke-Expression '. ''%cmder_root%/vendor/profile.ps1'''\"",
                "icon": "%cmder_root%/icons/cmder.ico",
                "colorScheme": "Monokai Cmder",
                "hidden": false
          },
      ```

6. **Configure the prompt colors:**  In order to change the prompt colors, modify the following file:
    ```
    %cmder_root%\config\cmder_prompt_config.lua
    ```
    ```lua
    uah_color = "\x1b[1;33;49m" -- Green = uah = [user]@[hostname]
    cwd_color = "\x1b[1;32;49m" -- Yellow cwd = Current Working Directory
    lamb_color = "\x1b[1;30;49m" -- Light Grey = Lambda Color
    clean_color = "\x1b[1;37;49m"
    dirty_color = "\x1b[33;3m"
    conflict_color = "\x1b[31;1m"
    unknown_color = "\x1b[37;1m" -- White = No VCS Status Branch Color
    ```

    For more customizations, please see [Customization](Customization).

    **👉 Note:**  The previous default prompt colors might produce an ugly black background in your acrylic theme, such as below:  
    This was due to use of **[SGR40](https://github.com/cmderdev/cmder/issues/2516#issuecomment-888613458)** color code instead of **SGR49** as in the provided config above.  Using the values provided above will _fix_ the issue.

    <img src="https://i.redd.it/wswsqbf0gmo71.jpg" width=600 />

### Optional Steps

#### Default terminal application

If you're on **Windows 11**, you can set **Microsoft Terminal** as the default Terminal app on windows, so even if you type `cmd.exe` in the run menu, the new terminal app will open instead ([reference](https://devblogs.microsoft.com/commandline/windows-terminal-as-your-default-command-line-experience/)).

Then, together with the **Default profile** option set to Cmder, you can get the option to launch **Cmder** instead of Command Prompt in a more modern and safe way.

1. Press <kbd>Ctrl</kbd> + <kbd>,</kbd> (Control-Comma) to access **Terminal Settings**
2. Set the **Default terminal application** to **Windows Terminal**
3. Click **Save**

With this mechanism, you can take use of the <kbd>Win</kbd> + <kbd>X</kbd> keys to open the terminal quickly.

<img src="https://user-images.githubusercontent.com/4673812/189500756-887788ae-d7e9-40b4-bd8e-98ebd2d5465e.png" width=500 />

#### Atom OneDark Scheme

You can set the default profile values to have a better-looking color scheme, such as **[OneHalfDark](https://github.com/sonph/onehalf/tree/master/windowsterminal)** and optionally with the **[agave](https://github.com/blobject/agave)** monospace font:

```json
        "defaults":
        {
            "closeOnExit": "never",
            "colorScheme": "OneHalfDark",
            "cursorColor": "#FFFFFF",
            "cursorShape": "vintage",
            "font":
            {
                "face": "agave",
                "size": 12
            },
            "historySize": 9001,
            "opacity": 90,
            "padding": "4, 4, 4, 4",
            "snapOnInput": true,
            "startingDirectory": "%USERPROFILE%",
            "useAcrylic": true
        },
```

- Reference: https://learn.microsoft.com/en-us/windows/terminal/customize-settings/color-schemes

```json
        {
            "background": "#282C34",
            "black": "#5A6374",
            "blue": "#61AFEF",
            "brightBlack": "#5A6374",
            "brightBlue": "#61AFEF",
            "brightCyan": "#56B6C2",
            "brightGreen": "#98C379",
            "brightPurple": "#C678DD",
            "brightRed": "#E06C75",
            "brightWhite": "#DCDFE4",
            "brightYellow": "#E5C07B",
            "cursorColor": "#FFFFFF",
            "cyan": "#56B6C2",
            "foreground": "#DCDFE4",
            "green": "#98C379",
            "name": "OneHalfDark",
            "purple": "#C678DD",
            "red": "#E06C75",
            "selectionBackground": "#FFFFFF",
            "white": "#DCDFE4",
            "yellow": "#E5C07B"
        },
```

***

This guide was developed initially from issue [#2121](https://github.com/cmderdev/cmder/issues/2121)

**More information:**
- [Windows Terminal + Cmder = ❤️](https://medium.com/talpor/windows-terminal-cmder-%EF%B8%8F-573e6890d143)
- [Configure Windows Terminal and Cmder](https://www.bluebill.net/windows_terminal_and_cmder.html)

### Demo

#### Windows Terminal Cmder

<img src="https://user-images.githubusercontent.com/7318053/121807693-3c265980-cc23-11eb-8526-2e65644a1ef3.png" width="800" />


#### Default Cmder (with ConEmu)

<img src="https://user-images.githubusercontent.com/7318053/121807815-bfe04600-cc23-11eb-9b4a-ffb51ccd20fd.png" width="800" />
