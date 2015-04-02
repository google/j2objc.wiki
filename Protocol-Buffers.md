Here is a quick example to demonstrate how to include protocol buffers in your project.

Here's a simple protocol buffer definition, geo.proto:
``` proto
message Location {
  optional string name = 1;
  optional double latitude = 2;
  optional double longitude = 3;
}
```
And our main Java program, Hello.java:
``` java
class Hello {
  public static void main(String[] args) {
    Geo.Location.Builder locationBuilder = Geo.Location.newBuilder();
    locationBuilder.setName("CN Tower");
    locationBuilder.setLatitude(43.6412172);
    locationBuilder.setLongitude(-79.3884058);
    Geo.Location location = locationBuilder.build();
    System.out.println(location.toString());
  }
}
```

Use j2objc_protoc to generate the protocol buffers. Generate Java code with --java_out and Objective-C code with --j2objc_out. The value specified with each flag is the output directory for the target language. Both output languages can be generated in the same command.
```
$ j2objc_protoc --java_out=java --j2objc_out=objc geo.proto
```

It's recommended to compile the generated Java protos so that they can be added to your classpath when translating. Adding them on the classpath will prevent j2objc from translating them.
```
$ javac -cp lib/protobuf_runtime.jar -d classes java/*.java
```

Translate the Java sources as usual, adding protobuf_runtime.jar (included under /lib) and your compiled java protos to the classpath.
```
$ j2objc -cp lib/protobuf_runtime.jar:classes -d objc Hello.java
```

Now we have all of our Objective-C sources to compile and link. You'll need to link libprotobuf_runtime.a (also included under /lib) and libc++.
```
$ j2objcc -lprotobuf_runtime -lc++ -o hello objc/*.m
$ ./hello Hello
name: "CN Tower"
latitude: 43.6412
longitude: -79.3884
```