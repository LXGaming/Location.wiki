### Maven ###

    <repository>
        <id>lxgaming</id>
        <url>https://dl.bintray.com/lxgaming/maven</url>
    </repository>

    <dependency>
        <groupId>io.github.lxgaming</groupId>
        <artifactId>location-api</artifactId>
        <version>1.0.5</version>
        <scope>provided</scope>
    </dependency>

### Gradle ###

    repositories {
        maven {
            name = "lxgaming"
            url = "https://dl.bintray.com/lxgaming/maven"
        }
    }

    dependencies {
        provided("io.github.lxgaming:location-api:1.0.5")
    }

### Usage ###

  Location.getInstance()