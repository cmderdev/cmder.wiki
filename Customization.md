&nbsp;

<h2 align="center">
    <img src="https://github.com/cmderdev/cmder/raw/master/icons/icon_256.png" width="96" height="96" /><br><br>
    Cmder Customization Guide<br>
    <sub>A curated list by the community</sub>
</h2>

This page will explain how you can modify the look and different behaviors of Cmder to your needs.  
By the way, You can **[✨ contribute](Customization/_edit) to this page** too!  

<details><summary><strong>📜 Table of contents</strong></summary>
<br/>
<ul>
    <li>
        <a href="#shells">Shells</a>
        <ul>
            <li>
                <a href="#cmd-clink">Cmd/Clink</a>
                <ul>
                    <li>
                        <a href="#prompt-customization">Prompt customization</a> (color, text)
                    </li>
                    <li>
                        <a href="#clink-auto-answer">Clink auto answer</a> (e.g. `Terminate batch job (Y/N)?`)
                    </li>
                </ul>
            </li>
            <li>
                <a href="#powershell">Powershell</a>
            </li>
            <li>
                <a href="#bash">Bash</a>
            </li>
        </ul>
    </li>
    <li>
        <a href="#window">Window</a>
        <ul>
            <li>
                <a href="#icons">Icons</a> – change icon color
            </li>
            <li>
                <a href="#terminal-emulators">Terminal emulators</a>
                <ul>
                    <li>
                        <a href="#hyper-cmder">Hyper with Cmder</a>
                    </li>
                    <li>
                        <a href="#fluent-terminal">Fluent Terminal</a> – blur behind (i.e. "acrylic" effect)
                    </li>
                </ul>
            </li>
            <li>
                <a href="#color-schemes">Color schemes</a>
            </li>
        </ul>
    </li>
</ul>
</details>

### Legend
| name | description |
| ---- | ----------- |
| 👉 Note: | This is an _important_ note to follow |
| 👉 Tip! | This is a _suggestion_ or a _reminder_ |
| **TODO:** | Describes an incomplete section |
| _TBA_ | To be added section |

&nbsp;

## Attention
- The configuration files and modifications need to be placed in the `[cmder_root]\config` directory.  
   Do _not_ edit the files in the `[cmder_root]\vendor` directory, as they will get _overwritten_ on each Cmder update.  
