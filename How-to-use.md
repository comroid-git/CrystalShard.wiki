# Gradle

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

# Maven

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

# Importing modules by hand

Instead of using the convenience artifacts, you can also import the modules on their own.
To do that, you just need to replace `crystalshard-java8` with the artifact id of the module that you need, like this:
```gradle
// This is an example using Gradle
dependencies {
    implementation 'de.kaleidox:crystalshard-main:latest.release'
    implementation 'de.kaleidox:crystalshard-impl:0.11.+'
    implementation 'de.kaleidox:crystalshard-core8:0.10.1'
    implementation 'de.kaleidox:crystalshard-util:1.+'
}
```

# JitPack

Currently, JitPack importing for latest Git-Tree is not supported. We are working on it!