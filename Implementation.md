### Maven

```XML
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.ckblck</groupId>
    <artifactId>armoury</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Gradle

```Groovy
repositories {
    mavenCentral()
}
```

```Groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation group: 'com.github.ckblck', name: 'armoury', version: '1.0.0'
}
```