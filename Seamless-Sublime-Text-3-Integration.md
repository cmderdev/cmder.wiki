For all you Windows developers using cmder, here's a method to integrate **Sublime Text 3** to work seamlessly in Cmder.

This is a [neat feature](https://conemu.github.io/en/ChildGui.html) of ConEmu that allows you to integrate any window into Cmder.

&nbsp;

### Pre-requirements

- You have the [latest cmder release](https://github.com/cmderdev/cmder/releases/latest) installed
- The `%CMDER_ROOT%` environment variable is correctly set  ([How to?](./Setting-up-Environment-Variables))
<br />

### Setup

Assuming that we refer to the Cmder installation folder as `[cmder_root]`:

1. Download the latest **portable version** of [Sublime Text 3 (stable)](https://www.sublimetext.com/3) or [Sublime Text 3 (dev)](https://www.sublimetext.com/3dev) .zip file.

2. Create _a new folder_ called "Sublime Text 3" at this path:

    ```[cmder_root]\vendor\Sublime Text 3```

3. Extract the contents of the **Sublime Text 3** .zip file into the newly created folder

4. Add the following line to your aliases in `[cmder_root]\config\user_aliases.cmd`:
    ```
    alias subl="%CMDER_ROOT%\vendor\Sublime Text 3\sublime_text.exe" $*
    ```

    Refer to [Split-pane integration](#Split-pane-integration) section for splitting options.

    **NOTE:** Naturally you can replace `subl` alias with whatever alias you have in mind, as long as it doesn't conflict with an existing command.

5. Restart cmder, and you're done.

&nbsp;

### How to use

Open Cmder and type 'subl' following a file name. For example:
```
C:\Users\Foo
λ subl bar.txt
```

Assuming that you are in the `C:\Users\Foo` directory within the cmder UI, this should open `bar.txt` in Sublime Text 3 and split the view.

#### Useful Tip!
* If you want to edit a `long-boring-file-name.txt` within the current working directory, typing `subl long` and hitting <kbd>TAB</kbd> will autocomplete your partial input to `subl long-boring-file-name.txt`.

#### Demo:
[<img width="50%" src="https://camo.githubusercontent.com/f350e481dabaf027973668b6106b4779a84addff/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303537312f61636638353663632d396439312d313165332d383564612d3661353031386633373461662e706e67" />](https://camo.githubusercontent.com/f350e481dabaf027973668b6106b4779a84addff/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303537312f61636638353663632d396439312d313165332d383564612d3661353031386633373461662e706e67)

<sub>**Tip:** If the `bar.txt` does not exist, sublime will create a new file with the same name in the working directory. Watch the **status-bar** in the bottom.</sub>

You may close sublime using _File_ → Exit from menu (or <kbd>Alt</kbd> + <kbd>F</kbd> + <kbd>X</kbd>) to go back to command-line in Cmder.

&nbsp;

### Split-pane integration

It is also possible to merge the **Sublime Text 3** UI into a Cmder tab, by [splitting the view](https://conemu.github.io/en/SplitScreen.html) into either **horizontal** or **vertical** panes.  

You can change the split behavior using the [-new_console:s](https://conemu.github.io/en/NewConsole.html) switch.

For example, **-new_console:s75V** will split the console _horizontally_ where sublime will take up 75% of the view.

&nbsp;

Edit the **user-aliases.cmd** file to use any of the following switches:

* `subl="%CMDER_ROOT%\vendor\Sublime Text 3\sublime_text.exe" $* -new_console:s`
* `subl="%CMDER_ROOT%\vendor\Sublime Text 3\sublime_text.exe" $* -new_console:s50H`
* `subl="%CMDER_ROOT%\vendor\Sublime Text 3\sublime_text.exe" $* -new_console:s50V`
* `subl="%CMDER_ROOT%\vendor\Sublime Text 3\sublime_text.exe" $* -new_console:s75V`

**✅ By default, `-new_console:s` is equivalent to `-new_console:s50H`.**

Don't forget to Restart Cmder after each change!

&nbsp;

* **Split will be created horizontally**, both splits will take 50%

    ```
    -new_console:s or -new_console:s50H
    ```

    [<img width="50%" src="https://camo.githubusercontent.com/ce5031a3911be2178d68ac8d0a9ba39822f04275/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303336312f32383238376530362d396438662d313165332d383537392d6230393461313962373530662e706e67" />](https://camo.githubusercontent.com/ce5031a3911be2178d68ac8d0a9ba39822f04275/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303336312f32383238376530362d396438662d313165332d383537392d6230393461313962373530662e706e67)

&nbsp;

* **Split will be created vertically**, both splits will take 50%

    ```
    --new_console:s50V
    ```

    [<img width="50%" src="https://camo.githubusercontent.com/3a74e976a6936bc4440d6f09d9828c8d0a6337d2/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303530372f65616461653335632d396439302d313165332d393831642d3339376633353331643736382e706e67" />](https://camo.githubusercontent.com/3a74e976a6936bc4440d6f09d9828c8d0a6337d2/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303530372f65616461653335632d396439302d313165332d393831642d3339376633353331643736382e706e67)

&nbsp;

### Compact Integration

To make your sublime look better in Cmder, you can also remove further elements from Sublime Text 3. 

**You can remove the *menu bar* to make sublime look like an extension of Cmder.**  
To access the menu bar in sublime, you can always press <kbd>Alt</altr>.

[<img width="50%" src="https://camo.githubusercontent.com/593c55b7b29cdf8af0d6e12270b7033a4be536e1/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303330312f34363266643234632d396438652d313165332d383063392d3231616434346530643831362e706e67" />](https://camo.githubusercontent.com/593c55b7b29cdf8af0d6e12270b7033a4be536e1/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303330312f34363266643234632d396438652d313165332d383063392d3231616434346530643831362e706e67)

**For the minimalists, you can even remove the tabs completely.**  
Just be sure to remember all your shortcuts!

| **Horizontal Split** |  **Vertical Split**  |
| -------------------- | -------------------- |
| [<img src="https://camo.githubusercontent.com/184a9787943c488c2b6032024e4e44a4717841f3/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303435372f34363030356165322d396439302d313165332d396564622d3935326666343661376531362e706e67" />](https://camo.githubusercontent.com/184a9787943c488c2b6032024e4e44a4717841f3/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303435372f34363030356165322d396439302d313165332d396564622d3935326666343661376531362e706e67) | [<img src="https://camo.githubusercontent.com/d6df4c00ea91742d41fc635601b9f559283eb185/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303435392f34386366343739322d396439302d313165332d383633352d6635643061356438613061342e706e67" />](https://camo.githubusercontent.com/d6df4c00ea91742d41fc635601b9f559283eb185/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f363537303931362f323235303435392f34386366343739322d396439302d313165332d383633352d6635643061356438613061342e706e67) |

&nbsp;

### Quick Notes

* You can change the tab group settings of Cmder in _Features_ → Settings and check "one tab per group".
* To quickly exit sublime, just press <kbd>Alt</kbd> + <kbd>F</kbd> + <kbd>X</kbd> (_File_ → Exit from the main menu). 
* To close the current tab in sublime, use <kbd>Ctrl</kbd> + <kbd>W</kbd>.
* To make sublime not remember your previously opened files, change these to _Preferences_ → Settings from the main menu.
    - `"hot_exit": false`
    - `"remember_open_files": false`

&nbsp;

---

Guide based on ideas from [@expositor](https://github.com/expositor).