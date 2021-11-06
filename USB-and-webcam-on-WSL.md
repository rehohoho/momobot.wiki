## Display through WSL
Enable GUI forwarding through WSL

### Setup
1. Download VcXsrv: https://sourceforge.net/projects/vcxsrv/
2. Launch VcXsrv. At additional settings:
  a. Uncheck native opengl
  b. Check disable access control
3. Save as configuration to use as launch shortcut.

### Usage
1. Double click the saved configuration.
2. At WSL terminal `export DISPLAY=<host-ip>`, host ip being ipv4 from `ipconfig` in terminal.

## Allow USB access on WSL
Follow guide on https://devblogs.microsoft.com/commandline/connecting-usb-devices-to-wsl/. \
Note that more functionality is required for v4l2 to work on WSL. See below.

### Setup
0. Have a WSL2 distro on your Windows computer.
1. At WSL2, `apt install linux-tools-5.4.0-77-generic hwdata`
2. At WSL2, `visudo`.
  a. Add `/usr/lib/linux-tools/5.4.0-77-generic:` to start of `secure_path`, line should look like `Defaults secure_path="/usr/lib/linux-tools/5.4.0-77-generic:/usr/local/sbin:...`

### Usage
1. Open command prompt on Administrator mode. Run the following commands.
```
usbipd wsl list # shows existing devices on Windows
usbipd wsl attach -b <busid> # attach device to WSL, set flag -d to specify distro
usbipd wsl detach -b <busid> # detach device from WSL
```

## Allow webcam (V4L2) on WSL
The WSL kernel must be rebuilt with v4l2 components functionality in built. Follow https://zenn.dev/pinto0309/articles/0723ae46501beb.

### Potential shortcut
1. On windows `wsl --update`.
2. Download precompiled image file for 5.10.16.3 with V4L2 functionality at https://drive.google.com/file/d/1GW6XgeaE00tw4Bzo48xFT01gBFgL1O9W/view?usp=sharing. Place it at `C:\Users\<username>\`.
3. Update `C:\Users\<username>\.wslconfig` as follows.
```
[wsl2]
kernel=C:\\Users\\<username>\\vmlinux
```
If the above don't work, follow the guide link until image is copied to Windows machine.