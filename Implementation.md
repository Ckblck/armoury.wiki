### Maven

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
<!-- Find available versions at https://github.com/Ckblck/armoury/tags -->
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
    // Find available versions at https://github.com/Ckblck/armoury/tags
}
```