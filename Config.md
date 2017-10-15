The config make look a bit confusing at first, but it is fairly simple if you understand the structure. The format is essentially JSON but the file itself is a JS file as it allows the use of comments (and more code if you wanted to do that).

## "servers" property
The servers property is an array [] of Listen Servers. Listen Servers define what public port (like 7777) will route to what local Terraria Server (say 6777), where 7777 is publicly accessible and 6777 is not. It is important that you do not allow people to join directly (6777 in the example) as they will not be able to switch Dimensions.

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