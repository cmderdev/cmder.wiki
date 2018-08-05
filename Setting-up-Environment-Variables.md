### Setting up environment variables

#### What is this referring to?
Cmder can be used in a variety of different settings, and supports many external options and configurations to fit with your needs.

When integrating, modding and/or using Cmder, you may often find the need of referring to the absolute path in which the Cmder is installed, e.g.: `C:\apps\cmder` or `C:\Program Files\Cmder`.  We usually refer to this directory as <kbd>[cmder_root]</kbd> as in our documents and the Wiki.

<img src="https://user-images.githubusercontent.com/4673812/43689296-9a68229a-990d-11e8-9ded-515073639f22.png" height=300 />

You should know that using this method is fine as long as the path isn't going to change, and you refer to it by other files only once (or a few times at most); and/or you are just testing things out before setting it up properly to use alongside your configuration files.

#### How to properly set-up the `%CMDER_ROOT%` variable?

For installations of Cmder, it _is_ strongly recommended to define _a fixed_ system variable path to use in your configuration files.

Here's how to do it:
1. Press <kbd>Win + Pause/Break</kbd> to open the _System Preferences_, then click on _Advanced system settings_ → _Environment Variables_.
2. In _System variables_, look for a variable named `CMDER_ROOT`. If it's not already defined, click on `New...` to add a new variable as follows. (If you've installed portable Cmder in your user profile, set it under `User variables` instead.)
3. Set the environment variable called `CMDER_ROOT` to your root Cmder installation folder (e.g. `C:\Program Files (x86)\Cmder`, or wherever you've installed Cmder.)

<img height="200" src="https://cloud.githubusercontent.com/assets/2626677/11696189/f7fb6c5c-9f17-11e5-95f8-fe46a3639ac0.png"/>

With this method, you avoid correcting the path each time you use it, and if it changes, you only have to change it once.

#### Examples

Please use `%CMDER_ROOT%` wherever you see the <kbd>[cmder_root]</kbd> placeholder in the documents and the Wiki.  Example:

```json
  "terminal.integrated.shell.windows": "cmd.exe",

  "terminal.integrated.shellArgs.windows": [
      "/k", "[cmder_root]\\vendor\\init.bat"
  ],
```

becomes:

```json
  "terminal.integrated.shell.windows": "cmd.exe",

  "terminal.integrated.shellArgs.windows": [
      "/k", "%CMDER_ROOT%\\vendor\\init.bat"
  ],
```

<hr>

### Some additional steps

#### Setting up `%ConEmuDir%`

Cmder by default uses [ConEmu](https://github.com/Maximus5/ConEmu) as the console emulator.  In case `%ConEmuDir%` is also not defined in your system, you could follow the sames steps 1-3 from above, but instead use the following values when creating your variable:

- Variable Name: `%ConEmuDir%`
- Value: <kbd>[cmder_root]</kbd>\vendor\conemu-maximus5
 e.g.: `C:\apps\cmder\vendor\conemu-maximus5`

If the variable already exists, only check if the value is correct.  There is no need to create duplicate variables.