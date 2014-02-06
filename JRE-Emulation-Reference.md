J2ObjC includes a library that emulates a subset of the Java runtime library (`lib/libjre_emul.a`). The list below shows the set of JRE packages, types and methods that J2ObjC can translate automatically. Note that in some cases, only a subset of methods is supported for a given type; if so, the supported methods are listed below the class name.

**NOTE:** the JRE emulation support is rapidly evolving, so this page may lag behind the actual release contents.  To find the exact list of classes and methods, check the J2ObjC distribution's include directory.  Each supported class will have a matching header (.h) file, which lists all supported methods.

- [java.lang](Jre-Emulation-Reference#wiki-java.lang)
- [java.lang.annotation](Jre-Emulation-Reference#wiki-java.lang.annotation)
- [java.lang.ref](Jre-Emulation-Reference#wiki-java.lang.ref)
- [java.lang.reflect](Jre-Emulation-Reference#wiki-java.lang.reflect)
- [java.beans](Jre-Emulation-Reference#wiki-java.beans)
- [java.io](Jre-Emulation-Reference#wiki-java.io)
- [java.math](Jre-Emulation-Reference#wiki-java.math)
- [java.nio](Jre-Emulation-Reference#wiki-java.nio)
- [java.nio.charset](Jre-Emulation-Reference#wiki-java.nio.charset)
- [java.text](Jre-Emulation-Reference#wiki-java.text)
- [java.util](Jre-Emulation-Reference#wiki-java.util)
- [java.util.concurrent](Jre-Emulation-Reference#wiki-java.util.concurrent)
- [java.util.concurrent.atomic](Jre-Emulation-Reference#wiki-java.util.concurrent.atomic)
- [java.util.regex](Jre-Emulation-Reference#wiki-java.util.regex)
- [org.xml.sax](Jre-Emulation-Reference#wiki-org.xml.sax)
- [org.xml.sax.ext](Jre-Emulation-Reference#wiki-org.xml.sax)
- [org.xml.sax.helpers](Jre-Emulation-Reference#wiki-org.xml.sax)

### java.lang

Appendable | ArithmeticException | ArrayIndexOutOfBoundsException | ArrayStoreException
AssertionError | AutoCloseable | Boolean | Byte
