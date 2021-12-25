### Maven

> Find all the available versions at https://github.com/Ckblck/armoury/tags

```XML
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

```XML
<dependency>
    <groupId>com.github.ckblck</groupId>
    <artifactId>armoury</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Gradle

```Groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

```Groovy
dependencies {
    implementation group: 'com.github.ckblck', name: 'armoury', version: '1.0.0'
}
```