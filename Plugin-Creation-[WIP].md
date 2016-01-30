# Preparing
* Open your Java IDE of choice (preferably Eclipse) and create a new project.
* Download the GLCraft development kit from here: [Insert Link]
* Add all of the jars in the zip folder to the classpath.

# Getting Started
* Create a package called whatever you want. (In this tutorial it will be net.codepixl.ExamplePlugin)
* Then, create a class in it called whatever you want. (In this tutorial it will be called MainPlugin.)
* Make that class implement Plugin.
* Then add the `public static void main(String[] args)` method to it. Inside it, put `GLCraft.devEnvironment(new YOURCLASSHERE());`

Your class should now look like this:

	public class MainPlugin implements Plugin{
	
		@Override
		public void init() {

		}
		
		public static void main(String[] args){
			GLCraft.devEnvironment(new MainPlugin());
		}
	
		@Override
		public void update() {

		}
	
	}

# Adding tiles

In order to register tiles in your plugin, you will not be using the Tile class, but rather the PluginTile class so that you do not have to worry about id collision with other plugins.

* Create a new class somewhere called whatever you want and make it extend PluginTile.
* Make sure to override the getName method to assign a name to your block. This will work best if the name does not have spaces.
* You can override any method in Tile.class (As PluginTile extends Tile.class) to customize your tile.
* To register the tile, in your main class of your plugin, add this line in the init method: `GLCraft.getGLCraft().getPluginManager().addTile(new YOURTILECLASSHERE());`

As this API is in early stages, there is currently no way to make your tile generate naturally in the world, and as there is no crafting system, you cannot make it craftable.