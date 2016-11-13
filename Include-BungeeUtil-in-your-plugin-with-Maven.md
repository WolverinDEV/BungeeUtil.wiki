## Maven (pom.xml)
```
<build>
	<plugins>
		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-shade-plugin</artifactId>
			<version>2.4.3</version>
			<executions>
				<execution>
					<phase>package</phase>
					<goals>
						<goal>shade</goal>
					</goals>
					<configuration>
						<minimizeJar>true</minimizeJar>
					</configuration>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
<dependencies>
	...
	<dependency>
		<groupId>dev.wolveringer</groupId>
		<artifactId>BungeeUtil</artifactId>
		<version>1.6.7.9</version>
	</dependency>
	...
</dependencies>
```

## Hook to BungeeUtil from your plugin
```
if(BungeeUtil.getInstance() == null)
	BungeeUtil.createInstance(<Plugin>);//Create a BungeeUtil instance

if(!BungeeUtil.getInstance().isInjected()){ //Test if BungeeUtils isnt injected
	switch (BungeeUtil.getInstance().inject()) { //Inject BungeeUtils
	case 0: //Successfully injected Need a restart!
	case 1: //An error happened while injecting. Try again after restart
		System.exit(-1);
		break;
	case -1: //BungeeUtils mustn't be injected
		break;
	default: //Not possible, only 0, 1 or -1 can be the returned integer
		return;
	}
}
BungeeUtil.getInstance().load(); //Finally loading BungeeUtil
//Here you can do your stuff
```