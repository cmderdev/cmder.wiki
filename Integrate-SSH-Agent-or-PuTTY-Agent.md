### Integrate SSH-Agent or PuTTY Agent
You can use your personal SSH keys in Cmder adding them to **SSH-Agent** or **PuTTY Agent**. You might also be interested in [integrating CygWin in Cmder](https://github.com/cmderdev/cmder/wiki/%5BWindows%5D-Integrating-Cygwin) rather than apply this configuration.

#### Configure SSH-Agent
To enable **SSH-Agent** edit `config/user-profile.cmd` adding these lines:

```bash

# Loads SSH-Agent
call "%GIT_INSTALL_ROOT%/cmd/start-ssh-agent.cmd"

# Remove the following remark and add your SSH key path
# ssh-add C:\Users\John\Documents\Keys\this-is-my-key.key
```

#### Configure PuTTY Agent
Please note that this configuration takes for granted that PuTTY Agent is executed prior opening Cmder (e.g. at Session Logon) and that it already has the desired keys loaded. To enable **PuTTY Agent** edit `config/user-profile.cmd` adding these lines:

```bash
:: Setting up SSH to PuTTY Pageant
set SSH_AUTH_SOCK=%USERPROFILE%\ssh-pageant.socket
ssh-pageant -r -a %SSH_AUTH_SOCK% > NUL
```