# Native Image preparation

BJORM 0.3.19-SNAPSHOT. CI pins 4822504705c8529f5726450a1c0ce1a6dd7ce788 (rfdetoni/bjorm#56). Do not merge before the native database gates pass and matching artifacts are published. Use GraalVM 25 and normal Maven settings with `mvn -Pnative -DskipTests native:compile`. Verify real startup, CRUD and transaction endpoints in the native executable before distributing images. JVM deployment remains available.
