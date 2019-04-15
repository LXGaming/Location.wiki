### Maven ###

    <repository>
        <id>lolnet</id>
        <url>https://repo.lolnet.co.nz/maven</url>
    </repository>

    <dependency>
        <groupId>nz.co.lolnet</groupId>
        <artifactId>location-api</artifactId>
        <version>1.0.0</version>
        <scope>provided</scope>
    </dependency>

### Gradle ###

    repositories {
        maven {
            name = "lolnet"
            url = "https://repo.lolnet.co.nz/maven"
        }
    }

    dependencies {
        provided("nz.co.lolnet:location-api:1.0.0")
    }

### Usage ###

  Location.getInstance()