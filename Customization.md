This page is mostly TODO.  
<sup>Want to help? Contribute to this wiki!</sup>

> ✅ Make sure you update to the latest version of Cmder from [here](https://cmder.net/) before customizing your shell

## Shell
Cmder's default shell is powered by [`clink`](https://github.com/mridgers/clink).

_NOTE:_ For powershell customization, follow [this link](https://gist.github.com/jchandra74/5b0c94385175c7a8d1cb39bc5157365e).  Also, checkout [cmder-powerline-prompt](https://github.com/AmrEldib/cmder-powerline-prompt).

_NOTE:_ [How to add **λ** to the bash shell](https://github.com/KebabLord/cmder-lambda-on-bash) and [cygwin](https://github.com/cmderdev/cmder/issues/1195#issuecomment-266332163)

_NOTE:_ [How to use **~** (tilde) for home directory](https://github.com/benavern/cmder_custom)

### Prompt
Open the following file in your favorite IDE:
```
[cmder_root]\vendor\clink.lua
```

For example, if you have [`nano`](https://gitforwindows.org/) installed on your machine, type this:  
```bash
λ nano %CMDER_ROOT%/vendor/clink.lua
```

_NOTE:_ To avoid the `clink.lua` getting overwritten on update, create a new file at `%cmder_root%\config\my_prompt.lua` with your changes -- [read more](https://github.com/cmderdev/cmder/issues/338#issuecomment-451781801).

Find the following lines:
```lua
    local cmder_prompt = "\x1b[1;32;40m{cwd} {git}{hg}{svn} \n\x1b[2;37;40m{lamb} \x1b[0m"
    local lambda = "λ"
```

#### Prompt Color
The color is controlled by [escape sequences](https://stackoverflow.com/a/33206814/1454514), which is written as `ESC [` in the documentation or `\x1b[` in our `clink.lua` file.  
For example, `\x1b[1;32;40m` will display the path (`{cwd}`) in green.

If you change **`32`** to **`36`**, you'll get cyan path:  
<img width="130" alt="cmder-cyan" src="https://user-images.githubusercontent.com/4673812/54070755-5cfbe980-4279-11e9-865d-cd5d2e41bfc1.png">

If you change **`32`** to **`33`**, you'll get yellow path:  
<img width="130" alt="cmder-yellow" src="https://user-images.githubusercontent.com/4673812/54070752-579e9f00-4279-11e9-920e-45d96ab1993b.png">

Read [this page](https://stackoverflow.com/a/33206814/1454514) for a complete list of colors.

For further customization, have a look at [this](https://github.com/cmderdev/cmder/issues/1425#issue-239716316).

#### Prompt Symbol
You can change Cmder's lambda `λ` to _any_ custom UTF-8 character by modifying the `lambda` variable.

You can choose a character from the following resources:
- https://www.w3schools.com/charsets/ref_utf_symbols.asp
- https://www.utf8icons.com/

```lua
    local lambda = "★"
```

#### Preview
<img width="367" alt="cmder_shell_symbol" src="https://user-images.githubusercontent.com/4673812/54070943-b8c77200-427b-11e9-86a7-45fbdbf9c25e.png">

👉 Make sure both your terminal emulator (e.g. ConEmu) and your font (e.g. Consolas) can support and display your character.  
I recommend using [Hyper](Seamless-Hyper-integration) or [FluentTerminal](Seamless-FluentTerminal-Integration) as your terminal emulator and either [Hasklig](https://github.com/i-tu/Hasklig) or [Source Code Pro](https://github.com/adobe-fonts/source-code-pro) as your font.

#### Same-line current working directory
In your `cmder_prompt` variable, remove **`\n`** that comes between `{cwd}` and `{lamb}` (Hit <kbd>Ctrl</kbd> + <kbd>F</kbd> → `\n` to find it, then remove it.)

**Example:**
```lua
    local cmder_prompt = "\x1b[1;32;40m{cwd} {git}{hg}{svn} \x1b[2;37;40m{lamb} \x1b[0m"
    local lambda = "λ"
```

### Clink auto answer
You can configure Cmder to automatically answer `Cmd.exe` messages.

The settings file for the shell is located in here:  
```
\cmder\config\settings
```

#### `Terminate batch job (Y/N)?`

You need to find the following subsection:  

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

Enter the following into your Cmder shell:

```shell
clink set terminate_autoanswer 1
```

Which outputs:

```
Settings 'terminate_autoanswer' set to '1'
```

**Note:** Restart Cmder session to take effect.

> Thank you @[edmundo096](https://github.com/edmundo096) for mentioning it!  
> Also see [#108](https://github.com/cmderdev/cmder/issues/108), [#1666](https://github.com/cmderdev/cmder/issues/1666) and [this](https://superuser.com/a/577210/320611) stackoverflow post.

---

## Window

### Icons
Rainbow colored Cmder icons are available in:  
```
\cmder\icons\cmder_*.ico
```

You can choose one for the Cmder shortcut.

### Terminal Emulators
You can replace ConEmu with [Hyper](Seamless-Hyper-integration) or [FluentTerminal](Seamless-FluentTerminal-Integration).

#### Demo of the Acrylic Terminal Effect
This effect is achieved using [FluentTerminal](Seamless-FluentTerminal-Integration) integration:

[![Cmder on FluentTerminal UWP, a transparent terminal for Windows with acrylic effect](https://user-images.githubusercontent.com/4673812/51953290-1385d680-2451-11e9-9b06-46978cf738da.jpg)](https://user-images.githubusercontent.com/4673812/51953308-213b5c00-2451-11e9-9820-30760d786b2f.png)

#### Color schemes

- **🐼 Panda Syntax Theme for Cmder** – [💾 Download](https://github.com/HamidFaraji/panda-theme-cmder)  
  <img src="https://raw.githubusercontent.com/siamak/Panda-Theme-Cmder/master/screenshot.jpg" />

- **More color schemes** – [💾 Download](https://github.com/hasansujon786/Cmder-Color-Themes)  
  <img src="https://raw.githubusercontent.com/hasansujon786/Cmder-Color-Themes/master/screenshots/oceans16-dark.png" />

- **Dracula for cmder** – [💾 Download](https://github.com/oguhpereira/Dracula-cmder)  
  <img src="https://raw.githubusercontent.com/oguhpereira/Dracula-cmder/master/cmdericon.PNG" />

- [**➕ Add another color scheme...**](Customization/_edit)