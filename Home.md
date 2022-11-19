Welcome to TitanInventories wiki.

# Getting started

## Adding the api to your project
### Gradle
```XML
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
```XML
dependencies {	
      implementation 'com.github.TitanDevX:TitanInventories:LATEST'
}
```

### Maven
```XML
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```
```XML
<dependency>
	   <groupId>com.github.TitanDevX</groupId>
	   <artifactId>TitanInventories</artifactId>
	   <version>RELEASE</version>
</dependency>
```

## Initializing API

For the api to work you must run this method:
```
TitanInvAPI.init(JavaPlugin plugin);
```
This will automatically register all necessary listeners and tasks (for updating gui).

 
