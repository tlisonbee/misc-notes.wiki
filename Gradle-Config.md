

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