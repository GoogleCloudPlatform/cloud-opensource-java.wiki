Google publishes over two hundred open source Java libraries that make it
easier to use services in Google Cloud Platform (GCP). Additionally
Google maintains several foundation libraries that can be used for
very general purposes, which the GCP libraries also depend on. This
document explains how to use Google Cloud Platform Libraries BOM
to ensure your projects always have compatible versions of 
these several hundred different artifacts.

These recommendations apply to the components of these libraries:

- [guava](https://github.com/google/guava)
- [protobuf](https://github.com/protocolbuffers/protobuf)
- [grpc-java](https://github.com/grpc/grpc-java)
- [google-http-java-client](https://github.com/googleapis/google-http-java-client)
- [google-cloud-java](https://github.com/googleapis/google-cloud-java)

To ensure that your own project uses compatible versions of these
libraries and all their component artifacts,
import `com.google.cloud:libraries-bom` and use that to
specify dependency versions.

## Maven

Import the BOM in the `dependencyManagement` section of your pom.xml.
Include specific artifacts you depend on in the `dependencies` section
but do not specify their version there.

```
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>libraries-bom</artifactId>
        <version>4.1.0</version>
        <type>pom</type>
        <scope>import</scope>
       </dependency>
     </dependencies>
  </dependencyManagement>

  <dependencies>
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>google-cloud-storage</artifactId>
    </dependency>
    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
    </dependency>
  </dependencies>
```

In this example, since the BOM manages library versions, the
version of `google-cloud-storage` and `guava` are omitted.

## Gradle

BOMs are supported by default in Gradle 5.x or later. Simply add a "platform" 
dependency on `com.google.cloud:libraries-bom` and remove the version from the
dependency declarations of the artifacts build.grdle. 

If you are using Gradle 4.x, add `enableFeaturePreview('IMPROVED_POM_SUPPORT')` to your `settings.gradle`.

```
dependencies {
  api platform('com.google.cloud:libraries-bom:4.1.0')
  api 'com.google.cloud:google-cloud-storage'
  api 'com.google.guava:guava'
}
```

## Intrinsic conflicts

It is possible for GCP open source Java libraries to have conflicts
that cannot be resolved by following the recommendations of this
document. Such conflicts are called *intrinsic conflicts*. There is an
ongoing effort to remove intrinsic conflicts among GCP open source
Java libraries and prevent new ones from occurring.
The [Cloud Open Source Java Dashboard](
https://storage.googleapis.com/cloud-opensource-java-dashboard/com.google.cloud/libraries-bom/snapshot/index.html)
reports the current results of compatibility checks.
As of the time of this writing, some conflicts are still in the
process of being fixed, but they should not be encountered by most
users who only use the public APIs of the libraries. If you encounter
such a conflict, please
[file an issue against cloud-opensource-java](https://github.com/GoogleCloudPlatform/cloud-opensource-java/issues/new).
