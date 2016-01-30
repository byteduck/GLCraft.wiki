# Preparing
* Open your Java IDE of choice (preferably Eclipse) and create a new project.
* Download the GLCraft development kit from here: [Insert Link]
* Add all of the jars in the zip folder to the classpath.

# Getting Started
* Create a package called whatever you want. (In this tutorial it will be net.codepixl.ExamplePlugin)
* Then, create a class in it called whatever you want. (In this tutorial it will be called main.)
* Make that class implement Plugin.
* Then add the `public static void main(String[] args)` method to it. This will be used to compile it.

Your class should now look like this:

	public class main implements Plugin{
	
		@Override
		public void init() {

		}
		
		public static void main(String[] args){

		}
	
		@Override
		public void update() {

		}
	
	}

# Adding tiles