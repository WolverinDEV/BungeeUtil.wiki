```java

		Skin skin = SkinFactory.getSkin("WolerinDEV"); //Loading a Skin from Mojang
		//Costumize your skin with this methods:
		skin.setCape(url);
		skin.setProfileName(name);
		skin.setPublic(flag);
		skin.setSignatureRequired(flag);
		skin.setSkin(url); //Skin URL
		skin.setUUID(id);
		
		//Applay you skin to a game profile
		skin.applay(profile)
		//or build a profile from the skin
		skin.toGameProfile()
```