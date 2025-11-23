## Custom Bazzite

- **Custom wallpaper**
- **Turn off Bluetooth devices when shutting down** (including gamepads)
- **Switch FN key behavior on K400 Plus**

---

### Copy files to their folders

Copy the files from this repository to their corresponding system directories (e.g., `/usr/local/bin` to `/usr/local/bin`, `/etc/systemd/system` to `/etc/systemd/system`, `/home/Pictures/Wallpapers` to `~/Pictures/Wallpapers`, etc.).

### Give permission to scripts

```bash
sudo chown root:root /usr/local/bin/k400-plus-fn
sudo chmod +x /usr/local/bin/k400-plus-fn

sudo chown root:root /usr/local/bin/turn-off-bluetooth-devices
sudo chmod +x /usr/local/bin/turn-off-bluetooth-devices
```

### Enable and start the services

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now k400-plus-fn.service
sudo systemctl enable --now k400-plus-fn.timer
sudo systemctl enable --now turn-off-bluetooth-devices.service
```
