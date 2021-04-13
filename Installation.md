Space can be set up in two ways. While it is recommended to use Method #1, servers with low RAM may fail to complete this process, so it may be necessary to use Method #2. If neither of these methods work, support will be provided in the [Discord support server](https://discord.com/invite/XR8bbm6).

## Method #1

1. Firstly, make sure you have all of the required dependencies as listed on the plugin page:

```
WorldEdit
Vault
ProtocolLib
Any economy plugin (Such as Essentials)
A world manager plugin, preferably Multiverse (As this method will automatically import your worlds when using Multiverse)
```

2. Once you have put the dependencies and `Space.jar` in your server's `plugins` folder, start the server.
3. Before attempting to use any features of Space, run `/space setup`. This will cause a big lag spike as your server creates the required worlds for space to correctly function.
4. You can now edit the configuration of Space however you like.
5. Enjoy your journey through the galaxy!
 
## Method #2

So.. Method #1 crashed your server due to lack of memory? Thankfully, installing Space can still be done easily.

1. Stop your server and make sure you delete any world files that Space attempted to make during Method #1 (Will usually be called "Space" and "Orbit").
2. Start and join the server.
3. Generate the required worlds manually using your world management plugin. The default worlds are "Orbit" and "Space". Please note Orbit MUST be a void world (Space will automatically make worlds named "Orbit" into void). If you are using Multiverse, this can be done with the following commands:

```
/mv create Space normal -g Space
/mv create Orbit normal -g Space
```

4. You can now enjoy your time with Space!

## Still having issues...?

1. Check for any errors in console.
2. Join the [Discord support server](https://discord.com/invite/XR8bbm6).
3. Open a ticket by navigating to `#commands` and typing "-ticket".