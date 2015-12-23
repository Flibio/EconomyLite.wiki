#EconomyLite Developer API
---
**Requires EconomyLite v1.0.0 or greater**

<br>
EconomyLite provides a developer API which can be used to create plugins that hook into EconomyLite. 

<p>
EconomyLite uses [**JitPack**](https://jitpack.io/) to allow you to add EconomyLite as a Maven dependency. To get started you need to add JitPack as a repository in your pom.xml:


	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>


Next you will want to add EconomyLite as a dependency:


	<dependency>
	    <groupId>com.github.Flibio</groupId>
	    <artifactId>EconomyLite</artifactId>
	    <version>RELEASE</version>
	</dependency>


**NOTE:** If you would like to use a specific version of the API, substitute `RELEASE` for that version number. An example would be to substitute `RELEASE` for `v1.0.2`. If you don't substitute `RELEASE` for a specific version number, Maven will automatically grab the latest file from GitHub(Recommended).

***

<br>
To start using to developer API, read the following example:

    //required-after is essential! - It lets Sponge know to load this plugin after EconomyLite has loaded
    @Plugin(id = "Example", name = "Example Plugin", version = "1.0", dependencies = "required-after:EconomyLite")
    public class Main {
    	
    	@Inject
    	public Logger logger;

        @Inject
    	public Game game;
    	
    	public EconomyLiteAPI economy;
    	
    	@Subscribe
    	public void onServerInitialize(GameInitializationEvent event) {
    		//Attempt to retrieve the EconomyLiteAPI
    		Optional<EconomyLiteAPI> economyAPI = game.getServiceManager().provide(EconomyLiteAPI.class);
    		//Check if it is present
    		if(economyAPI.isPresent()) {
    			//EconomyAPI loaded successfully!
    			this.economy = economyAPI.get();
    		} else {
    			//Send an error
    			logger.error("Error enabling EconomyLiteAPI!");
    		}
    	}
    }
    
---
To view all of the methods available through the EconomyLite API, view the JavaDocs by clicking the link below:

**View the EconomyLite JavaDocs [here](http://flibio.github.io/EconomyLite/).**