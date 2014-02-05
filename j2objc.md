The **j2objc** tool translates specified Java source files into either Objective-C or
Objective-C++ sources for use in an iOS application.

    j2objc [ options ] file1.java ...

The following options are supported:

<dl>
<dt>-sourcepath path</dt>
<dd>Specify where to find input source files</dd>

<dt>-classpath path</dt>
<dd>Specify where to find user class files</dd>

<dt>-d directory</dt>
<dd>Specify where to place generated Objective-C files</dd>

<dt>-g</dt>
<dd>Generate debugging support</dd>

<dt>-x language</dt>
<dd>Specify what language to output.  Possible values
are objective-c (default) and objective-c++</dd>

<dt>**-use-gc**</dt>
<dd>Generate Objective-C code to support garbage collection 
(requires libjre_emul.a rebuild)</dd>

<dt>-use-arc</dt>
<dd>Generate Objective-C code to support Automatic Reference Counting (ARC)</dd>

<dt>-use-reference-counting</dt>
<dd>Generate Objective-C code to support iOS manual
reference counting (default)</dd>

<dt>--no-package-directories</dt>
<dd>Don't create directories for Java packages when generating files.</dd>

<dt>--ignore-missing-imports</dt>
<dd>Continue translation if an imported class is not found on the class or source paths.</dd>

<dt>-Werror</dt>
<dd>Make all warnings into errors</dd>

<dt>-q, --quiet</dt>
<dd>Do not print status messages</dd>

<dt>-v, --verbose</dt>
<dd>Output messages about what the translator is doing</dd>

<dt>--prefix package=prefix</dt>
<dd>Substitute a specified prefix for a package name</dd>

<dt>--prefixes file</dt>
<dd>Specify a properties file with prefix definitions</dd>

<dt>-pluginpath path</dt>
<dd>Specify where to find plugin class files</dd>

<dt>-pluginoptions options</dt>
<dd>Comma separated key=value pairs passed to all plugins</dd>

<dt>--mapping file</dt>
<dd>Add a method mapping file</dd>

<dt>--dead-code-report file </dt>
<dd>Specify a ProGuard usage report for dead code elimination.</dd>

<dt>--no-inline-field-access</dt>
<dd>Turn off in-lining of generated field accessors.</dd>

<dt>--no-generate-test-main</dt>
<dd>Turn off automatically generated main method for JUnit tests.</dd>

<dt>--print-converted-sources</dt>
<dd>Print input source files after initial conversion</dd>

<dt>-t, --timing-info</dt>
<dd>Print time spent in translation steps</dd>

<dt>-Xbootclasspath:path</dt>
<dd>Boot path used by translation (not the tool itself).</dd>

<dt>-h, --help</dt>
<dd>Print this message.</dd>
</dl>

## See Also

<dl><dd>[[j2objcc]]</dd></dl>