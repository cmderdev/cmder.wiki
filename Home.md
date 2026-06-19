### What is Cmder?
<img src="https://raw.githubusercontent.com/cmderdev/cmder/master/icons/icon_48.png" width=16 height=16 valign=middle />
Cmder — pronounced “Commander” — is a pre-configured software package that provides you with an awesome terminal emulator, and the best shell you'll ever have on Windows.

#### With the help of the best
Cmder builds on the powerful [ConEmu](https://conemu.github.io/) terminal emulator by the excellent work of [@Maximus5](https://github.com/Maximus5) to provide the best terminal experience on Windows, it uses the amazing [Clink](https://chrisant996.github.io/clink/) to provide a _bash-like_ prompt using GNU's [readline](https://en.wikipedia.org/wiki/GNU_Readline), and adds a bit of _batch sugar_ (mostly developed by our outstanding developers, e.g. [@daxgames](https://github.com/daxgames)) to add things like _alias_ support, and also comes with Git on the full edition.

Cmder was originally created by [**Samuel Vasko**](https://github.com/samvasko).

Currently, [@Stanzilla](https://github.com/Stanzilla) and [@MartiUK](https://github.com/MartiUK) are maintaining Cmder.  You can also help by _sharing your contribution to the source code_, _reporting bugs_ and _help write this wiki_.

In this Wiki, you'll find resources to better use Cmder, and configure it to your needs.

⚡ **Did you know that...**  
- You can change the color and symbol in your prompt? [Click here!](Customization#prompt)
- You can launch Cmder's shell from any terminal? [Click here!](Cmder's-shell-in-other-terminals)
- Cmder can run in VS Code and Windows Terminal? [Click here!](#cmder-integration)

### Cmder on other media
- You may check out our [official Cmder subreddit](http://www.reddit.com/r/cmder) on Reddit.
- Cmder is also featured on a [rant](https://devrant.com/rants/256823/) on devRant!
- […add more?](./Home/_edit)

### Cmder package manager status
The official way to install Cmder is still the [latest GitHub release](https://github.com/cmderdev/cmder/releases/). Package-manager support is being coordinated in [cmderdev/cmder#3094](https://github.com/cmderdev/cmder/issues/3094) and documented on [Package Manager Status](Package-Manager-Status).

- WinGet: Cmder is not available in the default WinGet source yet.
- Chocolatey: community packages exist for [`Cmder`](https://community.chocolatey.org/packages/Cmder) and [`cmdermini`](https://community.chocolatey.org/packages/cmdermini), but they are not currently owned by `cmderdev`.
- Scoop: community manifests exist in `ScoopInstaller/Main`:
   ```shell
   scoop install cmder
   scoop install cmder-full
   ```

### Cmder unofficial improvements

- There is now an **Windows Installer for Cmder** created by @[mikecentola](https://github.com/mikecentola) here:  
   ```
   https://github.com/mikecentola/cmder_inst
   ```
   (We haven't tested it out yet, but it seems to be promising!)

- Another alternative installed is based on Quail:
  [Learn more!](https://github.com/cmderdev/cmder/issues/1818)

- Moreover, you can check our great **unofficial** forks such as Shark ([kenjio/shark](https://github.com/kenijo/shark)) which is a bit _outdated_ but adds more functionality such as an _Installer_ and [Cygwin](https://cygwin.com/)/[Babun](https://babun.github.io/) support right out the box.

- Cmder is [being used](https://github.com/leokhoa/laragon/tree/master/bin/cmder) as the integrated Terminal in [**Laragon**](https://laragon.org/), a portable web development platform with support for PHP, Node.js, and many more!

- **Powerline prompt** for Cmder is available here: https://github.com/AmrEldib/cmder-powerline-prompt  
  Here's a demo of the cool shell prompt: [📷 Screenshot](https://raw.githubusercontent.com/AmrEldib/cmder-powerline-prompt/master/screenshot.png)

- **🦉 Owl Cmder Tools** here: https://github.com/tadashi-aikawa/owl-cmder-tools

### Cmder installation
The official way to install Cmder as [explained in the README](https://github.com/cmderdev/cmder/blob/master/README.md#installation) is:

1. Download the [latest release](https://github.com/cmderdev/cmder/releases/)
2. Extract the archive to your desired folder, e.g.:

   ```
   C:\apps\Cmder
   ```
  
   ⚠ CAUTION:  
   <sup>This path should not be `C:\Program Files` or anywhere else that would require Administrator access for modifying configuration files.  
   Furthermore, please do **not** place Cmder in a folder that will contain spaces in the path,
   e.g. NOT in `C:\Users\etc\Google Drive`.</sup>
3. Set up the `%CMDER_ROOT%` environment variable using the instructions here: [Setting up Environment Variables](Setting-up-Environment-Variables)
4. Run `Cmder.exe`

### Cmder integration
While Cmder comes with _ConEmu_ as the default console emulator, it can in fact work with many of the other terminals, such as Windows Terminal, VS Code, ⚡ Hyper, and even ConsoleZ.  

Currently @[DRSDavidSoft](https://github.com/DRSDavidSoft) maintains Cmder integration with external software (you may open a new issue if you have any questions).

#### Integration with Bash
Cmder can also work best with `bash` on Windows. Bash is the default shell found on *NIX systems such as **Linux** and formerly on **macOS**.
- Cygwin – [Guide](Integrating-Cygwin), [Info](https://cygwin.com/)
- Babun – [Guide](Integrating-Babun), [Info](https://github.com/babun/babun)

#### Integrate Cmder with other terminal/IDEs
For the best experience, we suggest that you integrate your _favorite IDEs_ with Cmder -- it makes your editor terminal work as productive as Cmder shell itself.
- Cmd – [Manual](Cmder's-shell-in-other-terminals), [AutoRun](Cmder's-shell-in-other-terminals#add-to-autorun)
- Hyper – [Guide](Seamless-Hyper-integration), [Info](https://github.com/zeit/hyper)
- Tabby (formerly Terminus) – [Guide](Seamless-Terminus-Integration), [Info](https://github.com/Eugeny/terminus)
- FluentTerminal – [Guide](Seamless-FluentTerminal-Integration), [Info](https://github.com/felixse/FluentTerminal)
- Windows Terminal – [Guide](Seamless-Windows-Terminal-Integration), [Info](https://github.com/microsoft/terminal)
- Sublime Text – [Guide](Seamless-Sublime-Text-3-Integration), [Info](https://www.sublimetext.com/)
- VS Code – [Guide](Seamless-VS-Code-Integration), [Info](https://github.com/Microsoft/vscode)
- IntelliJ-based IDEs – [Guide](Seamless-IntelliJ-based-Integration), e.g. [Android Studio](https://developer.android.com/studio/) and [PHPStorm](https://www.jetbrains.com/phpstorm/)

**💡 Tip!** Take a look at [**Cmder + Windows Terminal discussion**](https://github.com/orgs/cmderdev/discussions/2864), it's the best alternative to Cmder with ConEmu.

### Wiki contribution
We're looking for active volunteers to maintain the Wiki.  If you'd like to help, please refer to the Wiki contribution guidelines.
