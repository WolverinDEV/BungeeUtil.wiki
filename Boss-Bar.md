```java
Player player = null;
	BossBarManager manager = player.getBossBarManager();
	
	BossBar bar = manager.createNewBossBar(); //Creating a new bar
	bar.setColor(BarColor.RED); //Setting the bar color
	bar.setDivision(BarDivision.NO_DIVISION); //Removing the divisions
	bar.setHealth(0.75F); //seting the health
	bar.setMessage(ChatSerializer.fromMessage("§aHello world")); //set the bar message
	
	bar.display(); //Display the bar
	bar.hide(); //hide the bar
	
	UUID barUUID = bar.getUuid(); //Get the bar uuid
	
	bar = manager.getBossBar(barUUID); //get bar from uuid
	
	manager.deleteBossBar(bar); //remove the bar
	
	manager.getActiveBossBars(); //Getting all visiable bars
	
	manager.getAllBossBars(); //Getting all bars
```