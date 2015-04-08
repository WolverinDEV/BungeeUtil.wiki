Ein neues Inventar erstellen:
  `             
                 Inventory inv = new Inventory(9); //Erstelle ein neues Inventar
		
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
`