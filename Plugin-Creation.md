# Prerequisites
* A basic knowledge of Java
* Eclipse IDE
* JDK 7
* A decent computer
* Take a look at [this example plugin.](https://github.com/Codepixl/Example-GLCraft-Plugin/tree/master/src/net/codepixl/ExamplePlugin)

# Preparing
* Open eclipse and create a new project.
* Download the GLCraft development kit from here: http://www.codepixl.net/GLCraft/DevKit
* Add all of the jars in the **ROOT DIRECTORY** of the zip folder to the classpath. (To do this, copy these jars into the root directory of your project and then right click your project, then go to Properties > Java Build Path > Libraries and add them.)

Now for the lwjgl natives. GLCraft will NOT run without these.

* In the GLCraft dev kit, there should be a folder titled "natives". Copy the natives folder to the root directory of your project. Then right click your project, click properties, click Java Build Path, click Libraries, then find lwjgl.jar and click the arrow next to it. Click Native Library Location, and on the right click edit. Click "workspace" and then navigate to the natives folder you just copied over and select it. Then click okay, and then apply.

# Getting Started
* Create a package called whatever you want. (In this tutorial it will be net.codepixl.ExamplePlugin)
* Then, create a class in it called whatever you want. (In this tutorial it will be called MainPlugin.)
* Make that class implement Plugin.
* Then add the `public static void main(String[] args)` method to it. Inside it, put `GLCraft.devEnvironment(new YOURCLASSHERE());`

Your class should now look like this:

	public class Main implements Plugin{
	
		@Override
		public void init() throws Recipe.InvalidRecipeException {

		}
		
		public static void main(String[] args){
			GLCraft.devEnvironment(new Main(), false);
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
* Make sure to override the getName method to assign a name to your tile. This will work best if the name does not have spaces.
* You can override any method in Tile.class (As PluginTile extends Tile.class) to customize your tile. To see what methods there are, see src/net/codepixl/GLCraft/world/tile/Tile.java
* To register the tile, in your main class of your plugin add a public variable for your tile, and add this line in the init method:

`GLCraft.getGLCraft().getPluginManager().addTile(myTile);`

Your class should now look like this:

	public class Main implements Plugin{
		
		public YOURTILECLASSHERE myTile = new YOURTILECLASSHERE(this);
		
		@Override
		public void init() {
			GLCraft.getGLCraft().getPluginManager().addTile(myTile);
		}
		
		public static void main(String[] args) throws IOException{
			GLCraft.devEnvironment(new Main(),false);
		}
	
		@Override
		public void update() {
			
		}
	
	}

# Tile textures

Before creating any textures, do this:

* If there isn't already, create a resource folder called "res" in your project. Do this by right clicking your project and going to new > Source Folder.

* In the resource folder, create a package called textures.tiles

### To create a Single texture tile

* Create a texture for your tile. It should be 16x16.

* Copy it to the textures.tiles package in the resource folder. The name of the texture should be the same name as your tile. **IT NEEDS TO BE ALL LOWERCASE.**

### To create a Multi texture tile

If you would like your tile to have different textures on each side (Such as the wood log tile), then do this.

* Create as many textures as you need for your tile. They should be 16x16. You can have 1-6 textures (Because cubes have 6 sides.)

* Put them all in the textures.tiles package in the resource folder. Name them whatever you like. **IT NEEDS TO BE ALL LOWERCASE.**

* In your tile's class, add these two methods:

		@Override
		public boolean hasMultipleTextures(){
			return true;
		}
		
		@Override
		public String[] getMultiTextureNames(){
			return new String[]{
				"bottom_texture",
				"top_texture",
				"side0_texture",
				"side1_texture",
				"side2_texture",
				"side3_texture"
			};
		}

* Replace bottom_texture, top_texture, and side#_texture with their respective texture names.

### Make the tile have a different texture in the inventory

If you would like your tile to have a different texture in the inventory (an icon), do this:

* Make a 16x16 texture that will be the icon for your tile.

* Put it in the textures.tiles package in the resource folder. Name it whatever you like. **IT NEEDS TO BE ALL LOWERCASE.**

* In your tile's class, add this method:

		@Override
		public String getIconName(){
			return "icon_name";
		}

* And replace icon_name with the texture name you would like.

# Adding items

As of 0.0.9, you can now add PluginItems.

An example PluginItem:

	public class MyItem extends PluginItem{
		
		public ExampleItem(Plugin p) {
			super(p);
		}
	
		@Override
		public String getName(){
			return "My Item";
		}
		
	}

The PluginItem can override all of the same methods that a regular Item can (see [here](https://github.com/Codepixl/GLCraft/blob/master/src/net/codepixl/GLCraft/world/item/Item.java))

## Item Textures

Adding a texture to an item is the same as adding a texture to a tile. The texture name for your item will be your item's name with all spaces replaced with underscores and lowercase. So, "My Item"'s texture name would be "my_item.png". Put your item's texture in res/textures/items.

# Adding crafting recipes

Adding crafting recipes has been made easier in 0.0.9. To add a new recipe, int your init method, do this:

	CraftingManager.addRecipe(new Recipe(result,recipe,items))

Where "result" is an ItemStack representing the result of the recipe, "recipe" is either 2 or 3 strings representing the recipe, and "items" is a set of characters followed by ItemStacks that represent that character.

For example:

	new Recipe(
		new ItemStack(Item.Seeds),
		"aab",
		"b a",
		"ccc",
		'a', new ItemStack(Tile.Wood),
		'b', new ItemStack(Item.Stick),
		'c', new ItemStack(Tile.Grass)
	);

Would be a recipe for Seeds like this:

| **Wood** | **Wood** | **Stick** |
|---|---|---|
| **Stick** |  | **Wood** |
| **Grass** | **Grass** | **Grass** |

And

For example:

	new Recipe(
		new ItemStack(Item.Seeds),
		"ab",
		"c ",
		'a', new ItemStack(Tile.Wood),
		'b', new ItemStack(Item.Stick),
		'c', new ItemStack(Tile.Grass)
	);

Would be a recipe for Seeds like this:

| **Wood** | **Stick** |
|---|---|
| **Grass** |  |

And for a shapless recipe:

	new Recipe(new ItemStack(Tile.Wood), new ItemStack(Tile.Grass), new ItemStack(Item.Seeds));

Would be a shapeless recipe for wood which requires Grass and Seeds.

As for ItemStacks:

To make an ItemStack with an item already in the game, do `new ItemStack(Item.ANITEMHERE)`

To make an ItemStack with a tile already in the game, do `new ItemStack(Tile.ATILEHERE)`

To make an ItemStack with a custom item/tile, do `new ItemStack(the variable for your custom tile or item here)`

To make an ItemStack have a count, do `new ItemStack(itemortile,count)`

# Exporting your plugin

So you're probably wondering how you can actually export your plugin for distribution. It is actually quite simple to do this, using the GLCraftPluginBuilder jar that came in the dev kit zip. It will be in the "Builder" folder in the zip.

First, in the ROOT DIRECTORY of your project, create a new file called plugin.json, and put this in it:

	{
		"pluginName":"MyPlugin",
		"pluginVersion":"1",
		"pluginDescription":"My Plugin",
		"mainClass":"my.package.Main"
		"GLCraftVersion":"0.0.9"
	}

(And then change the appropriate information)

* Open it up, and fill out all of the information in the blanks.
* Then, in the "Bin Folder" space, click the browse button, and navigate to the bin folder of your plugin's project folder and select it. (This is where all of the compiled class files are.) 
* Then, select the output directory.
* Click build. The plugin will be outputted to [Selected directory]/[Name of plugin].glcp.
* You can now add it to GLCraft using the plugin manager!

Please note that .glcp files cannot be added directly to the plugins folder in the GLCraft folder and must be added using the plugin manager.
***