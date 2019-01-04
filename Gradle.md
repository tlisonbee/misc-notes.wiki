
### Updated Gradle Wrapper
```
./gradlew wrapper --gradle-version=4.10.3  --distribution-type=all
```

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