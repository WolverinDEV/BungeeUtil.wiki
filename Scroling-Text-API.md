```java
//Starting an scroler animation with the HTML tag <scroller>
	//Needet arguments are:
	//  - width --> The maximung with of the scroler
	//  - space --> Space between repeating
	//  - time --> time per step in ms
RunningTextFormater scrooler = new RunningTextFormater("<scroller width=10  space=0 time=100>HELL§nO THIS IS A§a TEST§a STRING!</scroller>XX<scroller width=10  space=0 time=150>HELLO THIS IS A TEST STRING!</scroller>XX<scroller width=10  space=0 time=200>HELLO THIS IS A TEST STRING!</scroller>") {
  @Override
  public void update(String newText) {
    //this methode will run when the text is updating
  }
};
```