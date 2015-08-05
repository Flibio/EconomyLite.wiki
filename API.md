#EconomyLite Developer API
---
**Requires EconomyLite v1.0.0 or greater**

<br>
EconomyLite provides a developer API which can be used to create plugins that hook into EconomyLite. <u>Be sure to include the EconomyLite as an external JAR in your project.</u> To start using to developer API, read the following example:

    //required-after is essential! - It lets Sponge know to load this plugin after EconomyLite has loaded
    @Plugin(id = "Example", name = "Example Plugin", version = "1.0", dependencies = "required-after:EconomyLite")
    public class Main {
    	
    	@Inject
    	public Logger logger;
    	
    	public EconomyLiteAPI economy;
    	
    	@Subscribe
    	public void onServerInitialize(InitializationEvent event) {
    		//Attempt to retrieve the EconomyLiteAPI
    		Optional<EconomyLiteAPI> economyAPI = event.getGame().getServiceManager().provide(EconomyLiteAPI.class);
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