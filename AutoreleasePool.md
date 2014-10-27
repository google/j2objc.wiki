#### com.google.j2objc.annotations ####
## Annotation Type AutoreleasePool

````
@Target(value={METHOD,LOCAL_VARIABLE})
@Retention(value=CLASS)
public @interface AutoreleasePool
````

Annotation that indicates the translator should inject an autorelease pool
around the method body. Only valid with for loops, and on methods that don't return anything.