# How to stay anonymous when using mec

## mec's proxy support

mec uses [proxychains4](https://github.com/rofl0r/proxychains-ng) to proxy your exploits, however it's not guaranteed to work as explained by proxychains's author:

> The way it works is basically a HACK; so it is possible that it doesn't
  work with your program, especially when it's a script, or starts
  numerous processes like background daemons or uses dlopen() to load
  "modules" (bug in glibc dynlinker).
  It should work with simple compiled (C/C++) dynamically linked programs
  though.

For my experience, usually python interpreter is a dynamically linked c program, therefore your exploits written in python will most likely to work with proxychains.

**Go** programs does NOT work.

## Understand how your exploits work

As explained in [proxychains's doc](https://github.com/rofl0r/proxychains-ng):

> ProxyChains is a UNIX program, that hooks network-related libc functions
  in DYNAMICALLY LINKED programs via a preloaded DLL (dlsym(), LD_PRELOAD)
  and redirects the connections through SOCKS4a/5 or HTTP proxies.
  It supports **TCP only** (no UDP/ICMP etc).

Check if your exploits uses protocols other than **TCP**

## More robust solution

[kalitorify](https://github.com/brainfucksec/kalitorify) can enable transparent Tor proxy for your machine, using iptables.

If your targets block Tor traffic, you can use mec's built-in proxy on top of kalitorify.

Also note that if you are not sure what your exploit does, you better run it on an anonymous VPS (and connect to it anonymously), as it might reveal your identity by leaking traffic or even hacking you.

# Use built-in proxy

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