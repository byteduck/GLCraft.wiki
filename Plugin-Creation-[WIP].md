# Preparing
* Open your Java IDE of choice (preferably Eclipse) and create a new project.
* Download the GLCraft development kit from here: [Insert Link]
* Add all of the jars in the **ROOT DIRECTORY** of the zip folder to the classpath.

# Getting Started
* Create a package called whatever you want. (In this tutorial it will be net.codepixl.ExamplePlugin)
* Then, create a class in it called whatever you want. (In this tutorial it will be called MainPlugin.)
* Make that class implement Plugin.
* Then add the `public static void main(String[] args)` method to it. Inside it, put `GLCraft.devEnvironment(new YOURCLASSHERE());`

Your class should now look like this:

	public class Main implements Plugin{
	
		@Override
		public void init() {

		}
		
		public static void main(String[] args){
			GLCraft.devEnvironment(new Main());
		}
	
		@Override
		public void update() {

		}
	
	}

You can now hit the run button to run GLCraft with your plugin loaded.

There are also a few things to note:

* The init() method will be called on plugin initialization.
* The update() method will be run every game loop.

# Adding tiles

In order to register tiles in your plugin, you will not be using the Tile class, but rather the PluginTile class so that you do not have to worry about id collision with other plugins.

* Create a new class somewhere called whatever you want and make it extend PluginTile.
* Make sure to override the getName method to assign a name to your block. This will work best if the name does not have spaces.
* You can override any method in Tile.class (As PluginTile extends Tile.class) to customize your tile.
* To register the tile, in your main class of your plugin, add this line in the init method: `GLCraft.getGLCraft().getPluginManager().addTile(new YOURTILECLASSHERE());`

As this API is in early stages, there is currently no way to make your tile generate naturally in the world, and as there is no crafting system, you cannot make it craftable. To place your new custom tile, press the 'P' key. It will open a dialog (It may pop up behind the GLCraft window) that you can enter the id of the tile you want to place down in. Your first tile's id will be 100 unless you also have other plugins loaded, in which case you can look at the console to see the id of your tile.

# Exporting your plugin

So you're probably wondering how you can actually export your plugin for distribution. It is actually quite simple to do this, using the GLCraftPluginBuilder jar that came in the dev kit zip. It will be in the "Builder" folder in the zip.

* Open it up, and fill out all of the information in the blanks.
* In the "Main class" space, put the name of your main class in it including the package. (In the case of this example plugin, it would be net.codepixl.ExamplePlugin.Main) **Please note that it is case sensitive.**
* Then, in the "Bin Folder" space, click the browse button, and navigate to the bin folder of your plugin's project folder and select it. (This is where all of the compiled class files are.) 
* Then, select the output directory.
* Click build. The plugin will be outputted to [Selected directory]/[Name of plugin].glcp.
* You can now add it to GLCraft using the plugin manager!

Please note that .glcp files cannot be added directly to the plugins folder in the GLCraft folder and must be added using the plugin manager.