This page aims at comparing footprint of Eclipse Kura with comparable IoT runtime environments.

|                             | Eclipse Kura                 | Node-RED               |
|-----------------------------|------------------------------|------------------------|
| VM                          | JVM                          | Node.JS                |
| VM footprint (disk)         | ~15 MB (Oracle JVM compact2) | 2.8 MB* (node-v0.10.29)|
| Runtime footprint (disk)    | 44 MB (Kura 1.4)             | 53 MB**                |
| Total footprint (disk)      | 59 MB                        | 56 MB                  |
| Startup time (on Rasp. Pi 3)| ~8 sec                       | ~5 sec                 |
| Memory footprint (RAM)      | < 20 MB                      | 50 MB***               |

 - * - https://packages.debian.org/jessie/nodejs
 - ** - du -hc /usr/lib/node_modules - Includes web server, web socket, mqtt, serial, twitter, email, rss, gpio drivers.
 - *** - free -h to report free memory, though garbage collection on node.js is completely different algorithm and
uses whatever free memory it can unless constrained by using --max-old-space-size
