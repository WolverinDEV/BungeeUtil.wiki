1. Create a packet listener
2. Insert your own packet

## Create a packet listener
```java
PacketLib.addHandler(new PacketHandler<PacketPlayOutChat /* NOTHING OR "Packet" FOR ALL PACKETS*/>() {
   @Override
   public void handle(PacketHandleEvent<PacketPlayOutChat/*SAME AS THE PacketHandler*/> e) {
      //Handle Packet#
      //If you dont want to forwarding the packet to the server then you cancel the packet.
      e.setCanceled(true);
   }
});
```
###Attention:
At the moment you onley can register a Listener after the class PacketHandler has succsessful loaded. This bug wil fixed in the future. If you register the Listener in the onEnable Methode you must register the listener with a one second delay.

##Insert your own packet
```java
Packet.registerPacket(Protocol.TO_CLIENT, Direction, 1, <PacketClass>.class); //Register the serelizer for
//First argumnt is the Protocoll. It can be HANDSHAKE, LOGIN, GAME, PING.
//Second argument is the target of the packet. Possibilities: TO_SERVER, TO_CLIENT
//Third argumrnt is the packet id. List of all packets id´s can you find here: http://wiki.vg/Protocol
//Fourth argument is the packet serelizer class.
```

Crate a packet serializer class for the packet 0x1D (PacketPlayOutEntityEffect)
```java
import dev.wolveringer.BungeeUtil.ClientVersion.BigClientVersion;
import dev.wolveringer.BungeeUtil.packets.Abstract.PacketPlayOut;
import dev.wolveringer.packet.PacketDataSerializer;

public class PacketPlayOutEntityEffect extends Packet {
//Create the class to serialize the packet.

	int entity;
	int effect;
	int amplifier;
	int duration;
	boolean hidden = false;
//define the variable who will read/write to the packet

//Constructor for costum usage. If you want to send tge packet
	public PacketPlayOutEntityEffect(int entity, int effect, int amplifier, int duration, boolean hidden) {		this.entity = entity;
		this.effect = effect;
		this.amplifier = amplifier;
		this.duration = duration;
		this.hidden = hidden;
	}

	public PacketPlayOutEntityEffect() { //But this can also be omitted
		super(); //Default constructor. This constructor is executed when a packet is not created by an API/Lib
	}

	@Override //Read the packet data. List of packets and the data can you find here: http://wiki.vg/Protocol
	public void read(PacketDataSerializer s) {
		entity = s.readVarInt();
		effect = s.readByte();
		amplifier = s.readByte();
		duration = s.readVarInt();
		hidden = s.readBoolean();
	}
	@Override //write the packet data (version requires)
	public void write(PacketDataSerializer s) {
		if(getVersion().getBigVersion() == BigClientVersion.v1_8){ //data for the Version 1.8
			s.writeVarInt(entity);
			s.writeByte(effect);
			s.writeByte(amplifier);
			s.writeVarInt(duration);
			s.writeBoolean(hidden);
		}
		else if(getVersion().getBigVersion()==BigClientVersion.v1_7){ //data for the Version 1.7
			s.writeInt(entity);
			s.writeByte(effect);
			s.writeByte(amplifier);
			s.writeShort(duration);
		}
	}
}
```