First,install `tinycloud` package from pipy
```bash
pip3 install  tinycloud
```
Then, setup config files
```bash
python3 -m tinycloud.setup 
```
If you want to install config files any directiony different to `~/.config/tinycloud`  you should use param `-c` for example `python3 -m tinycloud.setup  -c /etc/tinycloud`

If you are running  on linux with systemd, you may want to install systemd unit files, use `--systemd` to do it, for example `python3 -m tinycloud.setup  -systemd`

Now, you can use command  `tinycloud` or `python3 -m tinycloud` to start it, and you can login in with your system username and password.

For further configuration, look (TODO) page