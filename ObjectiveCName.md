#### com.google.j2objc.annotations
## Annotation Type ObjectiveCName
````
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.CLASS)
public @interface ObjectiveCName {

  /**
   * The Objective-C name to use.
   */
  public String value();
````
Annotation that specifies what the Objective-C class or protocol name should be when translated.