### Integrate your local Babun installation with 3 steps:

1. Add new task in CMDER settings
2. Rename task by {B1. abun}
3. add this command in Task Parameters:
    - `/icon "%userprofile%\.babun\cygwin\bin\mintty.exe" /dir "%userprofile%"`
4. add this command in Commands:
    - `%userprofile%\.babun\cygwin\bin\mintty.exe /bin/env CHERE_INVOKING=1 /bin/zsh.exe`

You're now ready to use Babun in CMDER ! :)

Courtesy of @TiTnOuK