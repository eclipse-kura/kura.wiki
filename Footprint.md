Footprint of Eclipse Kura on a Raspberry Pi 4 with Raspbian GNU/Linux 11 (bullseye).

Startup time (measured with `time` command):
- real 0m23.425s
- user 0m23.342s
- sys 0m7.556s

**real** = time is what is sometimes referred to as wallclock time. This is the time you could have measured with your personal stop-watch.

**user** = time the process spent in user mode (e.g. computing in memory).

**sys** = time the process spent using system calls (e.g. the CPU time of accessing the file-system, the network, etc.), but excluding the time the OS was waiting for the disk or the network to send the data, or the screen to display it. Also excluding the time it was waiting for the Operating Sytem to allocate CPU time to it.


|                             | Eclipse Kura                 | Node-RED               |
|-----------------------------|------------------------------|------------------------|
| VM                          | JVM                          | Node.JS                |
| VM footprint (disk)         | ~15 MB (Oracle JVM compact2) | 2.8 MB* (node-v0.10.29)|
| Runtime footprint (disk)    | 44 MB (Kura 1.4)             | 53 MB**                |
| Total footprint (disk)      | 59 MB                        | 56 MB                  |
| Startup time (on Rasp. Pi 3)| ~8 sec                       | ~5 sec                 |
| Memory footprint (RAM)      | < 20 MB                      | 50 MB***               |

 - \* - https://packages.debian.org/jessie/nodejs
 - \*\* - du -hc /usr/lib/node_modules - Includes web server, web socket, mqtt, serial, twitter, email, rss, gpio drivers.
 - \*\*\* - free -h to report free memory, though garbage collection on node.js is completely different algorithm and
uses whatever free memory it can unless constrained by using --max-old-space-size
