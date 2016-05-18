This page aims at comparing footprint of Eclipse Kura with comparable IoT runtime environments.

|                             | Eclipse Kura                 | Node-RED            |
|-----------------------------|------------------------------|---------------------|
| VM                          | JVM                          | Node.JS             |
| VM footprint (disk)         | ~15 MB (Oracle JVM compact2) | 4 MB (node-v0.10.29)|
| Runtime footprint (disk)    | 44 MB (Kura 1.4)             | 39 MB               |
| Total footprint (disk)      | 59 MB                        | 43 MB               |
| Startup time (on Rasp. Pi 3)| ~8 sec                       | ~5 sec              |
| Memory footprint (RAM)      | < 20 MB                      | ???                 |