- Make sure you [update to the latest version of Cmder](https://github.com/cmderdev/cmder/releases) before applying customizations to your shell.
   The customization guide below only works with the recent versions of Cmder, older versions do not include the required files for configuration.

&nbsp;

## Shells
Cmder can run a variety of different [shell](https://en.wikipedia.org/wiki/Shell_(computing)) profiles (e.g. `bash`, `cmd` and `powershell`).  

When you open Cmder, the default **cmd** shell is displayed.  If you're using another shell, you need to also configure it to your liking.

&nbsp;

## Cmd/Clink
The shell for `cmd` is enhanced by the enhanced fork of [`Clink`](https://github.com/chrisant996/clink) and [`clink-completions`](https://github.com/vladimir-kotikov/clink-completions) _that are included in your Cmder package_.

Clink is a utility that enhances the native Windows shell cmd.exe with the powerful command line editing features of the GNU Readline library, which provides rich completion, history, and line-editing capabilities. Readline is best known for its use in the Unix shell Bash, the standard shell for Mac OS X and many Linux distributions.

Cmder includes Clink as one of its components and integrates it with cmd.exe by default.

**👉 Note:** In case **Clink** is _disabled_ for some reason, Cmder will fall back to a [similar prompt](https://github.com/cmderdev/cmder/commit/e3d9f81e25b6b6062c372e6461dbeb1d19751a03#diff-173b027f3e273198d67b4e890fbd5fb887094a6a65d8688c880795f9183a290cR209-R210) using the native [PROMPT](https://ss64.com/nt/prompt.html) command, which is not customized using the instructions below.  If loading Clink is skipped or disabled for some reason, please use the `profile` scripts for batch to customize your prompt.

We will explain how you will be able to change properties such as the prompt text, color, and auto-answer to Ctrl-C behavior.

**👉 Note:** Clink uses a programming language _-- called [Lua](https://www.lua.org/) --_ in order to store its configuration files.  You can [read the manual](https://www.lua.org/manual/) to learn the syntax, if you are interested.

If you are a power user, you can also take a look at [Configuring Clink](https://chrisant996.github.io/clink/clink.html#configuring-clink), which goes into great detail to explain how you can customize Clink to your exact needs.  It's a pretty neat component of Cmder!

## Prompt customization
The default prompt text and color are defined in the the `vendor` directory [here](https://github.com/cmderdev/cmder/blob/master/vendor/cmder_prompt_config.lua.default) and should not be modified.  

In order to make persistent changes across updates, you'll need to edit the clink profile file at the following path:  

```
%cmder_root%\config\cmder_prompt_config.lua
```

For example, if you have `nano` text editor installed on your machine (included in the **Cmder Full** version), type this to create or open the file:  
 
```shell
λ nano %cmder_root%\config\cmder_prompt_config.lua
```

**👉 Tip!**  If you don't have the **`nano`** editor (or are not comfortable using it to edit your files), feel free to substitute it with your editor of choice (e.g. `code` for VS Code or `notepad` for Notepad, or even `vim`).

The **full** edition of the Cmder includes **nano** editor as part of [`git`](https://gitforwindows.org/) for Windows.  You can of course also install **nano** separately, or use a different text editor altogether, such as `neovim`.

**👉 Tip!** Hit <kbd>Ctrl</kbd> + <kbd>F</kbd> (using VS Code or Notepad) or <kbd>Ctrl</kbd> + <kbd>W</kbd> (using Nano) to find each entry.

**👉 Tip!** To apply the changes, simply press <kbd>Ctrl</kbd>-<kbd>X</kbd> followed by <kbd>Ctrl</kbd>-<kbd>R</kbd> after saving the file. This will trigger the **[`clink-reload`](https://chrisant996.github.io/clink/clink.html#rlcmd-clink-reload)** command.

### Same-line current working directory

Turn this option on to show the entire prompt in one line, as opposed to different lines for displaying the current directory and the prompt.

**Example:**
```lua
prompt_singleLine = true
```

#### Demo
<img src="https://user-images.githubusercontent.com/4673812/197718732-aeb111cc-5d4f-47bd-9bea-4c40d9fad7f3.png" width=310 />

### Prompt Color
The color is controlled by [escape sequences](https://stackoverflow.com/a/33206814/1454514), which is written as `ESC [ <number> ; <number> ; ... m` in the documentation, or `\x1b[` nnn `m` in our `clink.lua` file.  

For example, `\x1b[1;32;40m` will display a green text.  Each number can be prepended using a semicolon `;` in order to add to the text style (e.g. codes 30-37 set the foreground text color, codes 40-47 set the background color, code 1 makes the text bold.  So `31;47;1` produces a red text in white background in bold).

If you change **`32`** to **`36`**, you'll get a cyan path:  

<img width="130" alt="cmder-cyan" src="https://user-images.githubusercontent.com/4673812/54070755-5cfbe980-4279-11e9-865d-cd5d2e41bfc1.png">

If you change **`32`** to **`33`**, you'll get a yellow path:  

<img width="130" alt="cmder-yellow" src="https://user-images.githubusercontent.com/4673812/54070752-579e9f00-4279-11e9-920e-45d96ab1993b.png">

#### List of colors

|  Color      | Foreground | Background | Bright Foreground | Bright Background |
| ----------- | ---------- | ---------- | ----------------- | ----------------- |
| **Black**   | 30         | 40         | 90                | 100               |
| **Red**     | 31         | 41         | 91                | 101               |
| **Green**   | 32         | 42         | 92                | 102               |
| **Yellow**  | 33         | 43         | 93                | 103               |
| **Blue**    | 34         | 44         | 94                | 104               |
| **Magenta** | 35         | 45         | 95                | 105               |
| **Cyan**    | 36         | 46         | 96                | 106               |
| **White**   | 37         | 47         | 97                | 107               |

#### List of effects

| Code | Effect                  | Description |
| ---- | ----------------------- | ----------- |
| 0    | Reset / Normal          | Turns off all styles and produces a normal prompt |
| 1    | Bold                    | Display text in **bold** or increased intensity |
| 2    | Dim                     | Terminal-dependant; shows text with lighter colors or decreased intensity |
| 3    | Italic                  | Display text in _italic_ |
| 4    | Underline               | Display text with <u>underline</u> |
| 7    | Reverse                 | Swap the colors of background and foreground |

**👉 Tip!** You can chain multiple color codes using the semicolon character, e.g. `1;31;40` will produce a bold text in red on a black background.

Read [this page](https://stackoverflow.com/a/33206814/1454514) for a complete list of colors.

For further customization, have a look at [this comment](https://github.com/cmderdev/cmder/issues/1425#issue-239716316).

Here are the default color codes:

```lua
-- Prompt Element Colors
uah_color = "\x1b[1;33;49m" -- Green = uah = [user]@[hostname]
cwd_color = "\x1b[1;32;49m" -- Yellow cwd = Current Working Directory
lamb_color = "\x1b[1;30;49m" -- Light Grey = Lambda Color
clean_color = "\x1b[37;1m"
dirty_color = "\x1b[33;3m" -- Yellow, Italic
conflict_color = "\x1b[31;1m" -- Red, Bold
unknown_color = "\x1b[37;1m" -- White = No VCS Status Branch Color
```

**👉 Tip!**  The color code `40` will produce a black background, [click here for more details](https://github.com/cmderdev/cmder/issues/2516#issuecomment-888613458).  Use color code `49` for transparent background color.




### Prompt Symbol
You can change the lambda `λ` to _any_ custom UTF-8 character by modifying the `lambda` variable in your lua script.

<!--
<details>
    <summary>
        <strong>You can choose a character from the following table:</strong>
        <br>(Click <b>here</b> to display the table)
    </summary>

_TBA._

</details>
-->

Then replace it with the default symbol, like this:

```lua
prompt_lambSymbol = "★" -- Any character, such as ❯, ›, ➜ or ▶
```

<img width="367" alt="cmder_shell_symbol" src="https://user-images.githubusercontent.com/4673812/54070943-b8c77200-427b-11e9-86a7-45fbdbf9c25e.png">

**👉 Note:** Make sure both your terminal emulator (e.g. ConEmu) and your font (e.g. Consolas) can support and display your character.  

We recommend using [Windows Terminal](Seamless-Windows-Terminal-Integration), [Hyper](Seamless-Hyper-integration), [Terminus](Seamless-Terminus-integration) or [FluentTerminal](Seamless-FluentTerminal-Integration) as your terminal emulator and either [Fira Code](https://github.com/tonsky/FiraCode), [Hasklig](https://github.com/i-tu/Hasklig) or [Source Code Pro](https://github.com/adobe-fonts/source-code-pro) as your font.

Do you prefer any other font such as **Cascadia Code** or **JetBrains Mono**?  Edit this wiki and add your favorite fonts here!

### Clink auto answer
You can configure Cmder to automatically answer `Cmd.exe` messages.

The settings file for the shell is located here:  
```
[cmder_root]\config\clink_settings
```

For example, if you have `nano` text editor installed on your machine, type this to create or open the file:  
 
```shell
λ nano %cmder_root%\config\settings
```

**👉 Tip!** As always, you can use a different text editor (such as `notepad`) instead of `nano`.

### `Terminate batch job (Y/N)?`

**Method 1:** Add for the following subsection:  

```bash
# name: Auto-answer terminate prompt
# type: enum
# options: off,answer_yes,answer_no
cmd.auto_answer = answer_yes
```

_– OR –_

**Method 2:** Enter the following into your Cmder shell:

```shell
clink set cmd.auto_answer answer_yes 
```

Which outputs:

```
Setting 'cmd.auto_answer' set to 'answer_yes'
```

**👉 Note:** Restart Cmder session to take effect, if required.

**Source:** @[edmundo096](https://github.com/edmundo096)   
**See also:** [#108](https://github.com/cmderdev/cmder/issues/108), [#1666](https://github.com/cmderdev/cmder/issues/1666) and [this](https://superuser.com/a/577210/320611) stackoverflow post.

### Using ~ as the home directory

**TODO:** 👉 Tip! [How to use **~** (tilde) for home directory](https://github.com/benavern/cmder_custom)

**Update:** Cmder has more information in this issue: [Use ~ for User's Home directory](https://github.com/cmderdev/cmder/issues/2348)

A solution to make `cd ~` work in Cmder: [here](https://github.com/cmderdev/cmder/issues/1051#issuecomment-702983948)

&nbsp;

Here is the adjusted section on how to customize PowerShell in Cmder:

## PowerShell

PowerShell is a powerful and versatile shell that can run on Windows, Linux, and macOS. Cmder can run PowerShell as one of its shell profiles, and you can customize it to your liking. Here are some ways to do that:

👉 Tip! For PowerShell customization, follow [this link](https://gist.github.com/jchandra74/5b0c94385175c7a8d1cb39bc5157365e).  Also, check out [cmder-powerline-prompt](https://github.com/AmrEldib/cmder-powerline-prompt).

### Prompt Customization

The default prompt for PowerShell in Cmder is defined by the `profile.ps1` file in your Cmder vendor folder. It shows some information such as user name, machine name, current path, and git status. You can change it to something more informative and colorful by using some PowerShell modules such as Posh-Git and Oh-My-Posh.

Posh-Git is a module that adds Git status information to your prompt, such as branch name, changes, and conflicts. You can install it by using PowerShellGet:

```powershell
Install-Module posh-git -Scope CurrentUser
```

Oh-My-Posh is a module that adds theme capabilities to your prompt, such as colors, icons, and separators. You can install it by using PowerShellGet:

```powershell
Install-Module oh-my-posh -Scope CurrentUser
```

To enable Posh-Git and Oh-My-Posh for your PowerShell session, you need to add the following lines to your `user-profile.ps1` file in your Cmder config folder:

```powershell
Import-Module posh-git
Import-Module oh-my-posh
Set-Theme Paradox
```

The last line sets the theme for Oh-My-Posh. You can choose from many themes available in the module, such as Agnoster, Paradox, or Sorin. You can see the list of themes by using:

```powershell
Get-PoshThemes
```

To edit your `user-profile.ps1` file, you can use the following command:

```powershell
notepad $PROFILE.CurrentUserAllHosts
```

You can also use any other editor of your choice.

### Font Customization

To make your prompt look better with Oh-My-Posh, you may want to use a font that supports Powerline symbols and Nerd Fonts icons. Powerline symbols are special characters that create seamless separators and indicators for your prompt. Nerd Fonts icons are glyphs that add some flair and information to your prompt, such as OS logo, programming language logo, or cloud provider logo.

You can download and install some fonts that support Powerline and Nerd Fonts from here: https://www.nerdfonts.com/font-downloads

Some examples of fonts that support Powerline and Nerd Fonts are MesloLGS NF, FiraCode NF, or Hack NF.

To use a font for your PowerShell session in Cmder, you need to change the font settings in Cmder. You can do that by:

1. Open Cmder settings dialog (Win+Alt+P when Cmder window is active) and go to Features > Colors.
2. Check the box for TrueMod (24bit color) support.
3. Go to Main > Main console font and choose the font you want to use, such as MesloLGS NF.
4. Go to Main > Alternative font and choose the same font as above.
5. Check the box for Use alternative font (Monospace) for some pseudographics chars.
6. Click Save settings.

You should see your prompt change to use the new font with Powerline symbols and Nerd Fonts icons.

## Bash
Bash is a popular and powerful shell that can run on Windows, Linux, and macOS. Cmder can run bash as one of its shell profiles, and you can customize it to your liking.

👉 Tip! [How to add **λ** to the bash shell](https://github.com/KebabLord/cmder-lambda-on-bash) and [cygwin](https://github.com/cmderdev/cmder/issues/1195#issuecomment-266332163)

### Bash Installation

Cmder comes with a pre-installed bash, using a vendored git-for-windows installation. This means that you can use git commands and other tools that come with git-for-windows, such as curl, wget, ssh, etc. However, this also means that you may not have the latest version of bash or some other tools that you may need.

If you want to use a different or updated version of bash, you can install it from other sources, such as Cygwin or Babun. Cygwin is a large collection of GNU and Open Source tools that provide functionality similar to a Linux distribution on Windows. Babun is a pre-configured Cygwin with many features and extras.

To install bash from Cygwin or Babun, you need to follow these steps:

1. Download and run the installer for Cygwin or Babun from their websites.
2. Follow the instructions to install the desired packages and components, such as bash, coreutils, grep, sed, etc.
3. Locate the folder where Cygwin or Babun is installed, such as `C:\cygwin64` or `C:\Users\yourname\.babun`.
4. Create a new task in Cmder settings dialog (Win+Alt+P when Cmder window is active) and go to Startup > Tasks.
5. Click the + button to add a new task, and give it a name, such as `bash::cygwin` or `bash::babun`.
6. In the Task parameters box, enter `/icon "C:\cygwin64\Cygwin.ico"` or `/icon "C:\Users\yourname\.babun\cygwin\bin\mintty.exe"` to set the icon for the task.
7. In the Commands box, enter `set "PATH=%ConEmuBaseDirShort%\wsl;%PATH%" & %ConEmuBaseDirShort%\conemu-cyg-64.exe -new_console:p C:\cygwin64\bin\bash.exe --login -i` or `set "PATH=%ConEmuBaseDirShort%\wsl;%PATH%" & %ConEmuBaseDirShort%\conemu-cyg-64.exe -new_console:p C:\Users\yourname\.babun\cygwin\bin\bash.exe --login -i` to launch bash from Cygwin or Babun.
8. Click Save settings.

You should now be able to use bash from Cygwin or Babun in Cmder by selecting the task from the + button in the toolbar.

### Prompt Customization

The default prompt for bash in Cmder is defined by the `profile.d/cmder.sh` file in your Cmder vendor folder. It shows some information such as user name, machine name, current path, and git status. You can change it to something more informative and colorful by using some bash features such as PS1 variable, ANSI escape sequences, and prompt commands.

The PS1 variable is used to define the primary prompt string for bash. It can contain various special characters that are interpreted by bash to display different information. For example, `\u` displays the user name, `\h` displays the host name, `\w` displays the current working directory, etc. You can see the full list of special characters here: https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html

ANSI escape sequences are used to control the color and style of the text in the terminal. They are written as ESC [ <number> ; <number> ; ... m , where ESC is \033 in octal or \e in bash notation. For example, \e[1;32;40m will display a green text on a black background. You can see the full list of ANSI escape sequences here: https://en.wikipedia.org/wiki/ANSI_escape_code

Prompt commands are functions that are executed before displaying each prompt. They can be used to perform some actions or calculations that are needed for the prompt. For example, you can use a prompt command to check the git status of your current directory and display it in your prompt.

#### Bash Prompt Symbol
You can change the lambda `λ` symbol for the bash shell prompt by creating/editing the `~/.config/git/git-prompt.sh` file.  

If it's empty (or non-existent) firstly open the default bash prompt file from [here](https://github.com/cmderdev/cmder/blob/master/vendor/git-prompt.sh), find the first line containing `PS1=` and copy all lines from that line to the last line containing `PS1=` you see (right before the `fi` statement).

Then adjust the `PS1="$PS1"'λ '` line to your liking, and save it.

More information: https://github.com/cmderdev/cmder/blob/master/vendor/git-prompt.sh

#### Example of prompt customization

To customize the prompt for bash in Cmder, you need to add or modify some lines in your `user-profile.sh` file in your Cmder config folder:

```bash
# Define colors
RED="\e[1;31m"
GREEN="\e[1;32m"
YELLOW="\e[1;33m"
BLUE="\e[1;34m"
MAGENTA="\e[1;35m"
CYAN="\e[1;36m"
WHITE="\e[1;37m"
RESET="\e[0m"

# Define prompt command
function prompt_command {
  # Check if the current directory is a git repository
  if git rev-parse --git-dir > /dev/null 2>&1; then
    # Get the current branch name
    branch=$(git branch --show-current)
    # Get the current status
    status=$(git status --short | wc -l)
    # Set the color and icon based on the status
    if [ $status -eq 0 ]; then
      color=$GREEN
      icon="✔"
    else
      color=$RED
      icon="✘"
    fi
    # Set the git part of the prompt
    git_part="[$color$branch$RESET $color$icon$RESET]"
  else
    # Set the git part of the prompt to empty
    git_part=""
  fi
}

# Set the prompt command
PROMPT_COMMAND=prompt_command

# Set the PS1 variable
PS1="$CYAN\u@\h$RESET $YELLOW\w$RESET $git_part $MAGENTAλ$RESET "
```

You can customize the prompt further by changing the colors, icons, or information that are displayed. You can also use some tools or frameworks that can help you create a beautiful and functional prompt, such as Starship, Powerlevel10k, or Bash-it.

## Window
This section explains customizations related to the terminal window (e.g. icon, transparency, acrylic blur, etc)

### Icons

Cmder package includes 6 rainbow-colored icons in addition to the default icon.

<img width="243" alt="cmder_colors" src="https://user-images.githubusercontent.com/4673812/56559697-89fd2500-65b7-11e9-9256-d9d079c21a9a.png">

The icons are available in the `icons` folder:  

```
[cmder_root]\icons\cmder_*.ico
```

You can choose one for the Cmder shortcut.

To do so, right-click on the shortcut file, from **Properties** → **Shortcut** → <kbd>Change Icon...</kbd> open and select the new cmder icon.

### Terminal emulators
Cmder is a terminal package that includes [ConEmu](https://conemu.github.io/) as the underlying terminal emulator, and different shell profiles.

You can replace ConEmu with different terminal emulators, such as [Hyper](Seamless-Hyper-integration), [Terminus](Seamless-Terminus-integration) or [FluentTerminal](Seamless-FluentTerminal-Integration).

#### Hyper Cmder
[Hyper](https://hyper.is/) is a terminal emulator built with web-technologies such as [xterm.js](https://xtermjs.org/) and [Electron](https://electronjs.org/).  [Read more…](Seamless-Hyper-integration)

<img src="https://i.imgur.com/dCFqcnF.png" width="500" alt="Cmder on Hyper" />

#### Fluent Terminal
[Fluent Terminal](https://github.com/felixse/FluentTerminal) is a terminal emulator built with [UWP](https://docs.microsoft.com/windows/uwp) and [xterm.js](https://xtermjs.org/).  It is GPU-accelerated and uses web-technologies.

**Here's how the _acrylic_ blurred-behind looks:**

This effect is achieved using [FluentTerminal](Seamless-FluentTerminal-Integration) integration.

[![Cmder on FluentTerminal UWP, a transparent terminal for Windows with acrylic effect](https://user-images.githubusercontent.com/4673812/51953290-1385d680-2451-11e9-9b06-46978cf738da.jpg)](https://user-images.githubusercontent.com/4673812/51953308-213b5c00-2451-11e9-9820-30760d786b2f.png)

### Color schemes
**👉 Note:** The following color schemes are made for the **ConEmu** terminal emulator.  Other terminal emulators (such as Hyper, Terminus and Fluent Terminal) use different scheme formats.

- **🐼 Panda Syntax Theme for Cmder** – [💾 Download](https://github.com/HamidFaraji/panda-theme-cmder)  
  <img src="https://raw.githubusercontent.com/siamak/Panda-Theme-Cmder/master/screenshot.jpg" />

- **More color schemes** – [💾 Download](https://github.com/hasansujon786/Cmder-Color-Themes)  
  <img src="https://raw.githubusercontent.com/hasansujon786/Cmder-Color-Themes/master/screenshots/oceans16-dark.png" />

- **Dracula for cmder** – [💾 Download](https://github.com/oguhpereira/Dracula-cmder)  
  <img src="https://raw.githubusercontent.com/dracula/cmder/master/screenshot.png" />

- [**➕ Add another color scheme...**](Customization/_edit)