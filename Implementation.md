### Maven

```XML
<dependency>
    <groupId>com.github.ckblck</groupId>
    <artifactId>armoury</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

> Repositories are not needed as the library is uploaded at Maven Central.

### Gradle

```Groovy
repositories {
    mavenCentral()
}
```

```Groovy
dependencies {
    implementation group: 'com.github.ckblck', name: 'armoury', version: '1.0-SNAPSHOT'
}
```