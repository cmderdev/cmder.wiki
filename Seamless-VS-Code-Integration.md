#### VS Code Terminal
To run Cmder as the VS Code terminal, you may follow these steps:

1. In the **Visual Studio Code** environment, press <kbd>Ctrl + ,</kbd> (Control-Comma) to open the _Preferences_ → _User Settings_.
2. Append or modify the following variables into your configuration file:

```
  "terminal.integrated.shell.windows": "cmd.exe",

  "terminal.integrated.shellArgs.windows": [
      "/k", "[cmder_root]\\vendor\\init.bat"
  ],
```

(Substitute `[cmder_root]` with your Cmder installation directory.)

3. Press <kbd>Ctrl + `</kbd> (Control-Tilde) to open VS Code's terminal.
   You may now use Cmder with VS Code.

For more information/issues, read our [guide](https://github.com/cmderdev/cmder/issues/1704). Here's a [demo](https://imgur.com/RKN3Avl).