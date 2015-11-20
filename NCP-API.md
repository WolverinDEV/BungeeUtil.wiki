```java
NPC npc = new NPC("identifier"); //no identifier = random identifier
c.setName("§aThis is an test");//Displayname (over the head) (max. length = 48)
c.setLocation(new Location(0,0,0));//set Location
c.addListener(new InteractListener() { //PlayerInteractListener
        @Override
        public void rightClick(Player p) {
            p.sendMessage("rightClick");
        }
                               
        @Override
        public void leftClick(Player p) {
            p.sendMessage("leftClick");
        }
});
c.setPing(2000); //this ping (tab)
c.setTabListed(true); //Set it to true if you want that the NCPC is visible in the ban.
c.setPlayerListName(ChatSerializer.fromMessage("§7[NCP] §bEntityID: §a"+c.getEntityID())); //Set the tab list name

c.getEquipment().setItemInHand(new dev.wolveringer.BungeeUtil.item.Item(Material.DIAMOND_SWORD)); //equipment
c.getEquipment().setHelmet(new dev.wolveringer.BungeeUtil.item.Item(Material.LEATHER_HELMET)); //equipment

Player p = <a player>;
c.setVisiable(p, true); 
//show to a player
//if argument 1 false than the you hide the NPC to the player.
```