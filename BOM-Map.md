(We decided not to implement this tool.)

Given a Maven BOM, BOM Map builds a map from the artifact IDs to the versions for the Maven artifacts in the BOM. 

# Background

[Maven BOMs](https://jlbp.dev/JLBP-15) provide a way to specify set of consistent library versions. Gradle 5 and later already supports BOMs using `platform` keyword. However, some Gradle plugins and build.gradle files do not support BOM yet. BOM Map is a stop-gap solution for Gradle projects that depend on such legacy setup to take advantage of Maven BOMs.

# Usage

```
import com.google.cloud.tools.bommap.BomMap;

...

def BomMap gcpBom = BomMap.read("com.google.cloud:libraries-bom:5.2.0")


dependencies {
  compile "com.google.api:gax:${gcpBom['gax']}"
  compile "com.google.guava:guava:${gcpBom['guava']}"
  compile "io.grpc:grpc-core:${gcpBom['grpc-core']}"
  compile "com.google.http-client:google-http-client:${gcpBom['google-http-client']}"
}
```




