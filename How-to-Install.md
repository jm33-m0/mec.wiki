# Dependencies

- A Debian-based distro (make sure you are using the **latest** version) is preferred
- Python **3.6+**, if your distro's default python3 version is under 3.6, you probably need to upgrade it or switch to another distro
- proxychains4: `sudo apt install proxychains4`
- Java is required when using Java deserialization exploits

# Run installer

```bash
git clone --depth=1 https://github.com/jm33-m0/massExpConsole.git && \
cd massExpConsole && \
python3 ./install.py
```

Type `mec` to start, all your data is saved under `~/.mec`

# Zoomeye

- Register your account at [https://www.zoomeye.org/](https://www.zoomeye.org/)
- Read its doc [https://www.zoomeye.org/doc](https://www.zoomeye.org/doc)
- `vim ~/.mec/conf/zoomeye.conf` to edit user credentials