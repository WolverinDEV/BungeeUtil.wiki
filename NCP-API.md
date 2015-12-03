```java
NPC npc = new NPC("identifier"); //no identifier = random identifier
npc.setName("§aThis is an test");//Displayname (over the head) (max. length = 48)
npc.setLocation(new Location(0,0,0));//set Location
npc.addListener(new InteractListener() { //PlayerInteractListener
        @Override
        public void rightClick(Player p) {
            p.sendMessage("rightClick");
        }
                               
        @Override
        public void leftClick(Player p) {
            p.sendMessage("leftClick");
        }
});
npc.setPing(2000); //this ping (tab)
npc.setTabListed(true); //Set it to true if you want that the NCPC is visible in the ban.
npc.setPlayerListName(ChatSerializer.fromMessage("§7[NCP] §bEntityID: §a"+c.getEntityID())); //Set the tab list name

npc.getEquipment().setItemInHand(new dev.wolveringer.BungeeUtil.item.Item(Material.DIAMOND_SWORD)); //equipment
npc.getEquipment().setHelmet(new dev.wolveringer.BungeeUtil.item.Item(Material.LEATHER_HELMET)); //equipment

Player p = <a player>;
npc.setVisible(p, true); 
//show to a player
//if argument 1 false than the you hide the NPC to the player.
```