[![](https://jitpack.io/v/SrBalbucio/discord-oauth2-api.svg)](https://jitpack.io/#SrBalbucio/discord-oauth2-api)

### Maven
```
<repositories>
<repository>
  <id>hyperpowered-maven-releases</id>
  <name>HyperPowered Maven Repository</name>
  <url>https://maven.hyperpowered.net/releases</url>
</repository>
</repositories>
```
```
<dependency>
  <groupId>balbucio.discordoauth</groupId>
  <artifactId>discord-oauth2-api</artifactId>
  <version>1.0.6</version>
</dependency>
```

### Gradle
```
	allprojects {
		repositories {
			...
maven {
    name "hyperpoweredMaven"
    url "https://maven.hyperpowered.net/<repository>"
}
		}
	}
```
```
dependencies {
implementation "balbucio.discordoauth:discord-oauth2-api:1.0.6"
}
```