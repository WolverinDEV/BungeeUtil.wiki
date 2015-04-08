Ein neues Inventar erstellen:
  `              public void open(Player p){
		Inventory inv = new Inventory(9, "§aTest"); //Erstelle ein neues Inventar
		
		ItemStack is = new ItemStack(Material.DIAMOND) { //Erstelle einen neuen Itemstack.
			@Override
			public void click(Player p) {
				//Methode die ausgefürt wird wenn ein Spieler auf dieses Item clickt.
			}
		};
		
		inv.setItem(1, is); //Setzte den ItemSTack auf Slot 1.
		
		p.openInventory(inv); //Öffne das Inventory
		
		//Man kann jederzeit Items hinzufügen/removen.
		inv.setItem(2, is);
		//...
		
		p.closeInventory(); //Schließt das Inventar wieder.
	}
`