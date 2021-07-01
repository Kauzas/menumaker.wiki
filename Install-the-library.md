Library can be installed with maven, gradle or with the compiled .jar file.

* [Using Maven](#using-maven)
* [Using Gradle](#using-gradle)
* [Using .jar](#using-jar)
* [Downloading javadoc](#downloading-javadoc)

### Using Maven

First add the jitpack repository.

```xml
<repositories>
    ...
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Finally add the dependency.

```xml
<dependencies>
    ...
    <dependency>
        <groupId>com.github.Kauzas</groupId>
        <artifactId>menumaker</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```

If you do not want to use the library as a plugin, you will have to build your plugin jar with the dependency. Here is an example of how i do it with maven.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>2.3</version>
    <executions>
        <!-- Run shade goal on package phase -->
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <!-- add Main-Class to manifest file -->
                    <transformer
                            implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>your.main.Class</mainClass>
                    </transformer>
                </transformers>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
            </configuration>
        </execution>
    </executions>
</plugin>
``` 

### Using Gradle

First add the jitpack repository.
```gradle
allprojects {
    repositories {
        ...
	maven { url 'https://jitpack.io' }
    }
}
```

Finally add the dependency.

```gradle
dependencies {
    ...
    implementation 'com.github.Kauzas:menumaker:VERSION'
}
```

If you do not want to use the library as a plugin, you will have to build your plugin jar with the dependency. Maybe you can use the [Gradle shadow plugin](https://github.com/johnrengelman/shadow).

### Using jar

You can find jar files [here](https://github.com/Kauzas/menumaker/releases).

- Intellij documentation: [Click here](https://www.jetbrains.com/help/idea/library.html#define-library)
- Eclipse documentation: [Click here](https://stackoverflow.com/questions/2824515/how-to-add-external-library-properly-in-eclipse)

As you a probably not using Maven or Gradle, you can use the library as a plugin to make yours work.

### Downloading javadoc
You can find javadoc jar files [here](https://github.com/Kauzas/menumaker/releases) and add it to your IDE.

