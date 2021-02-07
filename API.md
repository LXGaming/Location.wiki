### Maven ###

    <repository>
        <id>maven-central</id>
        <url>https://repo.maven.apache.org/maven2/</url>
    </repository>

    <dependency>
        <groupId>io.github.lxgaming</groupId>
        <artifactId>location-api</artifactId>
        <version>1.3.2</version>
        <scope>provided</scope>
    </dependency>

### Gradle ###

    repositories {
        mavenCentral()
    }

    dependencies {
        provided("io.github.lxgaming:location-api:1.3.2")
    }

### Usage ###

  Location.getInstance()