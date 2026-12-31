# WebOS File Manager

Get proper File Manager, Terminal, Media Player, Image Viewer, Text Editor, HTML Viewer, and HTTP Server on rooted webOS TVs.

## Screenshots

![Root filesystem browser](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS-File-Manager/main/screenshots/1.png)
![Terminal shell on webOS TV](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS-File-Manager/main/screenshots/2.png)
![File Manager sidebar and toolbar](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS-File-Manager/main/screenshots/3.png)
![HTML Viewer rendering a page](https://raw.githubusercontent.com/abhilashabhinavk43-netizen/WebOS-File-Manager/main/screenshots/4.png)

## Functions

- Sidebar navigation with File Manager, Terminal, HTML Viewer, Media Player, Image Viewer, Text Editor, and HTTP Server.
- Tap `.ipk` files to install packages through a Cydia/Zebra-style installer interface.

## Read Me First: Fixing "App Is Not Loading" Error

If the app does not load properly:

1. Open **Homebrew Channel → Settings** and select **System reboot** to restart the TV.
2. After the TV reboots, reopen **Homebrew Channel** and wait until it finishes loading.
3. Go to **Settings**, turn off **failsafe mode** (otherwise you will not get full access and can only write to `/tmp` in RAM), and make sure **Telnet** is turned on if needed.
4. Open **WebOS File Manager**, wait until it moves past the splash logo to the next screen, press the home button then **Back** key on your remote, and fully close the app by clicking the dustbin (trash) icon.
5. Reopen **WebOS File Manager** and wait for it to load. This clears temporary caches/files so the app opens normally.

## Warning

- This app only works on fully rooted webOS devices.
- Make sure you do not have the Developer Mode app installed.
- Never overwrite system partitions or delete core system folders such as `bin` — doing so can brick your TV. Provided as-is with no responsibility for damages.
