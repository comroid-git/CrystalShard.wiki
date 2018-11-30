# Maven

## Releases

To use a Java 11 compatible release using Maven, you need to have the following in your `pom.xml` file:
```xml
<dependencies>
    <dependency>
        <groupId>de.kaleidox</groupId>
        <artifactId>crystalshard-java11</artifactId>
        <version>0.11.1</version>
    </dependency>
</dependencies>
```

# Gradle

## Releases

To get the latest Java 8 compatible release using Gradle, you have to use the following in your `build.gradle` file:
```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'de.kaleidox:crystalshard-java8:latest.release'
}
```
If you instead prefer to use the latest Java 11 compatible version, replace `crystalshard-java8` with `crystalshard-java11`.

## Snapshots

### JitPack

Currently, the JitPack importing is not supported. We are working on it!