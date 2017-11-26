# Integrate SSH-Agent or PuTTY Agent
You can use your personal SSH keys in Cmder adding them to **SSH-Agent** or **PuTTY Agent**.

## Configure SSH-Agent
To enable **SSH-Agent** edit `config/user-profile.cmd` adding these lines:

```bash

# Loads SSH-Agent
call "%GIT_INSTALL_ROOT%/cmd/start-ssh-agent.cmd"

# Remove the following remark and add your SSH key path
# ssh-add C:\Users\John\Documents\Keys\this-is-my-key.key
```