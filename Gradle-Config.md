

### Download Source and Javadoc

```groovy
eclipse {
    classpath {
        downloadJavadoc = true
        downloadSources = true
    }
}

idea {
    module {
        downloadJavadoc = true
        downloadSources = true
    }
}
```

### Integration Testing

```
testLogging.showStandardStreams = true
```

### Repositories

```
repositories {
    // Use -PuseMavenLocal=true to enable
    if (project.hasProperty("useMavenLocal")) {
        mavenLocal()
    }

    mavenCentral()
    jcenter()
    maven {
        credentials {
            username ''
            password ''
        }
        url ''
    }
}
```