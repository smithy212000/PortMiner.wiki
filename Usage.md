# Basic Usage

**NOTE: If you are running a Spigot/Bukkit 1.11+ server, you can use the plugin instead. The plugin works on all operating systems and is a simple drag-and-drop install into your plugins folder of your server.**

## Minecraft
### Using standard PortMiner
A simple PortMiner setup for a Minecraft server on Windows requires:

- A Minecraft server jarfile. This can be [Vanilla](https://minecraft.net/download/server)/[Spigot](https://www.spigotmc.org/)/[Bukkit](https://bukkit.org/)/[Sponge](https://www.spongepowered.org/)/Any Minecraft server really
- [PortMiner](https://github.com/smithy212000/PortMiner/releases)

Once you have the two things above, you can follow these step by step instructions.

1. Create a directory (folder) for your Minecraft Server. Call it anything you want.
2. Download the PortMiner ZIP file and extract it's contents to the Minecraft Server directory you created.
3. Download and save a Minecraft Server jarfile, such as one of the ones above to the Minecraft Server directory.
4. Run PortMiner. A dialog will ask you to select the server's jarfile. Navigate to the Minecraft Server directory and select the jarfile you downloaded.
5. Have fun using PortMiner!

### Using PortMinerPlugin
Simply [download the plugin](https://github.com/smithy212000/smithy212000.github.io/raw/master/PortMinerPlugin.jar) and place it in the plugins folder of your Bukkit/Spigot 1.11+ server. PortMinerPlugin will automatically run when you start the server and open the ports for you, making the server public. /pmp is the only command which will tell you PortMinerPlugin's version.

## Any other server
Create a directory and download [PortMiner](https://github.com/smithy212000/PortMiner). Extract the ZIP file to the directory you created. Edit the file portminer.properties and change `run-server=true` to `run-server=false`. This runs PortMiner without running a Minecraft server. Also specify `port` and `run-server-false-protocol` to match the port and protocol of the server you wish to run.

Once configured, run PortMiner and the port will be opened, then run your server as you normally would.

**Make sure to close the PortMiner dialog when you are finished using it to close the ports.**