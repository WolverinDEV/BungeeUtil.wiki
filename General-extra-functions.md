This plugin have a lots of extra functions for a player.<br>
To use this functions at first you must get the player:<br>
```java
Player player = (Player) BungeeCord.getInstance().getPlayer("<name>");
```
The class ProxiedPlayer is castable to the Player class.<br>

## General functions<br>
- Play a Minecraft sound
- Perform command
- Send a packet
- Send packet to server
- Create/edit the scoreboard


## Play a Minecraft sound
```java
Location loc = player.getLocation();
//get the player location
player.playSound(SoundEffect.getEffect("block.anvil.land"),SoundCategory.MASTER, loc , 1F, 0);
//play the effect. First argument is the Sound.
//Second argument is the location wehere the sound plays.
//Third argument is the volume of the sound.
```

##Perform command
```java
player.performCommand("/say hello world");
//The player will perform the command "say hello world" on the server
```

##Send a packet
```java
player.sendPacket(PacketPlayOut packet);
//Send the player a costum packet. Avariable packets see below.
```
Available packets:
- PacketPlayOutChat
- PacketPlayOutPlayerListHeaderFooter
- PacketPlayOutDisconnect
- PacketPlayOutEntityEquipment
- PacketPlayOutPosition
- PacketPlayOutHeldItemSlot
- PacketPlayOutEntityAbstract
- PacketPlayOutEntityAbstract
- PacketPlayOutEntityAbstract
- PacketPlayOutEntityAbstract
- PacketPlayOutEntityAbstract
- PacketPlayOutEntityDestroy
- PacketPlayOutEntityEffect
- PacketPlayOutRemoveEntityEffect
- PacketPlayOutWorldParticles
- PacketPlayOutGameStateChange
- PacketPlayOutCloseWindow
- PacketPlayOutSetSlot
- PacketPlayOutOpenWindow
- PacketPlayOutTransaction
- PacketPlayOutWindowData
- PacketPlayOutWindowItems
- PacketPlayOutStatistic
- PacketPlayOutPlayerInfo
- PacketPlayOutScoreboardTeam

#Send packet to server
```java
player.sendPacketToServer(PacketPlayIn packet);
//Send the server over the player a costum packet. Avariable packets see below.
```
Available packets:
- PacketPlayInChat
- PacketPlayInUseEntity
- PacketPlayInPosition
- PacketPlayInLook
- PacketPlayInPositionLook
- PacketPlayInBlockDig
- PacketPlayInBlockPlace
- PacketPlayInHeldItemSlot
- PacketPlayInArmAnimation
- PacketPlayInCloseWindow
- PacketPlayInWindowClick