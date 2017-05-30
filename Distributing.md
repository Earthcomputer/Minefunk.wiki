In order to distrubute your `funk` files so they can be used in a Minecraft world:
* Compile the `funk` files into `mcfunction` files (see [[Usage]])
* Go to the output directory and compress the contents into a ZIP file
* Upload the ZIP file so that other players can download it.

Then, other players must:
* Download the ZIP file to their download directory.
* Extract the contents of the ZIP file to `minecraft/saves/worldname/data/functions/`, where `minecraft` is the location of the [minecraft folder](https://minecraft.gamepedia.com/.minecraft), and worldname is the name of the world they want to install to.
* Run Minecraft and load the world.
* Run the command `/function mod_name:install`, where `mod_name` is the namespace of your command module.