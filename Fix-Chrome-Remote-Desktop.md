

On Ubuntu/Kali, Chrome Remote Desktop does not start a proper desktop environment by default. It boots into a broken Wayland/X11 hybrid or tries to launch GNOME in a restricted session, which fails silently. This is what causes the black screens, disconnection or just crashing.


## **Installer:**

**[install_crd_ubuntu.sh](https://github.com/louismattiolo/Fix-Chrome-Remote-Desktop/blob/main/install_crd_ubuntu.sh)**

**[install_crd_kali.sh](https://github.com/louismattiolo/Fix-Chrome-Remote-Desktop/blob/main/install_crd_kali.sh)**

Pick the installer of your OS and it will download the latest release of chrome remote desktop and set up the correct configurations/dependencies for the environment. You will then need to go to Chrome Remote Desktop and get the ssh command [here](https://remotedesktop.google.com/headless). After that make sure to **LOG OUT **of the computer and then go to chrome remote desktop to launch. 



### Troubleshooting

1. Fix ownership + permissions
```
chmod +x ~/.chrome-remote-desktop-session
sudo chown $USER:$USER ~/.chrome-remote-desktop-session
```
> CRD refuses to run if the session file isn't owned by the user.


2. Enable CRD service

```bash
sudo systemctl restart chrome-remote-desktop@$USER
```






