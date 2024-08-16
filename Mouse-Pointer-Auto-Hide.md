

```console
sudo apt update
sudo apt install unclutter -y
unclutter -idle 0
sudo nano /etc/xdg/lxsession/LXDE/autostart
```
then add this at the end of the file..
```console
@unclutter -idle 0.1 -root
```