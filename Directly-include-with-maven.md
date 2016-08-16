pom.xml:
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

if you want to enable BungeeUtil
```
if(BungeeUtil.getInstance() == null)
	BungeeUtil.createInstance(<Plugin>);//Create a BungeeUtil instance

if(!BungeeUtil.getInstance().isInjected()){ //Test if BungeeUtils isnt injected
	switch (BungeeUtil.getInstance().inject()) { //Inject BungeeUtils
	case 0: //Successsfull injected Need a restart!
	case 1: //An error happend while injecting. Try again after restart
		System.exit(-1);
		break;
	case -1: //BungeeUtils musnt inject
		break;
	default: //Mistake? Possible codes only -1|0|1
		return;
	}
}
BungeeUtil.getInstance().load(); //Loading BungeeUtils
//Here you can setup your stuff
```