#### Terminus with Cmder
Running Cmder in [Terminus](https://github.com/Eugeny/terminus) (now called **Tabby**) is super simple.

1. Press <kbd>Win + Pause/Break</kbd> to open the _System Preferences_, then click on _Advanced system settings_ → _Environment Variables_.
2. In _System variables_, click on `New...` to add a new variable as follows. (If you've installed Cmder in your user profile, use `User variables` instead.)
3. Set the environment variable called `CMDER_ROOT` to your root Cmder installation folder (e.g. `C:\Program Files (x86)\Cmder`, or wherever you've installed Cmder.)

<img src="https://cloud.githubusercontent.com/assets/2626677/11696189/f7fb6c5c-9f17-11e5-95f8-fe46a3639ac0.png"/>

That's it! Terminus/Tabby will automatically find Cmder and show it in the shell settings. 
Click _Settings_ → Terminal and Choose **Cmder** from the Shell section.

<img src="https://user-images.githubusercontent.com/4673812/40274013-b3c5929a-5be1-11e8-8d83-3926b9d45ae8.png" />

For more information/issues, post a comment [here](https://github.com/Eugeny/terminus/issues/347)
(Credits thanks to @Eugeny)