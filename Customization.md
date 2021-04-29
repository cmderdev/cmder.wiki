&nbsp;

<h2 align="center">
    <img src="https://github.com/cmderdev/cmder/raw/master/icons/icon_256_blue.png" width="96" height="96" /><br><br>
    Cmder Customization Guide<br>
    <sub>A curated list by the community</sub>
</h2>

This page will explain how you can modify the look and different behaviors of Cmder to your needs.  
BTW, You can **[✨ contribute](Customization/_edit) to this page** too!  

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
- Do _not_ edit the files in the `[cmder_root]\vendor` directory, as they will get _overwritten_ on each Cmder update.  
- Make sure you [update to the latest version of Cmder](https://cmder.net/) before applying customizations to your shell.

&nbsp;

## Shells
Cmder can run a variety of different [shell](https://en.wikipedia.org/wiki/Shell_(computing)) profiles (e.g. `bash`, `cmd` and `powershell`).  

**TODO:** 👉 Tip! [How to use **~** (tilde) for home directory](https://github.com/benavern/cmder_custom)

When you open Cmder, the default **cmd** shell is displayed.

**Update:** Cmder has more information in this issue: [Use ~ for User's Home directory](https://github.com/cmderdev/cmder/issues/2348)

A solution to make `cd ~` work in Cmder: [here](https://github.com/cmderdev/cmder/issues/1051#issuecomment-702983948)

&nbsp;

### Cmd/Clink
The shell for `cmd` is enhanced by [`clink`](https://github.com/mridgers/clink) and [`clink-completions`](https://github.com/vladimir-kotikov/clink-completions) _that are included in your Cmder package_.

We will explain how you will be able to change properties such as the prompt text, color, and auto answer behavior.

**👉 Note:** Clink uses a programming language _-- called [Lua](https://www.lua.org/) --_ in order to store its configuration files.  You can [read the manual](https://www.lua.org/manual/) to learn the syntax, if you are interested.

### Prompt customization
The prompt text and color are defined in the the `[cmder_root]\vendor\clink.lua` file.

In order to make persistent changes across updates, you'll need to create a new file at the following path:  

```
%cmder_root%\config\my_prompt.lua
```

For example, if you have `nano` text editor installed on your machine, type this to create or open the file:  
 
```shell
λ nano %cmder_root%\config\my_prompt.lua
```

**👉 Note:** In this example, `my_prompt.lua` and `my_prompt_filter()` refer to your desired name for file/function name, and can be replaced to any other name following the same naming convention (e.g. `super_awesome_config.lua`, etc.)

**👉 Tip!** The **full** edition of the Cmder includes **nano** editor as part of [`git`](https://gitforwindows.org/) for Windows.  You can of course also install **nano** separately, or use a different text editor (such as `notepad`) altogether.

Insert (or edit) the following lines:  

```lua
    local cmder_prompt = "\x1b[1;32;40m{cwd} {git}{hg}{svn} \n\x1b[2;37;40m{lamb} \x1b[0m"
    local lambda = "λ"
```

**👉 TODO:** We assume that you have copied the required functions from the default `[cmder_root]\vendor\clink.lua` file.  Otherwise, you need to edit the default file for now -- until I wrote a guide for [the correct approach](https://github.com/cmderdev/cmder/issues/338#issuecomment-451781801) to register the custom file.

#### Same-line current working directory
In your `cmder_prompt` variable, remove **`\n`** that comes between `{cwd}` and `{lamb}` (Hit <kbd>Ctrl</kbd> + <kbd>F</kbd> → `\n` to find it, then remove it.)

**Example:**
```lua
    local cmder_prompt = "\x1b[1;32;40m{cwd} {git}{hg}{svn} \x1b[2;37;40m{lamb} \x1b[0m"
    local lambda = "λ"
```

#### Prompt Color
The color is controlled by [escape sequences](https://stackoverflow.com/a/33206814/1454514), which is written as `ESC [` in the documentation or `\x1b[` in our `clink.lua` file.  

For example, `\x1b[1;32;40m{cwd}` will display the path (`{cwd}`) in green.

If you change **`32`** to **`36`**, you'll get cyan path:  

<img width="130" alt="cmder-cyan" src="https://user-images.githubusercontent.com/4673812/54070755-5cfbe980-4279-11e9-865d-cd5d2e41bfc1.png">

If you change **`32`** to **`33`**, you'll get yellow path:  

<img width="130" alt="cmder-yellow" src="https://user-images.githubusercontent.com/4673812/54070752-579e9f00-4279-11e9-920e-45d96ab1993b.png">

Read [this page](https://stackoverflow.com/a/33206814/1454514) for a complete list of colors.

For further customization, have a look at [this comment](https://github.com/cmderdev/cmder/issues/1425#issue-239716316).

#### Prompt Symbol
You can change the lambda `λ` to _any_ custom UTF-8 character by modifying the `lambda` variable in your lua script.

<details>
    <summary>
        <strong>You can choose a character from the following table:</strong>
        <br>(Click <b>here</b> to display the table)
    </summary>

_TBA._

</details>

Then replace it with the default symbol, like this:

```lua
    local lambda = "★"
```

<img width="367" alt="cmder_shell_symbol" src="https://user-images.githubusercontent.com/4673812/54070943-b8c77200-427b-11e9-86a7-45fbdbf9c25e.png">

**👉 Note:** Make sure both your terminal emulator (e.g. ConEmu) and your font (e.g. Consolas) can support and display your character.  

I recommend using [Hyper](Seamless-Hyper-integration), [Terminus](Seamless-Terminus-integration) or [FluentTerminal](Seamless-FluentTerminal-Integration) as your terminal emulator and either [Fira Code](https://github.com/tonsky/FiraCode), [Hasklig](https://github.com/i-tu/Hasklig) or [Source Code Pro](https://github.com/adobe-fonts/source-code-pro) as your font.

### Clink auto answer
You can configure Cmder to automatically answer `Cmd.exe` messages.

The settings file for the shell is located in here:  
```
[cmder_root]\config\settings
```

For example, if you have `nano` text editor installed on your machine, type this to create or open the file:  
 
```shell
λ nano %cmder_root%\config\settings
```

**👉 Tip!** You can use a different text editor (such as `notepad`) instead of `nano`.

#### `Terminate batch job (Y/N)?`

**Method 1:** Look for the following subsection:  

```bash
# name: Auto-answer terminate prompt
# type: enum
#  0 = Disabled
#  1 = Answer 'Y'
#  2 = Answer 'N'
# Automatically answers cmd.exe's 'Terminate batch job (Y/N)?' prompts. 0 =
# disabled, 1 = answer 'Y', 2 = answer 'N'.
terminate_autoanswer = 1
```

_– OR –_

**Method 2:** Enter the following into your Cmder shell:

```shell
clink set terminate_autoanswer 1
```

Which outputs:

```
Settings 'terminate_autoanswer' set to '1'
```

_– If getting `ERROR: Setting 'terminate_autoanswer' not found.` message: –_

**Method 3:** Enter the following into your Cmder shell:

```shell
clink set cmd.auto_answer 1
```

Which outputs:

```
Setting 'cmd.auto_answer' set to 'answer_yes'
```

**👉 Note:** Restart Cmder session to take effect.

**Source:** @[edmundo096](https://github.com/edmundo096)   
**See also:** [#108](https://github.com/cmderdev/cmder/issues/108), [#1666](https://github.com/cmderdev/cmder/issues/1666) and [this](https://superuser.com/a/577210/320611) stackoverflow post.

&nbsp;

### Powershell
**TODO:** _TBA_.

**TODO:** 👉 Tip! For powershell customization, follow [this link](https://gist.github.com/jchandra74/5b0c94385175c7a8d1cb39bc5157365e).  Also, checkout [cmder-powerline-prompt](https://github.com/AmrEldib/cmder-powerline-prompt).

### Bash
**TODO:** _TBA_.

**TODO:** 👉 Tip! [How to add **λ** to the bash shell](https://github.com/KebabLord/cmder-lambda-on-bash) and [cygwin](https://github.com/cmderdev/cmder/issues/1195#issuecomment-266332163)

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