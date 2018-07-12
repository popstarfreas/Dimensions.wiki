The config may look a bit confusing at first, but it is fairly simple if you understand the structure. The format is essentially JSON but the file itself is a JS file as it allows the use of comments (and more code if you wanted to do that).

## "servers" property
The servers property is an array [] of Listen Servers. Listen Servers define what public port (like 7777) will route to what local Terraria Server (say 6777), where 7777 is publicly accessible and 6777 is not. **It is important that you do not allow people to join directly** (6777 in the example) as they can fake their IP address using the Dimensions packet and they will not be able to switch Dimensions.

So essentially I just described
Dimensions (port 7777)
Terraria Server (port 6777, firewalled)

The example above would look like this:
```
servers: [
    {
        listenPort: 7777,
        routingServers: [
            {
                name: "best server 2017",
                serverIP: "127.0.0.1",
                serverPort: 6777
            }
        ]
    }
],
```
### Multiple Terraria Servers
Of course using Dimensions for just one server doesn't really make much use of it. In the next example there are three different Terraria Servers: Build, PvE and PvP. We want users to be able to switch between them.
```
servers: [
    {
        listenPort: 7777,
        routingServers: [
            {
                name: "Build",
                serverIP: "127.0.0.1",
                serverPort: 6777
            }
        ]
    },
    {
        listenPort: 7778,
        routingServers: [
            {
                name: "PvE",
                serverIP: "127.0.0.1",
                serverPort: 6778
            }
        ]
    },
    {
        listenPort: 7780,
        routingServers: [
            {
                name: "PvP",
                serverIP: "127.0.0.1",
                serverPort: 6779
            }
        ]
    }
],
```

If someone connects to 7777 they will start on the Build server. However, they can switch to the others using /pve and /pvp, or back using /build. If someone connects to 7778 they start on the PvE server, and they can switch using the same commands.

### Balancing

The last part of servers is the option to distribute new connections to different Terraria Servers. In the below config, if someone connects on 7777 they will first be routed to `Fun Server` but then the next person to connect will go to `Fun Server Mirror`. Each time a new connection comes through it will be routed to the Terraria Server with the least amount of players. Meaning if both have a capacity of 10, then they will both reach 10 at around the same time, when about 20 people have joined.

However, people can switch to the other by doing /funserver or /funservermirror.

```
servers: [
    {
        listenPort: 7777,
        routingServers: [
            {
                name: "FunServer",
                serverIP: "127.0.0.1",
                serverPort: 6777
            },
            {
                name: "FunServerMirror",
                serverIP: "127.0.0.1",
                serverPort: 6778
            },
        ]
    }
],
```