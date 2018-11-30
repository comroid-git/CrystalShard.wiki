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
```gradle
repositories {
    jcenter()
}

dependencies {
    implementation 'de.kaleidox:crystalshard-java8:latest.release'
}
```
Note that this will always fetch the latest available version which may break your code.
To only use a certain version, replace `latest.release` with a version, like this:
```gradle
implementation 'de.kaleidox:crystalshard-java8:0.11.1'
```

## Snapshots

### JitPack

Currently, the JitPack importing is not supported. We are working on it!