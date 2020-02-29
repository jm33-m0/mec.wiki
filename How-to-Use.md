# The console

mec console uses [python-prompt-toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit) for auto-complete and command history features.

Auto-complete automatically pops up as you type, you can press `TAB` to trigger it as well.

Besides using arrow keys, you can use mouse to move cursor.

# Help

```
mec > help                                         


Command                    Description
-------                    -----------


clear (c)                  Clear screen
reset (x)                  Terminal reset
init (i)                   Return to mec root directory
help (?)                   Display this help info
quit (^C)                  Quit
attack (e)                 Start a mass-exploit job
masscan                    Run masscan to collect target hosts, requires root
info                       Current mec settings, and proxy status
target                     Change target list
init                       Return to mec root directory
baidu                      Search via m.baidu.com
proxy                      Start ss-proxy using ./data/ss.json config
google                     Fetch URLs from Google using custom dork
zoomeye                    Crawler for ZoomEye
censys                     Crawler for Censys.io
exploits                   List all usable exploits
help                       Display this help info
(others)                   Treated as shell commands
```

# Mass Exploit

## Follow the guide

```
mec > attack                                       
[?] Do you wish to use proxychains? [y/n] n        

[?] Do you wish to use            

    [1] built-in exploits            
    [2] or launch your own manually?            

[=] Your choice: 1                                 

[?] Choose a module from: 

ssh_bruteforcer
weblogic_cve201710271
webmin_cve_2019_15107
witbe
[?] Choose your exploit module: ssh_bruteforcer    

[*] Welcome to SSH bruteforcer
[*] Password list file to use (put them under ./data): /home/jm33/.mec/data/passwords_top20.txt 
...
```

## Use shadowsocks proxy

mec has a built-in `ss-proxy` that's compiled as a static-linking binary, see [https://github.com/shadowsocks/go-shadowsocks2](https://github.com/shadowsocks/go-shadowsocks2) for details

To use `ss-proxy`, you need to find some shadowsocks server from the internet, or deploy your own.

Edit `ss.json`:

```json
{
    "server": "<server's ip address>",
    "server_port": "<int: server port>",
    "local_address": "127.0.0.1",
    "local_port": "<int: port of local socks5 proxy>",
    "password": "password",
    "timeout": 300,
    "method": "<cipher>",
    "fast_open": false,
    "workers": 1
}
```

Now just type `proxy` command to start it:

```
mec > proxy                                        

mec > info                                         

session
-------

[*] Current directory: /home/jm33/.mec
[*] Root directory: /home/jm33/.mec
[*] Log file: /home/jm33/.mec/output/2020_02_29_16_26_38.log
[*] Target: /home/jm33/.mec/data/ip_list.txt

proxy
-----

[*] Shadowsocks config: ss://aes-256-cfb:password@1.2.3.4:8080
[*] Shadowsocks local port: 1099
[*] Shadowsocks connectivity: DISCONNECTED
```

`info` command tests your shadowsocks connectivity, if okay, you will see `[*] Shadowsocks connectivity: OK`