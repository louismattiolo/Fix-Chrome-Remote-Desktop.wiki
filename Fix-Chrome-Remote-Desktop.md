# WORKING SOLUTION

On Ubuntu/Kali, Chrome Remote Desktop does not start a proper desktop environment by default. It boots into a broken Wayland/X11 hybrid or tries to launch GNOME in a restricted session, which fails silently. This is what causes the black screens, disconnection or just crashing.


## **Installer:**
Run as sudo 

**[install_crd_ubuntu.sh](https://github.com/louismattiolo/Fix-Chrome-Remote-Desktop/blob/main/install_crd_ubuntu.sh)**

**[install_crd_kali.sh](https://github.com/louismattiolo/Fix-Chrome-Remote-Desktop/blob/main/install_crd_kali.sh)**


I created a installer script you can run on your VM to easily fix this issue. It might not work if you have tried setting up Chrome Remote Desktop before in which case jump to here before proceeding **[Purge/Reinstall](https://github.com/louismattiolo/Fix-Chrome-Remote-Desktop/wiki/Fix-Chrome-Remote-Desktop#41-purge--reinstall-crd-cleanly-only-if-broken)** After you purge then use the installer to reinstall. 

MAKE SURE TO REMOVE EXISTING CONNECTION ON CHROME REMOTE DESKTOP FIRST 

MAKE SURE YOU ARE LOGGED OUT OF PROXMOX VM BEFORE LOGGING INTO CHROME REMOTE DESKTOP WILL NOT WORK IF YOU DON'T


***

## MANUAL FIX

### 1. Install XFCE
```
sudo apt install xfce4 -y
```
### 2. Create a proper CRD session file

``nano ~/.chrome-remote-desktop-session``

Essential Ubuntu version
```bash
#!/bin/bash
unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR
export CHROME_REMOTE_DESKTOP_DEFAULT_DESKTOP_SIZES=1920x1080
exec /usr/bin/startxfce4
```

Essential Kali version
```bash
#!/bin/bash
unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR
exec /usr/bin/xfce4-session
```
> This forces CRD to use XFCE, which is lightweight and compatible with CRD's virtual X server.
<br>

### 3. Fix ownership + permissions
```
chmod +x ~/.chrome-remote-desktop-session
sudo chown $USER:$USER ~/.chrome-remote-desktop-session
```
> CRD refuses to run if the session file isn't owned by the user.


### 4. Enable CRD service

```bash
sudo systemctl restart chrome-remote-desktop@$USER
```

### _**4.1 Purge + reinstall CRD cleanly (ONLY IF BROKEN)**_
<details>
<summary>Click to expand</summary>

```bash
sudo systemctl stop chrome-remote-desktop@champuser.service
sudo apt purge chrome-remote-desktop
rm -rf ~/.config/chrome-remote-desktop
sudo reboot
```

Then reinstall (IF USING INSTALLER THEN DO NOT REINSTALL: 
```bash
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install ./chrome-remote-desktop_current_amd64.deb -y
```
> common fix because CRD often breaks after GNOME/Wayland upgrades.

</details>

### 5. Re-Register CRD host (if needed)

```bash
DISPLAY= /opt/google/chrome-remote-desktop/start-host --code="CODE_FROM_GOOGLE" --redirect-url="https://remotedesktop.google.com/_/oauthredirect" --name=$(hostname)
```



