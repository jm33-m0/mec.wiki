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

# Using proxy_pool

## Introduction

[proxy_pool](https://github.com/jhao104/proxy_pool) provides a pool server that automatically fetches and tests free proxies from several online sources. We can simply send a HTTP request to it and get a random proxy to use:

```
$ curl -L http://proxy_pool:5010/get
{"proxy": "1.2.3.4:80", "fail_count": 0, "region": "", "type": "", "source": "freeProxy09", "check_count": 1503, "last_status": 1, "last_time": "2020-04-24 14:29:09"}
```

## Deploy proxy_pool

```bash
docker pull jhao104/proxy_pool

# Redis is on remote server x.x.x.x
docker run --env db_type=REDIS --env db_host=x.x.x.x --env db_port=6379 --env db_password=pwd_str -p 5010:5010 jhao104/proxy_pool

# Redis is on localhost
docker run --network host --env db_type=REDIS --env db_host=127.0.0.1 --env db_port=6379 --env db_password=pwd_str -p 5010:5010 jhao104/proxy_pool
```

## Use proxy_pool in mec

mec has replaced shadowsocks proxy with proxy_pool.

If you choose to use `proxychains4` with your exploit, your exploit will be invoked like:

```bash
proxychains4 -f /dev/shm/target_ip.conf ./exploit.py <args> -t target_ip
```
Each target gets their own random proxy

Remember to `set proxy-pool http://proxy_pool_addr:5010/get` before you use it

## Tor

Type `info` to view Tor connectivity, Tor serves as the first hop of our proxy chain, bringing us a more secure hacking environment

```
mec > info                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      session                                                                                                                                                                                                                                         -------                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         [*] Auto-Update: False                                                                                                                                                                                                                          [*] Current directory: /home/jm33/.mec                                                                                                                                                                                                          [*] Root directory: /home/jm33/.mec                                                                                                                                                                                                             [*] Log file: /home/jm33/.mec/output/2020_04_24_14_56_57.log                                                                                                                                                                                    [*] Target: /home/jm33/.mec/data/ip_list.txt                                                                                                                                                                                                                                                                                                                                                                                                                                                    proxy                                                                                                                                                                                                                                           -----                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           [*] proxy_pool API: http://10.2.0.103:5010/get                                                                                                                                                                                                  [*] proxychain connectivity: DISCONNECTED                                                                                                                                                                                                       [*] pool connectivity: OK                                                                                                                                                                                                                       [*] tor connectivity: DISCONNECTED                                                                                                                                                                                                                                                
```