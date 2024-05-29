### Setting up environment variables

#### 1. How to properly set-up the `%CMDER_ROOT%` variable?

Many tasks with Cmder will need you to set the correct `%CMDER_ROOT%` environment variable path in your system.

Follow the instructions below to define it:  

1. Press <kbd>⊞ Win</kbd> + <kbd>Pause / Break</kbd> to open the _System Preferences_, then click on _Advanced system settings_.  
    - **Note:** You can also open Advanced system settings by typing `SystemPropertiesAdvanced.exe` or `sysdm.cpl` into the Run Menu (Win+R).
    - **Note:** From Windows 11 and onwards, the keyboard shortcut opens the **System Settings** app instead. From there, expand the _Device specificatins_ and then click on _Advanced system settings_ link.
2. In the _Advanced system settings_ window, click on the _Environment Variables_ button, then:  
   - If you installed Cmder to a directory for all users, look at _System variables_.  (For example, `C:\Program Files`, `C:\utils`, `C:\tools`)
   - If you installed Cmder in portable mode, look at _User variables_.  (For example, `C:\Users\Username\` and any path below it)
3. Set the environment variable called `CMDER_ROOT` to point to the path of your Cmder root installation folder  
   (e.g. `C:\apps\cmder`, `C:\Program Files (x86)\Cmder`, or wherever you've installed Cmder.)  
    - If the variable `CMDER_ROOT` is not defined, click on `New…` and add the variable.
    - If the variable already exists, only check if the value is correct, replace the value if it's not.  
      There is _no need_ to create duplicate variables.

_Note:_  If the Cmder installation path is something like `C:\Program Files`, it should go into the **System variables**.  If it's something like `C:\Users\YourUsername\AppData`, then it should go into the **User variables** section.

<img height="200" src="https://cloud.githubusercontent.com/assets/2626677/11696189/f7fb6c5c-9f17-11e5-95f8-fe46a3639ac0.png"/>

#### 2. Setting up `%ConEmuDir%`

Cmder comes with [ConEmu](https://github.com/Maximus5/ConEmu) as the console emulator.  In case `%ConEmuDir%` is also not defined in your system, you could follow the **steps 1-3** from above, and use the following values when creating your variable:

- Variable Name: `%ConEmuDir%`
- Value: <kbd>[cmder_root]</kbd>\vendor\conemu-maximus5
 e.g.: `C:\apps\cmder\vendor\conemu-maximus5`

#### 3. Adding to `%PATH%`

We recommend adding your Cmder installation directory to the `path` variable.  It has the benefit of [launching Cmder from the explorer, the terminal, and the start menu](How-to-start-Cmder-from-anywhere).

Here's the quick steps to add Cmder to `%PATH%`:

1. Open the system environmental variables (<kbd>Win</kbd> + <kbd>Pause/Break</kbd> → _Advanced system settings_ → _Environment Variables_.)

2. Select `PATH` in either _User variables_ or _System variables_, 
   depending on whether you've put Cmder on a user folder (e.g. `C:\Users\Samuel\Dropbox\apps\Cmder`) or in a system-wide directory (e.g. `C:\apps\Cmder`).

   [<img alt="cmder_path_variable_selection" width="300" src="https://user-images.githubusercontent.com/4673812/52974389-978b0880-33d6-11e9-8862-806c82fc6d26.png" />](https://user-images.githubusercontent.com/4673812/52974389-978b0880-33d6-11e9-8862-806c82fc6d26.png)

3. Click **Edit…** to display the PATH variable.  

   **Depending on your Windows version, you might see different dialogs.**  
   If you see the following window, simply click **New** and type in your Cmder directory, example:

   ```shell
   C:\bin\Cmder
   ```

   ![cmder_path_variable](https://user-images.githubusercontent.com/4673812/52974479-010b1700-33d7-11e9-96d3-b05d0a77a68f.png)

   If you see a single-line field, simply append the Cmder directory, like this:

   ```shell
   ;C:\bin\Cmder
   ```

   So that `C:\test1;C:\test2` now becomes `C:\test1;C:\test2;C:\bin\Cmder`.

4. Hit **OK** to save the results.

5. You might need to Sign off and login again in order to make Windows take the new `PATH` into effect.  

For more information, please also read [this guide](https://www.henriksommerfeld.se/making-cmder-findable-by-windows-search/).

#### 4. Making sure that it works

1. Open a new `Cmd` terminal.

2. Type the following:

   ```batch
   where cmder.exe
   ```

   **Tip:** You can also query any other executable name, such as `flute.exe`, `bash.exe`, etc. to find their paths.

3. Check the results:

- If the executable is present in any of the `%PATH%` environment variable paths, you'll get the full path to the executable (multiple if found in more than one paths).

  <img width="454" alt="cmder-path" src="https://user-images.githubusercontent.com/4673812/56578729-95664580-65e3-11e9-8d07-ace587a73145.png">

- Otherwise, you'll get the following error message:
  ```
  INFO: Could not find files for the given pattern(s).
  ```

&nbsp;

### Description


#### What is this referring to?
Cmder can be used in a variety of different settings, and supports many external options and configurations to fit with your needs.

When integrating, modding and/or using Cmder, you may often find the need of referring to the absolute path in which the Cmder is installed, e.g.: `C:\apps\cmder` or `C:\Program Files\Cmder`.  We usually refer to this directory as <kbd>[cmder_root]</kbd> as in our documents and the Wiki.

<img src="https://user-images.githubusercontent.com/4673812/43689296-9a68229a-990d-11e8-9ded-515073639f22.png" height=300 />

When you set the system `%CMDER_ROOT%` environment variable, you assign a fixed path to configuration files and avoid correcting the path each time you change the directory -- and if it changes, you only have to modify the variable once, instead of going through different configuration files and changing the values there.

#### Comparison of both methods

Here's a list of comparisons between the two methods:

- You can skip setting up the `%CMDER_ROOT%` variable, as long as:
    - the path isn't going to change (e.g. you won't move the directory)
    - you refer to the path by other files only once (or a few times at most)
    - or maybe you are just testing things out before setting it up properly to use alongside your configuration files.

- The only situation in which we advise against setting the environment variable is when you use Cmder on a temporary computer (e.g. launching Cmder from a USB stick on university lab computers).

It is, however, **strongly recommended** to set a properly defined **environment variable** to point to the installation directory of Cmder.

**Note:** As a rule of thumb, if you enable [Context-menu integration](./Context-menu-integration), you should also make sure that the `%CMDER_ROOT%` environment variable is also defined.

#### Examples

You can use `%CMDER_ROOT%` in place of the <kbd>[cmder_root]</kbd> placeholder wherever you see it in the documents and the Wiki.  Example:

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