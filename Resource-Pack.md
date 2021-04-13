Space has a custom resource pack which does not need to be installed, as the plugin can automatically enable it for you if you follow the steps below:

1. Leave the server, click "Edit Server", and enable "Server Resource Packs".

![Image unavailable](https://i.imgur.com/Gknsa51.png)

2. Join the server and type `/space`.

![Image unavailable](https://i.imgur.com/FFENcaG.png)

3. Click on the "Resource Pack" icon.

![Image unavailable](https://i.imgur.com/BF8ibLE.png)

4. The resource pack is now enabled!

![Image unavailable](https://i.imgur.com/yJdysMA.png)

### Other notes (For server owners wanting to use their own resource packs)

Servers can change the resource pack link located in `config.yml` to their own custom resource packs, so not all Space servers will look the same. If you're planning on doing this, use the Space resource pack as a reference by using the CustomModelData tags in the `models` folder. The CustomModelData tags are configurable, but the default is `1234567`. Other models using the same item will add an amount to the tag (E.G. `1234568`).